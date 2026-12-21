---
title: "Anatomy of an Orchestrator Agent"
date: 2026-12-14T14:00:00+03:00
draft: false
summary: "How an AI agent discovers business capabilities, acts on behalf of a user and participates in long-running business processes."
tags: ["software-architecture", "domain-driven-design", "ai-agents", "enterprise-integration", "mcp", "distributed-systems"]
---

We tend to design our applications around particular business functions. We have one for managing orders, another for keeping track of inventory and yet another for arranging deliveries. A person working in Customer Support might need all three before they've finished a phone call.

Why don't we put everything they need in one application? Conway's law gives us a clue. The systems we design tend to reflect the way the people who build them communicate. In a large organization, the teams responsible for orders and deliveries might have quite different priorities. Add a few acquisitions, some legacy software and several years of changes to the way we do business, and the boundaries between our systems might bear little resemblance to the ones we'd draw today.

Some of the work between these systems follows a well-defined process. When we cancel an order, for instance, we know what to do with the inventory reservation. We can automate that.

What about the rest? At the beginning of a call we might have little idea which information we'll need, let alone what we'll end up doing about it.

How do we help someone explore the options available across several systems and act on what they find? And when one of those systems needs a decision from a person, how do we bring the work to them?

## Another day in Customer Support

Bob works in Customer Support. He's just received a call from Emma. The oak desk she ordered was damaged. She's opening her office on Monday and would like to know whether we can get her a desk by then. She's willing to consider a different finish and can collect it herself if necessary.

Bob opens the order management application to find out which desk she ordered. He copies the product number into the inventory application, checks the availability of similar desks and opens the fulfillment application to compare delivery options.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/call.svg" alt="Emma calls from her empty office while Bob copies a product number between applications." />

What if Bob could ask the following question instead?

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

We already have most of the information we need. In our example each application represents a *bounded context*, with its own model of the part of the business it serves:

| System | What it knows about |
| --- | --- |
| Orders | What Emma ordered and what happened to the order |
| Inventory | Which desks are available and where we can reserve one |
| Fulfillment | Delivery options and the progress of a shipment |
| Customer | Previous interactions with Emma and her loyalty points |

We're using a simplified version of the business we explored in [Modeling the Work Between Systems](/2026/12/14/modeling-the-work-between-systems/). We have two warehouses, three desks of the same size in different finishes and a couple of fixed delivery estimates. You can follow along in the [example application](https://github.com/deniskyashif/eshop-nexus).

## Giving the model something to do

Suppose we send Bob's question to a large language model. How would it know which desk Emma ordered, let alone how many we have in Amsterdam?

We could retrieve the order ourselves and include it in the prompt. We could do the same with the inventory and delivery options.

Now suppose Bob asks:

> How many loyalty points does Emma have?

We'd have to retrieve her customer profile as well. We could keep anticipating the questions Bob might ask and write the corresponding queries. For an order details screen that's probably what we'd do.

Let's try something else. We'll describe the operations available to the model and let it determine which ones might help answer the question. We'll start with just one. Here's an abbreviated function definition:

```json
{
  "name": "GetOrderDetails",
  "description": "Retrieve an order by its order number.",
  "parameters": {
    "type": "object",
    "properties": {
      "orderId": { "type": "string" }
    },
    "required": ["orderId"]
  }
}
```

Along with Bob's question, we send this definition to a model that supports *tool calling*. Instead of answering the question, the model might respond with a request to invoke the function:

```json
{
  "name": "GetOrderDetails",
  "arguments": { "orderId": "ORD-8472" }
}
```

How did `ORD-8472` end up in `orderId`? Given Bob's question and the function description, the model can infer that retrieving the order might help and that `ORD-8472` looks like the order number. The schema tells it how to express that request. We didn't write a rule that says *whenever someone mentions an order number, look up the order*.

Has anyone looked up the order yet? No. The model has produced a description of a function call. **Our application executes the function** and sends the result back to the model.

```json
{
  "orderId": "ORD-8472",
  "customerId": "CUST-901",
  "sku": "DESK-OAK-140",
  "quantity": 1,
  "warehouseId": "UTR-01",
  "status": "Damaged"
}
```

Notice where `DESK-OAK-140` came from. Bob didn't include it in his question. We can now use the result of one operation to supply an argument to another.

<img id="fig1" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/tool-call.svg" alt="The user asks a question. The application sends it to the language model, which requests GetOrderDetails. The application calls Orders, returns the result to the model, and the model proposes FindAlternatives." />
<p class="text-center"><small>Figure 1: The result of the first tool call helps the model propose the second.</small></p>

### The agent loop

Let's repeat the exchange until the model produces an answer. Here's a simplified version of the loop:

```text
messages = [userQuestion]

while withinExecutionLimits:
    response = model.generate(messages, availableTools)
    messages.add(response)

    if response contains no tool calls:
        return response.text

    for call in response.toolCalls:
        result = execute(call)
        messages.add(toolResult(call.id, result))
```

Each result gives the model an opportunity to reconsider what to do next. If there are no desks available locally, there's little point looking up collection times. If Bob hasn't told us which of Emma's orders he's referring to, the next useful action might be to ask him.

We have the beginnings of an **AI agent**. We've left a few details out of `execute`. We need to check which operations Bob can perform, handle failures and occasionally ask him to confirm a proposed action.

In the example application we're using [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/) to run the loop. We can use a locally hosted model through Ollama or one deployed in Azure.

So far we've assumed that our application knows about all the available functions. Who provides them?

## Exposing business capabilities

Let's take a look at Orders. We already have an operation for requesting a replacement:

```csharp
public async Task<Order> RequestReplacement(string orderId)
{
    await db.Begin(session);
    var order = await GetOrderDetails(orderId);

    if (order.Status != "Damaged")
        throw DomainError.Conflict(
            "Only damaged orders can start replacement.");

    return await Submit(order with { Status = "Accepted" });
}
```

We expose it through an HTTP endpoint:

```csharp
orders.MapPost(
    "/{id}/replacement",
    (OrdersApi api, string id) => api.RequestReplacement(id));
```

We could write a function in the agent application that calls this endpoint. We'd maintain the function, its description, its parameters and the corresponding HTTP client. We could repeat the exercise for every operation we want to expose from each system.

Alternatively, we can let the systems describe their own capabilities.

### Model Context Protocol

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) defines a standard way for applications to discover and interact with external capabilities. Among other things, an MCP server can advertise a collection of tools, describe their parameters and accept requests to invoke them.

Each of our four applications hosts an MCP server alongside its HTTP API. Using the [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk), we can expose the method we just saw as a tool by adding a couple of attributes:

```csharp
[McpServerTool(Name = "RequestReplacement")]
[Description("""
    Request a replacement for a damaged order.
    Fulfillment checks stock and obtains any approval.
    """)]
public async Task<Order> RequestReplacement(string orderId)
{
    // ...
}
```

The SDK uses the method signature and its attributes to describe the tool.

<img id="fig2" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-interfaces.svg" alt="A web application reaches RequestReplacement through an HTTP endpoint and the agent application through an MCP server. Both lead to the same operation and the Orders database." />
<p class="text-center"><small>Figure 2: Two interfaces to the same application operation.</small></p>

If the order isn't damaged, Orders rejects the replacement request regardless of how it reached us. Both interfaces delegate to the same application operation. For brevity we've put the MCP attributes on the method itself. We could move them to a separate adapter if we wanted to keep the application code free of SDK dependencies.

What if we'd exposed `UpdateOrderStatus` instead? Which status should the model supply when Bob asks for a replacement? `Accepted`, `Processing` or `AwaitingFulfillment`? Would setting it be enough to get someone in the warehouse to set aside a desk?

We've made the caller learn how Orders represents a replacement internally. Bob already has a name for what he wants to accomplish: *request a replacement*. Let's expose that and leave Orders to decide what needs to change.

### Discovering the tools

When the agent application connects to an MCP server, it can ask for its list of tools using `tools/list`. Here's a selection of the operations our servers advertise:

| Server | Tools |
| --- | --- |
| Orders | `GetOrderDetails`, `RequestReplacement`, `CancelOrder` |
| Inventory | `GetStockLevel`, `FindAlternatives`, `ListInventory` |
| Fulfillment | `GetStatus`, `GetDeliveryOptions`, `ListPendingApprovals` |
| Customer | `GetCustomerProfile`, `AwardGoodwillPoints`, `LogInteraction` |

The agent application maintains a **tool registry** containing the discovered tools and the MCP client responsible for invoking each one. Two systems might both expose `GetStatus`, so we prefix each tool with the name of its server before presenting it to the model.

When the model requests `Inventory_FindAlternatives`, the registry knows which server to contact and which operation to invoke using `tools/call`.

We can now connect another MCP server without writing an application-specific HTTP client. We still have to decide which of its capabilities to make available and how to describe them.

What happens if the Inventory team deploys a new version with an additional tool? An MCP server can send a `notifications/tools/list_changed` notification. When our [registry](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/Tools/ToolRegistry.cs) receives one, it retrieves that server's tool list again. Subsequent turns can use the updated catalog.

### How many tools does the agent need?

Our application is small enough to include all the tools available to Bob with every request. Now imagine an organization with fifty applications, each exposing a hundred operations. If Bob is looking for a desk, does the model need to know how to generate a payroll report?

The conversation, previous tool results, instructions and available tool definitions all take up space in the model's **context**. Including thousands of tools also gives the model a lot of operations to choose from, some with similar names and descriptions.

We've already connected to the configured MCP servers and discovered their tools at startup. What we reconsider before each agent turn is which of those tools to show the model.

We can include all visible tools or search for relevant ones. In search mode, the [tool selector](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/Tools/ToolSelector.cs) compares words from Bob's latest message with the names of the systems and the names and descriptions of their tools. It takes the best match from each system before considering the second-best matches. Otherwise, a dozen similarly named operations from Orders could crowd out Inventory entirely.

There's another problem. Suppose Bob follows up with:

> What about the black one?

How many tool descriptions do you suppose contain the word *black*? The selector also keeps recently used tools available. We might need `Inventory_FindAlternatives` again, even though Bob hasn't mentioned inventory, desks or alternatives.

What if we leave out a useful tool on the very first turn? An experienced representative might know to check collection options whenever a delivery is late. Where do we find that knowledge?

## Teaching the agent how we work

Let's give Bob's question and our collection of tools to someone who joined Customer Support this morning. Would they know what to do?

They might find a desk in Amsterdam and tell Emma we can deliver it on Saturday. An experienced representative would know to check the delivery options as well as the stock, and to be careful about what we can promise before we've reserved the desk.

Some of that *tribal knowledge* might already be in our training materials and support playbooks. How do we make the relevant parts available to the agent?

### Skills

A skill combines a description of a particular kind of work with instructions for carrying it out. Here's the `investigate-delivery` skill from the application:

```markdown
---
name: investigate-delivery
description: Investigate delayed deliveries, damaged orders, desk alternatives, collection, shipping and warehouse approvals.
---

Read Orders_GetOrderDetails and Fulfillment_GetStatus. Compare Inventory_FindAlternatives against
Fulfillment_GetDeliveryOptions. Preserve the customer's stated deadline and finish preferences.
Estimates and stock snapshots are not promises. Do not change anything during an investigation.
If an offer is pending, the manager must decide using the work inbox.
```

When we [create the agent](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/NexusAgent.cs) at startup, we read the `SKILL.md` files from the orchestrator's [skills directory](https://github.com/deniskyashif/eshop-nexus/tree/HEAD/src/EShop.Orchestrator/Skills). We support a small subset of the [Agent Skills](https://agentskills.io/) format.

Matching skills is part of tool selection. Before each turn we compare the words in Bob's latest message with the skill descriptions. *Damaged* and *collection* match `investigate-delivery`.

Notice that the skill names four tools. In search mode we set aside room for those tools, as well as any we've used recently or are waiting for Bob to confirm. We fill the remaining places with ranked matches. Bob doesn't have to know that delivery estimates come from Fulfillment.

We only offer tools Bob has permission to use. If he lacks a role required by one of the four, we also leave the skill's instructions out of the model's context.

Where should we put the following instruction?

> Any additional shipping expense above €20 requires approval from a manager.

We could include it in a skill. That might help the agent explain to Bob why we're waiting for a decision. What happens if the model overlooks it? Or if someone requests a replacement through the website?

Fulfillment needs to enforce the allowance independently of what we've told the model.

**A useful test for an instruction is to ask what happens if the agent ignores it.** For instance, our skill asks the agent to refrain from making changes during an investigation. If we need to guarantee a read-only session, we should only make read operations available to it.

## Anatomy of an orchestrator agent

Let's put the pieces together.

<img id="fig3" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/orchestrator-anatomy.svg" alt="The orchestrator uses the conversation, skills, permissions and tool registry to assemble the model's context. The runtime invokes tools through MCP clients connected to four bounded contexts." />
<p class="text-center"><small>Figure 3: An orchestrator agent interacting with four bounded contexts.</small></p>

Follow the two paths out of the registry in Fig. 3. We use the tool descriptions to [assemble the context](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/Tools/ToolContextProvider.cs) for a turn. Later, if the model proposes a call, we use the corresponding MCP client to make it.

**The selector decides which operations the model can consider. The model decides which to propose. Our application decides whether to invoke them.**

## Following a request across systems

Let's get back to Bob.

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

Here's one possible execution trace with the results abbreviated:

```text
Orders_GetOrderDetails("ORD-8472")
    → Customer: CUST-901
      Product: DESK-OAK-140
      Status: Damaged

Fulfillment_GetStatus("ORD-8472")
    → No fulfillment record yet

Inventory_FindAlternatives("DESK-OAK-140")
    → Amsterdam: 5 oak desks
      Utrecht: 3 black desks

Fulfillment_GetDeliveryOptions()
    → Amsterdam: Saturday delivery, €45 extra
      Utrecht: Friday collection, 14:00–18:00, free
```

Here's one way to present the comparison to Bob:

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/investigation.svg" alt="Two options for ORD-8472: Amsterdam can deliver oak on Saturday for €45 extra. Utrecht offers free collection of a black desk on Friday from 14:00 to 18:00." />

Both options appear to meet Emma's deadline. Neither desk has been reserved.

Where did *before Monday* come from? Neither Orders nor Fulfillment knew about Emma's office opening. Bob supplied that information in the conversation. It changes how we interpret the results without changing the order.

If we compare these particular options often enough, we might build a screen that presents them side by side. In the meantime, Bob can ask a follow-up question about loyalty points and introduce a system we haven't needed so far.

## On whose behalf?

Emma would like to keep the oak finish. Bob asks:

> Request a replacement for ORD-8472 and award Emma 100 goodwill points for the inconvenience.

We're about to change the state of two systems. Who's requesting the replacement? Who should appear in the records as having awarded the points?

Suppose we gave the agent application a service account with permission to perform every operation exposed by our systems. Orders would see the same caller whether the person at the keyboard worked in Customer Support or in the warehouse. We'd have to reproduce the distinction somewhere else.

Let's have the agent act **on behalf of the authenticated user**.

### Delegating the user's identity

Bob signs in. The browser obtains an access token intended for the orchestrator and sends it with the request. Orders is a different resource. The token Bob's browser sent us isn't intended for Orders.

In the Microsoft Entra ID configuration we use the [OAuth 2.0 On-Behalf-Of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) to obtain an access token for Orders on Bob's behalf. We do the same for Customer.

<img id="fig4" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/on-behalf-of.svg" alt="The orchestrator obtains an access token from the identity provider for each system on Bob's behalf, then calls Orders and Customer." />
<p class="text-center"><small>Figure 4: Calling two systems on behalf of the same user. We've omitted the confirmation prompts for now.</small></p>

The language model doesn't need to see any of these tokens. The application attaches the appropriate token to the outgoing MCP request. Each receiving system authenticates the caller and applies its own authorization rules.

Let's introduce Alice, a store manager.

| Capability | Bob | Alice |
| --- | :---: | :---: |
| Read order details | ✓ | ✓ |
| Investigate delivery options | ✓ | ✓ |
| Request a replacement | ✓ | ✓ |
| Award goodwill points | ✓ | ✓ |
| Approve additional shipping expenses | | ✓ |

We can use these differences when assembling the model's context. For example, Fulfillment describes one of its operations as follows:

```csharp
[McpMeta(McpRoleAuthorization.RequiredRole, "Fulfillment.Approve")]
[McpServerTool(Name = "ListPendingApprovals", ReadOnly = true)]
public Task<Progress[]> ListPendingApprovals()
{
    // ...
}
```

MCP allows us to attach additional metadata to a tool through its `_meta` property. We've introduced a convention for communicating the required role to our orchestrator.

When Bob signs in, there's little point presenting the model with an operation for listing managerial approvals. When Alice signs in, the operation becomes available. Fulfillment checks the permission again when the operation is invoked.

Here's another question. Does Bob need permission to reserve inventory in order to request a replacement?

## Before we make a change

Suppose the model proposes the following operations over successive iterations of the loop:

```text
Orders_RequestReplacement(
    orderId: "ORD-8472")

Customer_AwardGoodwillPoints(
    customerId: "CUST-901",
    points: 100,
    awardId: "ORD-8472")
```

Bob has permission to perform both. How do we know that the agent understood him correctly? We'd rather find out that it picked the wrong customer before we award the points.

We can intercept a proposed tool invocation and show Bob the arguments. Microsoft Agent Framework lets us wrap a tool in an `ApprovalRequiredAIFunction` before making it available to the model:

```csharp
public AITool ToAgentTool(ToolDescriptor tool) =>
    RequiresApproval(tool)
        ? new ApprovalRequiredAIFunction(tool.Function)
        : tool.Function;
```

The runtime pauses and the application presents the proposed operation to Bob. We resume the interaction with his response. In the demo we've configured both operations to require individual confirmation.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/confirmation.svg" alt="Bob can check the customer, number of points and award identifier before approving or rejecting the goodwill award." />

What happens if the replacement request succeeds but awarding the points fails?

The two operations are independent in our example. We can tell Bob that we've requested the replacement and couldn't award the points. There's no reason to cancel the replacement.

What if Bob repeats the request because we lost the response? We supplied the order number as the identifier for this goodwill award. Repeating the same request returns the current profile without incrementing the balance again. Reusing the identifier for a different amount results in a conflict.

Now suppose we gave the agent two more instructions: reserve a desk, then release it if the manager declines the shipping expense. Who's going to carry out the second instruction if Bob's shift ends in the meantime?

## Let's close the browser

Orders has accepted the replacement request. Bob signs out.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/after-hours.svg" alt="Bob heads home while a warehouse employee sets aside a desk for ORD-8472." />

We still need to find Emma a desk.

When Orders accepts the replacement, it publishes an `OrderReadyForFulfillment` integration event:

```csharp
await session.Publish(new OrderReadyForFulfillment(
    order.OrderId,
    order.Sku,
    order.Quantity,
    order.WarehouseId));
```

We persist the change to the order and the outgoing message in the same local transaction using the outbox pattern we discussed in [Crossing Boundaries with Integration Events](/2026/08/29/crossing-boundaries-with-integration-events/).

Fulfillment receives the event and starts a business process.

<img id="fig5" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/handover.svg" alt="Orders commits the replacement and the outbox event together before replying Accepted. After Bob signs out, Fulfillment tries Utrecht, holds a desk in Amsterdam and awaits approval for €45." />
<p class="text-center"><small>Figure 5: The business process continues independently of the conversation.</small></p>

Didn't we already know there were no oak desks in Utrecht? We did when Bob asked. Someone might have returned one since then. Besides, Orders accepts replacement requests from callers who haven't investigated the stock at all.

Fulfillment tries the original warehouse first. Utrecht has no oak desks left. Amsterdam can hold one, but shipping it costs an additional €45. Our allowance is €20, so we'll need a manager's decision.

### A durable process manager

A **process manager** keeps track of a business process and decides what to do next as messages arrive. We could persist the state and write the message handlers ourselves, use a saga framework such as MassTransit or NServiceBus, or implement a durable workflow with Temporal or Camunda.

For the demo we're using an [NServiceBus saga](https://docs.particular.net/nservicebus/sagas/). We have one fulfillment process per order. The order number tells us which process to resume. A new `OfferId` identifies each warehouse attempt so a decision about one offer can't authorize another.

To keep the example small, we'll give the manager until the stock hold expires and try just one alternative warehouse. Here's what happens in [FulfillOrderSaga](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Fulfillment/FulfillOrderSaga.cs) after Inventory reports that it has set aside the desk:

```csharp
if (row.ExtraCost <= Allowance)
{
    await Confirm(row, context);
    return;
}

await Save(row, "AwaitingApproval", context);

await context.Publish(new WarehouseApprovalRequested(
    row.OrderId,
    row.OfferId,
    row.WarehouseId,
    row.ExtraCost,
    row.ExpiresAt));

await RequestTimeout(
    context,
    row.ExpiresAt,
    new OfferTimeout(row.OfferId));
```

We've recorded that we're waiting for a decision, published an event announcing it and scheduled a timeout. The message handler can now return.

There's no thread waiting for Alice, no open HTTP request and no language model periodically checking for a decision. The next message might arrive twenty minutes later, after the Fulfillment application has restarted. NServiceBus uses the order number to find the persisted saga data and resume the process.

If the manager declines or the offer expires, Fulfillment asks Inventory to release the hold. Once Inventory acknowledges the release, Fulfillment marks the order as needing attention. Inventory also schedules its own expiry when it creates the hold. It can put the desk back into circulation even if Fulfillment is down.

This answers our earlier question about Bob's permissions. Bob was authorized to request a replacement. Once Orders accepted it, coordinating the reservation became Fulfillment's responsibility. The messages exchanged between Fulfillment and Inventory don't carry Bob's access token.

## Bringing the work to Alice

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/alice.svg" alt="Alice arrives with her coffee. An outstanding shipping expense is waiting for her, even though Bob has gone home." />

Alice opens the application and sees the following at the top of her screen:

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/offer.svg" alt="Warehouse approval for ORD-8472: €45 additional shipping from AMS-01, expiring at 16:50. Alice can investigate, approve €45 or decline." />

Where did this come from? Alice has never participated in Bob's conversation. She might not even have been signed in when Fulfillment requested the approval.

A notification tells Alice that something has happened. The work item tells her what still needs doing. Which of the two do we need to keep?

### A work inbox

Fulfillment maintains a persistent record of the progress of each order. We can retrieve the outstanding approvals by querying that state:

```csharp
public Task<Progress[]> ListPendingApprovals() => db.Progress
    .Where(p => p.Stage == "AwaitingApproval" && p.ExpiresAt > DateTimeOffset.UtcNow)
    .OrderBy(p => p.ExpiresAt)
    .ToArrayAsync();
```

For this application, the rows returned by the query *are* the manager's work inbox. We don't have to keep a second list of tasks in sync with the saga.

The [Work API](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/WorkInbox.cs) is a pair of HTTP endpoints in the orchestrator application. One retrieves outstanding work for the inbox component. The other submits a decision. We could use this API to bring together work from several bounded contexts. Each would still decide which items are outstanding and who can act on them.

When the browser calls `GET /api/work`, the Work API uses the registry and MCP client to invoke `ListPendingApprovals` on Alice's behalf. There's no reason to involve the language model in rendering a list of pending offers.

<img id="fig6" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/work-inbox.svg" alt="The work inbox calls the work API, which uses the tool registry to call Fulfillment over MCP. Fulfillment reads its process state and notifies the inbox through SignalR." />
<p class="text-center"><small>Figure 6: The notification tells the client when to look. Fulfillment tells it what needs attention.</small></p>

Fulfillment hosts a SignalR hub at `/work-updates`. It tells connected clients that something has changed. The notification doesn't contain the order details, the expense or even the identifier of the offer. The client retrieves the current state under the signed-in user's identity. It also refreshes on reconnect and every fifteen seconds.

Suppose Alice's laptop was asleep for half an hour. She might have missed both a request for approval and its expiry. Does she need to receive those two notifications in order? A fresh query tells her everything she needs to know about what's still pending.

What if Customer starts asking managers to review large goodwill awards? Should Alice's browser open a second SignalR connection to Customer?

Fulfillment is the only source of work in our demo. Once we bring work from several systems into the same inbox, I'd put a single hub alongside the Work API. The orchestrator application could subscribe to integration events such as `WarehouseApprovalRequested` on the message bus and tell the relevant clients to refresh their inboxes. We'd want to hear about decisions and expirations as well, so we can remove offers that no longer need attention.

That gives us one hub for Alice's inbox. A warehouse application showing picking instructions might have a hub of its own, even if both applications subscribe to events on the same message bus.

### Investigating an approval

Before authorizing the €45 expense, Alice wants to know whether there's a cheaper alternative. She clicks *Investigate*. The application prepares a question for the agent:

> For ORD-8472, can we deliver before Monday for less than €45?

We're back to the kind of work Bob was doing earlier. Alice can explore the options and ask follow-up questions.

There's a shortcut in the demo worth pointing out. The [inbox component](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/chat-client/src/app/components/work-inbox.ts) supplies *before Monday* in the suggested question. Alice's agent hasn't somehow inherited Bob's conversation. If we want the next representative to know about Emma's office opening, we need to record it somewhere they can find it. We'll come back to that.

Suppose Alice concludes that the expense is justified. Can we let the agent approve it?

## Two kinds of approval

We've already implemented a mechanism for asking a user to approve a tool invocation. Why don't we use it for the warehouse approval as well?

Consider what we're asking in each case. When Bob confirmed the goodwill award, the application was asking:

> May I execute the operation I've just proposed?

When Alice reviews the warehouse offer, Fulfillment is asking:

> Does the business authorize this additional expense?

The first question belongs to an interaction between Bob and the agent. The second exists independently of any conversation.

| | Tool confirmation | Warehouse approval |
| --- | --- | --- |
| Requested by | Agent runtime | Fulfillment |
| Answered by | Current user | Authorized manager |
| Identified by | Tool invocation | Shipping offer |
| Pending state | Agent session | Fulfillment database |
| On acceptance | Invoke the tool | Resume the process |

We've decided that Alice should submit the decision herself. When she clicks *Approve €45*, the browser sends `POST /api/work/{offerId}/true`. The Work API calls `DecideWarehouseChange` through the registry with the offer identifier and Alice's decision.

Why use an MCP tool for a button click? Couldn't we just call Fulfillment over HTTP?

We could. [Fulfillment already exposes both operations over HTTP](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Fulfillment/Program.cs). We've chosen to reuse the MCP clients and delegated authentication we set up for the agent. When we know which tool to call and have its arguments, we can invoke it ourselves.

That leaves us with a problem. We've just registered a tool that Alice may use but that we don't want the model to call, even on her behalf. Here's how Fulfillment describes it:

```csharp
[McpMeta(McpRoleAuthorization.RequiredRole, "Fulfillment.Approve")]
[McpMeta("eshop.nexus/userOnly", true)]
[McpServerTool(Name = "DecideWarehouseChange", Destructive = true)]
public async Task<Progress> DecideWarehouseChange(
    Guid offerId,
    bool approved)
{
    // ...
}
```

Notice the second `McpMeta` attribute. `eshop.nexus/userOnly` is a convention we've introduced in our application. The registry discovers the tool as usual and reads the flag into its description. When selecting tools for the model, we apply the following policy:

```csharp
public bool IsVisible(ToolDescriptor tool) =>
    !tool.UserOnly && (Override(tool)?.Visible ?? true);
```

The Work API can invoke `DecideWarehouseChange` directly. The model never gets it as a callable function. Had we exposed the decision exclusively through Fulfillment's HTTP API, we wouldn't have needed the flag.

<img id="fig7" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-paths.svg" alt="Alice either investigates through the agent runtime and investigation tools, or approves or declines through the work API, which calls DecideWarehouseChange directly. Both reach Fulfillment." />
<p class="text-center"><small>Figure 7: Two ways to use the same MCP infrastructure. Only one involves a language model.</small></p>

Could another MCP client ignore `userOnly`? Yes. The flag tells *our orchestrator* how to present the tool. Fulfillment still has to verify the caller's permission and check that the offer is pending. The metadata alone doesn't prove that a person clicked a button.

### What if two managers click Approve?

Alice and another manager might have the same offer open in their browsers. We can't rely on removing the offer from the second manager's screen quickly enough.

When Fulfillment receives the decision, it retrieves the offer and checks its state and expiry:

```csharp
if (item is not { Stage: "AwaitingApproval" } ||
    item.ExpiresAt <= DateTimeOffset.UtcNow)
{
    throw DomainError.Conflict("Offer no longer pending.");
}
```

What if both requests pass the check before either one saves the change? We've configured the stage as an optimistic concurrency token in Entity Framework Core. The update includes the stage we originally read in its `WHERE` clause. Once one manager changes it, the other update matches no rows. We return a conflict and refresh the inbox.

We record who decided, update the stage and send a local `Decision` message to the saga in one transaction. The saga can now resume.

<img id="fig8" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/decision.svg" alt="Alice’s inbox submits her approval through the Work API. Fulfillment records the decision and resumes the saga. Only after Inventory confirms the hold does Fulfillment tell Orders the order is ready for dispatch." />
<p class="text-center"><small>Figure 8: Resuming the business process after a human decision.</small></p>

Notice the distinction between *decision submitted* and *ready for dispatch*. Alice can authorize the expense. Only Inventory can confirm that we still have the desk. If the hold expired in the meantime, the order goes back to Customer Support.

### Where does state belong?

Imagine Bob signs out, Alice hands over to a colleague and the agent starts with an empty conversation. Suppose Bob has also promised to call Emma back on Friday. What do we need to recover?

| Record | What it tells us |
| --- | --- |
| Conversation | Which alternatives we just compared and what *the black one* refers to |
| Support case | What Emma would accept and who owes her a call by Friday afternoon |
| Fulfillment process | Which offer is current and whether Inventory has confirmed it |
| Work inbox | Which decisions are waiting for the manager on duty |

The demo doesn't implement a support case record. That's why we had to supply Emma's deadline ourselves. The inbox, on the other hand, is a view of information we already persist in Fulfillment.

If we lose the conversation, we may have to ask which desk Bob meant. We should never have to ask the model to reconstruct whether a manager approved an expense.

### Whose authority applies?

Bob was authorized to **initiate** the replacement. Orders records who submitted it. The process can continue without Bob's access token. When securing the messages between applications, we'd give each application its own identity and authorize it to send the commands it needs.

| Action | Whose authority applies? |
| --- | --- |
| Read Emma's order and request a replacement | Bob's delegated permissions |
| Confirm the warehouse hold | Fulfillment's workload identity |
| Approve the additional €45 | The approving manager's permissions |
| Investigate delayed deliveries every morning | An explicitly authorized agent identity, if we assign it that responsibility |

The last row is a different arrangement. An agent that monitors delays and prepares recommendations can have permission to read shipments and create cases without being able to approve costs or issue refunds. *Which software made the call?* and *Whose authority permitted this action?* are separate questions. We want to be able to answer both when we look back at Emma's order.

## Who's orchestrating whom?

We've used the word *orchestration* to describe two different parts of our application. Let's look at the complete picture.

<img id="fig9" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-orchestrations.svg" alt="The orchestrator application reaches Orders, Inventory, Customer and the Fulfillment API over MCP. Orders, Inventory and the Fulfillment process manager exchange messages over a message bus." />
<p class="text-center"><small>Figure 9: Conversational orchestration and durable business process orchestration. <a href="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/reference-architecture.svg">View the domain-independent version</a>.</small></p>

We have separate API operations for retrieving an order, finding alternative desks and looking up delivery estimates. The agent can combine them to compare options for Bob, then call Customer if he asks about Emma's loyalty balance. We didn't have to model a business process for answering that particular question.

Once we accept a replacement, we have to obtain a stock hold, observe the shipping allowance and release the hold if the manager declines. Although the process spans several bounded contexts, Fulfillment owns its coordination. Inventory still decides whether it can hold a desk. Orders still decides whether an order can be replaced.

| | Orchestrator agent | Process manager |
| --- | --- | --- |
| What do we remember? | Conversation and tool results | Process state and outstanding work |
| How do we decide what comes next? | Model, instructions and observations | Explicit business rules |
| What identifies the work? | A conversation and its tool calls | An order and the current offer |
| What happens when Bob leaves? | The interaction can end | The process continues |

Where exactly did one hand over to the other? When Orders committed the replacement request together with the outgoing `OrderReadyForFulfillment` message. The `Accepted` response in Fig. 5 tells the agent that this happened. What if the response never reached us? Fulfillment would still have work to do.

### What's behind a tool?

Suppose Bob asks another question:

> Has anyone already promised Emma compensation for this order?

Emma has contacted Customer Support forty times in the past year. We could add all forty transcripts to Bob's conversation. Alternatively, we could give another agent access to the correspondence and ask it to investigate. While our orchestrator compares delivery options, this *subagent* can work through the transcripts in its own context and return the relevant passages along with references to the original conversations.

Why not write another skill? A skill would tell our orchestrator what to look for. By delegating the investigation we can keep forty transcripts out of its context. The subagent could use that very same skill.

Where does the subagent live? We could run it in the orchestrator application and expose it to the model as a local function. We wouldn't need MCP for that. If the Customer team takes on the investigation, they could offer a new tool through their MCP server:

```text
Customer_InvestigateHistory(
    customerId: "CUST-901",
    orderId: "ORD-8472")
```

Let's put it alongside two tools we already have:

| Tool | What happens behind it? | What do we get back? |
| --- | --- | --- |
| `Inventory_GetStockLevel` | Inventory queries its stock | A snapshot of availability |
| `Orders_RequestReplacement` | Orders accepts the request and publishes an event that starts the fulfillment process | An acknowledgment of the request |
| `Customer_InvestigateHistory` | A Customer agent examines past interactions | Findings we can check against the correspondence |

All three go through the same `tools/call` operation. We don't invoke the fulfillment saga directly. For that matter, how would we know whether Customer used an agent or a search index to find the relevant passages?

**What we do need to know is what the result means.** Imagine telling Emma we've awarded her 100 points because we found a transcript in which somebody promised to do so.

### When do we need a process manager?

Our orchestrator can delegate several investigations, compare the findings and decide whom to ask next. Isn't that what a process manager does?

Suppose the Customer agent hasn't responded. Bob can still discuss delivery options with Emma and tell her he'll get back to her about the compensation.

Now suppose we've asked Inventory to reserve a desk in Utrecht and haven't heard back. Can we go ahead and reserve one in Amsterdam? What if Utrecht has already set one aside and it's the reply that's late?

We could give an agent a skill describing how to handle late replies. We'd still need to record which reservations we'd requested, match each reply to the right attempt and make sure we release any hold we no longer need. If we build that coordination into the agent runtime, we've given it the responsibilities of a process manager.

There's a difference between *not knowing what will happen next* and *not knowing what to do about it*. We don't know whether Alice will approve the expense. We know exactly what to do in either case.

**Consider an agent when it's easier to describe the goal than to prescribe how to reach it. Model a process manager when the business cares how we coordinate the steps and what happens if one of them never completes.**

We can use both. Suppose Fulfillment works with hundreds of carriers, each with different restrictions. Our process manager could ask an agent to investigate alternatives and recommend a warehouse. Fulfillment would still check the shipping allowance, arrange the hold and remember when to release it.

### Try switching the model off

Here's a useful exercise. Submit an order through the HTTP API and let it take the same route through Fulfillment. Can we still find the pending approval in Alice's inbox? What happens if she declines? Does the stock become available again when the offer expires?

The [example project](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/doc/walkthroughs/durable-fulfillment.md) includes a set of checks you can run without a language model. From the repository root, start a fresh demo with a short hold and local authentication disabled:

```sh
Demo__Auth=None Demo__NoUi=true Demo__HoldSeconds=15 dotnet run --project src/EShop.AppHost
```

Once the services are ready, run the following in a second terminal:

```sh
node src/tests/fulfillment.mjs
node src/tests/fulfillment.mjs --expiry
```

The checks create orders, submit decisions through the Work API and compare stock levels before and after each operation. The expiry test waits for the offer to lapse, tries to approve it and expects an HTTP `409 Conflict` and the original stock quantity.

The orchestrator application is still running. We're using its MCP client to submit the decision without executing a single iteration of the agent loop.

We can evaluate the agent separately. Did it identify the right order? Did it consider collection? Did it make any changes during an investigation? Did it tell Bob the replacement had been *requested* or did it tell him the desk was *on its way*?

Two agents might invoke the tools in a different order and produce equally useful results. That last distinction, though, could make for a rather uncomfortable phone call on Monday morning.

## Where does the agent fit?

What if, halfway through the conversation, Emma tells Bob that a colleague can collect a desk on Friday? We might stop looking for a warehouse that can deliver it on Saturday. We still owe Emma an answer about the compensation. Where do we keep track of both?

In **case management** we start with the situation we're trying to resolve. Customer Support owns Emma's case. The goal is to agree on a desk she can get before Monday. We can record what she's willing to consider and when we owe her a call without prescribing the sequence of activities that will resolve her complaint.

<img id="fig10" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/spectrum.svg" alt="From looking up stock through fulfilling a replacement to resolving a complaint, discretion increases. The agent can call an operation, start or check a process and help a case worker compare options." />
<p class="text-center"><small>Figure 10: How can the agent help at different points on the spectrum?</small></p>

Where would we put the agent on this [spectrum of work](/2026/12/14/modeling-the-work-between-systems/#processes-cases-and-business-capabilities)? A single conversation might take us across the whole spectrum. Bob can ask for a stock level, explore alternatives with Emma and then request a replacement. That last step starts the same process as clicking *Request replacement* in the order management application.

Is `investigate-delivery` our case? We can use the same skill to investigate Emma's order today and somebody else's tomorrow. In [Case Management Model and Notation (CMMN)](https://www.omg.org/spec/CMMN/), we could model investigating alternatives as a *discretionary task*, one Bob can add to the plan as he learns more. The skill helps him carry it out.

We can reload a skill from a Markdown file. We can't recover a promise we made to Emma by reading it.

## Back to the business

When people become the integration layer between our systems, it's tempting to give an agent access to the same applications and ask it to follow their training material. Suppose we find these instructions in the cancellation procedure:

```text
1. Cancel the order.
2. Release the inventory reservation.
3. Consider awarding 100 goodwill points for the inconvenience.
```

In our application, the agent can request a cancellation and award goodwill points. It doesn't have a tool for the second step. Inventory listens for `OrderCancelled` and releases the reservation whether Bob, the website or another application initiated the cancellation.

We got rid of one of the representative's jobs before we gave the agent anything to do.

Bob can use the conversation to find out what we can offer Emma. Alice can use it to investigate whether the additional €45 is justified. Both can close their browsers.

How much of this work should we keep doing in a conversation? If representatives keep asking the agent to compare collection with expedited delivery, take those cases back to the people who own Fulfillment. Perhaps collection should be an option in the original process, or something we offer the customer before they have to call us at all. That's a good outcome for an orchestrator agent: one less routine task for anyone, including the agent, to perform.

Who should remember that we owe Emma a call on Friday? Customer Support. That's what we'd add a case record for.

We still owe Emma a desk.

Fulfillment remembers.

## One more question

Before we leave Emma's order, take another look at the investigation. How did the agent know that the product number returned by Orders could be used to query Inventory? Or that the warehouse identifiers in Inventory corresponded to the delivery options in Fulfillment?

We've explained some of this in our tool descriptions and skills. We've left the model to figure out the rest.

Now suppose Alice asks:

> Which customers have experienced more than two delayed deliveries in the last three months and haven't received any compensation?

How many tool calls would it take to answer that question? Do our systems even tell us enough to answer it?

We started with Bob copying a product number from one application to another. Have we just given that job to a language model?

In the next article we'll explore what Domain-Driven Design can teach us about building a **context layer** for AI agents.

## Further reading

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Agent Skills](https://agentskills.io/)
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)
- [OAuth 2.0 On-Behalf-Of Flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)
- [NServiceBus Sagas](https://docs.particular.net/nservicebus/sagas/)
- [Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) by Gregor Hohpe and Bobby Woolf
- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) by Anthropic
