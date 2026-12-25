---
title: "Anatomy of an Orchestrator Agent"
date: 2026-12-14T14:00:00+03:00
draft: false
summary: "How we build a unified workbench across bounded contexts, give an agent access to business capabilities and decide whose authority it uses when the work outlasts the conversation."
tags: ["software-architecture", "domain-driven-design", "ai-agents", "enterprise-integration", "mcp", "distributed-systems"]
---

I’ve done my fair share of systems integration work over the years, maybe more than I wanted to. In large enterprises, I kept hearing the same complaint: getting a complex task done meant jumping between several applications, checking a few dashboards and, of course, working with spreadsheets.

Teams often built their own dashboards. Some all-in-one systems grew into a [*Big Ball of Mud*](https://www.laputan.org/mud/mud.html), running alongside the very applications they were supposed to replace.

Point-to-point integrations and enterprise service buses helped applications exchange data. When two dashboards disagreed, someone still had to figure out where each number came from and which one to trust.

Somewhere along the way, the people using these systems had become the integration layer between them.

**The less time people spend using our software, the better.** Every minute they save navigating applications or moving information between them is a minute they can spend serving customers and running the business.

What if we could describe what we wanted to accomplish in our own words and let the software figure out where to look, what to ask and which options to present?

Let’s see what that might look like.

## Another day in Customer Support

Bob works in Customer Support. He's just received a call from Emma. The oak desk she ordered was damaged. She's opening her office on Monday and would like to know whether we can get her a desk by then. She's willing to consider a different finish and can collect it herself if necessary.

Bob opens the order management application to find out which desk she ordered. He copies the product number into the inventory application, checks the availability of similar desks and opens the fulfillment application to compare delivery options.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/call.svg" alt="Emma calls from her empty office while Bob copies a product number between applications." />

What if Bob could ask the following question instead?

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

We already have most of the information we need. In our example we have four *bounded contexts*, each with its own domain model of the part of the business it serves. For simplicity, we've implemented each as a separate application.

| Bounded context | What it knows about |
| --- | --- |
| Orders | What Emma ordered and what happened to the order |
| Inventory | Which desks are available and where we can reserve one |
| Fulfillment | Delivery options and the progress of a shipment |
| Customer | Previous interactions with Emma and her loyalty points |

What does it mean for a desk to be *available*?

Inventory tells us we have five oak desks in Amsterdam. Can Bob promise Emma one before Monday? For that he'll need to know when Fulfillment can get one to her.

The people managing stock have different concerns from those arranging deliveries. [Conway's law](https://en.wikipedia.org/wiki/Conway%27s_law) gives us a clue as to why those differences tend to find their way into the software we build. Why should Bob have to know where we've drawn the boundaries?

We could build a screen that retrieves the order, checks the stock and lists the delivery options. What if Emma asks whether she can collect a desk in a different finish? What if she'd like to know whether anyone's offered her compensation for the inconvenience?

We know which operations our systems support. We don't necessarily know which ones Bob will need during the call or in what order.

## Before we write a single tool

Let's ask Bob what he'd do if he couldn't find a delivery that met Emma's deadline.

> I'd check whether there's a desk she could collect nearby. Customers don't always know we offer that.

Would we have found that advice in the source code of any of our four applications? It's the sort of thing Bob might tell a new colleague on their first day in Customer Support.

What if we *can* get the desk to Emma in time, but shipping it costs extra?

> I can spend up to an extra €20 on shipping. Anything above that needs a manager's approval.

Bob's given us a useful tip for investigating a complaint and a rule about who can authorize an expense. As we build our agent, we'll have to decide where each belongs. We explored how to discover these rules and practices in [Modeling the Work Between Systems](/2026/12/14/modeling-the-work-between-systems/).

## A unified workbench

Bob has three applications open. Would introducing a fourth one help? Let's give him a single place to investigate Emma's complaint, compare alternatives and request a replacement. We'll call it a **workbench**.

<img id="fig1" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/bob-workbench.svg" alt="Bob asks what Emma can get before Monday. His workbench compares Saturday delivery of an oak desk with Friday collection of a black one." />
<p class="text-center"><small>Figure 1: Bob can compare the options and ask a follow-up question.</small></p>

If Emma asks how late she can collect the black desk on Friday, Bob can ask a follow-up question. Once she's made up her mind, he could request a replacement with the click of a button.

The workbench is our *interaction layer*. The browser talks to one backend, the orchestrator application. Some requests go through an agent. For others we already know which operation to call. We'll follow both paths, starting with Bob's question.

## Giving the model something to do

Suppose we send Bob's question to a large language model. How would it know which desk Emma ordered, let alone how many we have in Amsterdam?

We could retrieve the order, the available stock and the delivery options ourselves and ask the model to compare them against Emma's requirements. That might work quite well.

Now suppose Bob asks:

> Has anyone promised Emma compensation for the inconvenience?

We haven't given the model any of Emma's correspondence. We didn't think we'd need it.

We could keep anticipating the questions Bob might ask and write the corresponding queries. For an order details screen that's probably what we'd do.

What if, instead of deciding in advance which information to retrieve, we described the available operations to the model and let it determine which ones might help?

Let's return to Bob's original question:

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

We'll start with just one operation. Here's an abbreviated function definition:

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

How did `ORD-8472` end up in `orderId`? Bob didn't fill in a form or select an order from a list. Given his question and the function description, the model inferred that retrieving the order might help and that `ORD-8472` looked like the order number. The schema tells it how to express that request.

We didn't write a rule that says *whenever someone mentions an order number, look up the order*.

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

<img id="fig2" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/tool-call.svg" alt="The user asks a question. The application sends it to the language model, which requests GetOrderDetails. The application calls Orders, returns the result to the model, and the model proposes FindAlternatives." />
<p class="text-center"><small>Figure 2: The result of the first tool call helps the model propose the second.</small></p>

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

We could implement this loop ourselves or use a framework such as the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview), [Google's Agent Development Kit](https://google.github.io/adk-docs/) or [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/).

The software around the model that runs this loop, manages the conversation and controls access to tools is often called an **agent harness**.

### Where does the conversation live?

Suppose Bob follows up with:

> What about the black one?

Look at the first line of our loop. If we start every HTTP request with `messages = [userQuestion]`, how will the model know we're talking about a desk?

We need to remember what Bob and the agent discussed on the previous turn. Let's call the state we keep for each conversation a **session**.

Do we need to create a new agent every time someone starts a conversation?

We can create one agent when the orchestrator starts and share it across all conversations. Each time we invoke it, we supply the session for that conversation.

```text
on applicationStartup:
    agent = createAgent()

on messageReceived(user, sessionId, message):
    session = sessions.getOrCreate(user, sessionId)
    return agent.run(message, session)
```

Notice what the agent itself remembers about Bob, Emma and the desk between invocations. Nothing. Each time we invoke it, we pass in the session that tells it what Bob meant by *the black one*.

**The agent is stateless across invocations. The conversation isn't.**

When Bob starts a conversation, the orchestrator creates a session and returns its identifier to the browser. Bob might ask his next question several minutes later. The browser sends the identifier along with the question. Before resuming the conversation, the orchestrator checks that the session belongs to Bob.

<img id="fig3" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/agent-sessions.svg" alt="Bob and Alice send different session IDs. The orchestrator looks up each owner's conversation and passes the corresponding session to the shared agent." />
<p class="text-center"><small>Figure 3: Two conversations, one agent. A second conversation with Bob would get a third session.</small></p>

Bob and Alice can use the same agent without sharing a conversation. Bob could even have two conversations open at the same time, each with its own session.

We persist each session in a database shared by all instances of the orchestrator (in case we scale it horizontally). Bob's next question might reach a different instance from the one that answered his first. We might even have deployed a new version of the application in the meantime. Either way, Bob can pick up where he left off.

So far we've assumed that our application knows about all the available business functions. Who provides them?

## Exposing business capabilities

Let's take a look at Orders. We already have an operation for requesting a replacement:

```text
function RequestReplacement(orderId):
    order = orders.get(orderId)

    if order.status != "Damaged":
        reject("Only damaged orders can start replacement.")

    return submitForFulfillment(order)
```

We expose it through an HTTP endpoint:

```text
POST /orders/{orderId}/replacement → RequestReplacement(orderId)
```

We could write a function in the agent application that calls this endpoint. We'd maintain the function, its description, its parameters and the corresponding HTTP client. We could repeat the exercise for every operation we want to expose from each system.

Alternatively, we can let the systems describe their own capabilities.

### Model Context Protocol

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) defines a standard way for applications to discover and interact with external capabilities. Among other things, an MCP server can advertise a collection of tools, describe their parameters and accept requests to invoke them.

Let's give each of our four applications an MCP server alongside its HTTP API. Orders can now advertise `RequestReplacement` as a tool that takes an order number. What happens when the orchestrator invokes it?

<img id="fig4" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-interfaces.svg?v=3" alt="A web application reaches RequestReplacement through an HTTP endpoint and the agent application through an MCP tool. Both lead to the same operation and the Orders database." />
<p class="text-center"><small>Figure 4: Two interfaces to the same application operation.</small></p>

Both interfaces delegate to the same application operation. If the order isn't damaged, Orders rejects the replacement request regardless of how it reached us.

This is an example of [Ports and Adapters](https://alistair.cockburn.us/hexagonal-architecture/), also known as *Hexagonal Architecture*. The HTTP endpoint and the MCP tool are two adapters through which we can request a replacement. The application operation doesn't need to know which one we used.

What if, instead of exposing `RequestReplacement`, we'd exposed `ChangeOrderStatus`?

Suppose Bob asks:

> Request a replacement for ORD-8472.

Which status should the model supply? `Accepted`, `Processing` or `AwaitingFulfillment`? Would changing the status be enough to get someone in the warehouse to set aside a desk?

We could give the model instructions explaining which status to use and what else to do when someone requests a replacement. Where would we get those instructions from?

Bob has a name for what he wants to accomplish: *request a replacement*. Let's expose that and leave Orders to decide what needs to change.

In Domain-Driven Design we develop a *ubiquitous language* with the people who understand the business. We saw in [Modeling the Work Between Systems](/2026/12/14/modeling-the-work-between-systems/) how that language finds its way into our code. It can find its way into our tool definitions as well.

Look at Bob's request again. How much would a language model have to infer to match it to `RequestReplacement`? How much would it have to know about Orders to accomplish the same thing with a collection of granular CRUD operations?

**The same language that makes our domain model more expressive also helps a language model pick the right tool.** By exposing a replacement request as a single operation, we don't have to teach the agent which records to update, in what order or how to construct a complex payload.

Suppose Orders introduces an additional fraud check before accepting a replacement. How many instructions would we have to give the agent about the new procedure? If Orders owns the procedure, possibly none.

### What's behind a tool?

Suppose Bob asks:

> Has anyone already promised Emma compensation for this order?

Emma has contacted Customer Support forty times in the past year. We could add all forty transcripts to Bob's conversation and ask the model to examine them. But what counts as a promise of compensation? And which passages are we allowed to show Bob?

These are questions for the Customer team. Suppose they implement the investigation with a specialized agent. This *subagent* works through the correspondence in its own context and returns its findings with references to the conversations Bob is allowed to see.

**A domain-specific agent belongs to the bounded context whose knowledge it embodies.** The Customer team owns the subagent's instructions and tools and enforces the rules governing access to the correspondence. What would they have to tell our orchestrator about their agent?

Here's how they might advertise the operation, alongside two we already have. These are abbreviated examples of the tool definitions we'd get back from the three MCP servers:

```json
[
  {
    "name": "GetStockLevel",
    "description": "Check current stock at a warehouse. This doesn't reserve it.",
    "inputSchema": {
      "type": "object",
      "properties": { "sku": { "type": "string" }, "warehouseId": { "type": "string" } },
      "required": ["sku", "warehouseId"]
    },
    "annotations": { "readOnlyHint": true }
  },
  {
    "name": "RequestReplacement",
    "description": "Request a replacement for a damaged order. Acceptance starts fulfillment. Shipment isn't guaranteed.",
    "inputSchema": {
      "type": "object",
      "properties": { "orderId": { "type": "string" } },
      "required": ["orderId"]
    }
  },
  {
    "name": "InvestigateCustomerHistory",
    "description": "Find compensation promises for this order. Cite the original correspondence.",
    "inputSchema": {
      "type": "object",
      "properties": { "customerId": { "type": "string" }, "orderId": { "type": "string" } },
      "required": ["customerId", "orderId"]
    },
    "annotations": { "readOnlyHint": true }
  }
]
```

Which field tells us that the third operation uses a language model?

None of them. Let's see what happens behind each of these tools.

<img id="fig5" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/business-capabilities.svg" alt="The same MCP interface reaches an Inventory query, an Orders operation that starts a Fulfillment saga through an event, and a proposed Customer subagent that examines correspondence." />
<p class="text-center"><small>Figure 5: Three ways to implement a capability. The Customer investigation is a proposed extension.</small></p>

**A single query.** Inventory reads the stock level at the warehouse. Once we've received the answer, there's nothing left for Inventory to do.

**A business process.** Orders accepts the replacement request and records an `OrderReadyForFulfillment` event in the same transaction. When Fulfillment receives the event, it starts a *saga*. A *process manager* asks Inventory to reserve a desk and, under certain circumstances, waits for a manager's approval. We've written the rules for those steps in code. All the agent had to do was invoke `RequestReplacement`.

**Another agent.** Customer gives a subagent Bob's question, access to the correspondence and instructions to cite its sources. We leave it to the subagent to decide which conversations to examine and when to stop looking.

Customer could replace the subagent with a search index tomorrow. As long as we still get the supporting passages, would Bob notice? He might well notice if we told him we'd *awarded* Emma 100 points because we found a transcript in which somebody *promised* to do so.

**The three tools share an invocation contract. We still have to understand what each result means.** An optional `outputSchema` can describe the structure of a result. A field called `status` of type `string` won't tell us whether `Accepted` means the warehouse has set aside a desk. That's part of the contract we have to agree on with Orders.

The [MCP tool definition](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) also lets us supply `annotations` such as `readOnlyHint` and additional metadata in `_meta`. A hint helps a client present a tool. It doesn't enforce access to the operation.

### Discovering and invoking tools

When the agent application connects to an MCP server, it can ask for its list of tools using `tools/list`. Here's a selection of the operations our servers advertise:

| Server | Tools |
| --- | --- |
| Orders | `GetOrderDetails`, `RequestReplacement`, `CancelOrder` |
| Inventory | `GetStockLevel`, `FindAlternatives`, `ListInventory` |
| Fulfillment | `GetStatus`, `GetDeliveryOptions`, `ListPendingApprovals` |
| Customer | `GetCustomerProfile`, `AwardGoodwillPoints`, `LogInteraction` |

What if Orders also advertises a tool called `GetStatus`? How would the model tell the two apart?

When our application adds a tool to its **tool registry**, it prefixes the name we'll show the model with the name we've given the server in our configuration. That's our convention. MCP doesn't prescribe it. We keep the original name alongside the MCP client we'll use to invoke the tool.

| Name presented to the model | MCP client | Original tool name |
| --- | --- | --- |
| `Inventory_GetStockLevel` | Inventory | `GetStockLevel` |
| `Orders_RequestReplacement` | Orders | `RequestReplacement` |
| `Fulfillment_GetStatus` | Fulfillment | `GetStatus` |
| `Customer_GetCustomerProfile` | Customer | `GetCustomerProfile` |

Suppose the model requests `Inventory_GetStockLevel`. We look up the first entry and use the Inventory MCP client to send the following request, omitting the JSON-RPC envelope:

```json
{
  "method": "tools/call",
  "params": {
    "name": "GetStockLevel",
    "arguments": { "sku": "DESK-OAK-140", "warehouseId": "UTR-01" }
  }
}
```

Notice that the prefix has disappeared. Inventory advertised `GetStockLevel`. As far as Inventory is concerned, there's no such tool as `Inventory_GetStockLevel`.

We can now connect another MCP server without writing an application-specific HTTP client. We still have to decide which of its capabilities to make available and how to describe them.

What happens if the Inventory team deploys a new version with an additional tool? An MCP server can send a `notifications/tools/list_changed` notification. When our registry receives one, it retrieves that server's tool list again. Subsequent turns can use the updated catalog.

### How many tools does the model need?

Bob and Alice share an agent. Does that mean the model gets the same set of tools when answering their questions?

Let's go back to our agent loop:

```text
response = model.generate(messages, availableTools)
```

Where did `availableTools` come from?

When we create the agent, we give it a **context provider**. Before each turn, the provider consults the registry's current catalog and selects tools for the person asking the question. Suppose Alice asks to see outstanding approvals while Bob investigates Emma's order. The provider can include `Fulfillment_ListPendingApprovals` in Alice's turn and leave it out of Bob's.

Our application is small enough to include all the tools available to Bob with every request. Now imagine an organization with fifty applications, each exposing a hundred operations. If Bob is looking for a desk, does the model need to know how to generate a payroll report?

The conversation, previous tool results, instructions and available tool definitions all take up space in the model's **context**. Including thousands of tools also gives the model a lot of operations to choose from, some with similar names and descriptions.

How could we narrow the list down to the tools most relevant to Bob's question? One way to build a **tool selector** is to compare words from Bob's latest message with the names of the systems and the names and descriptions of their tools. Let's take the best match from each system before considering the second-best matches. Otherwise, a dozen similarly named operations from Orders could crowd out Inventory entirely.

There's another problem. Suppose Bob follows up with:

> What about the black one?

How many tool descriptions do you suppose contain the word *black*? The selector also keeps recently used tools available. We might need `Inventory_FindAlternatives` again, even though Bob hasn't mentioned inventory, desks or alternatives.

Suppose we're waiting for Bob to confirm a replacement. How well would `Orders_RequestReplacement` rank against *Yes, go ahead*? We keep tools with pending proposals available too. Bob still has to click *Confirm* before we invoke the tool.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/tool-discovery.svg" alt="The registry discovers GetStockLevel from Inventory. For Bob's request the context provider selects Inventory_GetStockLevel. When the model proposes it, the runtime looks up the original name and calls Inventory." />

What if we leave out a useful tool on the very first turn? An experienced representative might know to check collection options whenever a delivery is late. Where do we find that knowledge?

## Teaching the agent how we work

Let's give Bob's question and our collection of tools to someone who joined Customer Support this morning. Would they know what to do?

They might find a desk in Amsterdam and tell Emma we can deliver it on Saturday. An experienced representative would know to check the delivery options as well as the stock, and to be careful about what we can promise before we've reserved the desk.

Some of that *tribal knowledge* might already be in our training materials and support playbooks. How do we make the relevant parts available to the agent?

### Skills

A skill combines a description of a particular kind of work with instructions for carrying it out. Here's how we could write an `investigate-delivery` skill using the [Agent Skills](https://agentskills.io/) format:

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

We can read the descriptions from our `SKILL.md` files at startup. Before each turn we compare the words in Bob's latest message with those descriptions. *Damaged* and *collection* match `investigate-delivery`.

Notice that the skill names four tools. We set aside room for them even if Bob's question doesn't mention delivery options. Bob doesn't have to know that delivery estimates come from Fulfillment.

We only offer tools Bob has permission to use. If he lacks a role required by one of the four, we also leave the skill's instructions out of the model's context.

Where should we put the following instruction?

> Any additional shipping expense above €20 requires approval from a manager.

We could include it in a skill. That might help the agent explain to Bob why we're waiting for a decision. What happens if the model overlooks it? Or if someone requests a replacement through the website?

Fulfillment needs to enforce the allowance independently of what we've told the model.

**A useful test for an instruction is to ask what happens if the agent ignores it.** For instance, our skill asks the agent to refrain from making changes during an investigation. If we need to guarantee a read-only session, we should only make read operations available to it.

### Who owns a skill?

Who would have written `investigate-delivery` before we introduced the agent? Probably the person who teaches new representatives how to handle a call like Emma's. The instructions mention three bounded contexts. The procedure belongs to Customer Support.

Now imagine a discrepancy between the number of desks on a warehouse shelf and the number in Inventory. Who knows which receipts to check before we adjust the stock? Would we ask the team maintaining the orchestrator to keep those instructions up to date?

| Skill | Who maintains the instructions? |
| --- | --- |
| `investigate-delivery` | Customer Support |
| `investigate-stock-discrepancy` | Inventory |
| `evaluate-shipping-alternatives` | Fulfillment |
| `investigate-customer-history` | Customer |

We could bundle `investigate-delivery` with the orchestrator. If several applications need the warehouse procedure, Inventory could publish a versioned package or make it available through a catalog. We'd have to agree on how to discover and load it. MCP's `tools/list` doesn't discover `SKILL.md` files.

What if understanding the instructions requires knowing the difference between *received*, *inspected* and *available for reservation* in Inventory? We might prefer to ask Inventory to investigate the discrepancy and give us the findings. Their agent could use the very same skill behind an MCP tool.

What about `investigate-customer-history`? If Customer changes what counts as a promise of compensation, whose instructions should we have to update?

That skill belongs with Customer's subagent. The Customer Support playbook can tell the orchestrator to check for an earlier promise before offering compensation. **The orchestrator knows when to ask. Customer knows how to answer.**

## Anatomy of an orchestrator agent

Let's put the pieces together.

<img id="fig6" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/orchestrator-anatomy.svg" alt="The orchestrator's agent harness uses the conversation, skills, permissions and tool registry to assemble the model's context. The runtime invokes tools through MCP clients connected to four bounded contexts." />
<p class="text-center"><small>Figure 6: An orchestrator agent interacting with four bounded contexts.</small></p>

Suppose we replaced the language model tomorrow. What would we still need? We'd have to keep track of Bob's conversation, decide which tools to show the new model and know when to ask Bob for confirmation before invoking one.

That's the job of our agent harness. A framework can run the loop for us. We still have to supply the parts that know about Bob, our support playbooks and the operations our systems expose.

Let's fill in the `createAgent()` step we saw earlier. Here's what we do once when the orchestrator starts:

```text
on applicationStartup:
    registry = discoverTools(mcpServers)
    skills = loadSkills()
    provider = createContextProvider(registry, skills)
    agent = createAgent(provider)
```

Here's what the provider does each time Bob asks a question:

```text
function provideContext(user, session, message):
    allowed = registry.tools.filter(tool => availableToModel(tool, user))
    relevantSkills = skills.match(message, allowed)
    tools = selectTools(allowed, message, session.history,
                        session.pendingProposals, relevantSkills)

    return { tools: tools, instructions: relevantSkills.instructions }
```

What happens inside `selectTools`? Let's put together the rules we've encountered so far.

```text
function selectTools(allowed, message, history, pending, skills):
    pinned = toolsReferencedBy(skills)
           ∪ recentlyUsedTools(history)
           ∪ toolsAwaitingConfirmation(pending)

    selected = pinned ∩ allowed
    ranked = rankByRelevance(message, allowed - selected)

    for tool in roundRobinByServer(ranked):
        if selected.count >= toolBudget:
            break
        selected.add(tool)

    return selected
```

We keep only the pinned tools still available to Bob. Then we take the best remaining match from each server in turn until we run out of matches or fill the budget. The budget is a soft limit. If we've already pinned more tools than that, we keep them all.

Suppose Bob now asks about Emma's loyalty points. The provider can include `Customer_GetCustomerProfile` this time. **We reuse a stateless agent across conversations, persist a session for each conversation and assemble the model's context afresh on every turn.**

Follow the two paths out of the registry in Fig. 6. We use the tool descriptions to assemble the context for a turn. Later, if the model proposes a call, we use the corresponding MCP client to make it.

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

With Microsoft Entra ID, for example, we could use the [OAuth 2.0 On-Behalf-Of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) to obtain an access token for Orders on Bob's behalf. We'd do the same for Customer.

<img id="fig7" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/on-behalf-of.svg" alt="The orchestrator obtains an access token from the identity provider for each system on Bob's behalf, then calls Orders and Customer." />
<p class="text-center"><small>Figure 7: Calling two systems on behalf of the same user. We've omitted the confirmation prompts for now.</small></p>

The language model doesn't need to see any of these tokens. The application attaches the appropriate token to the outgoing MCP request. Each receiving system authenticates the caller and applies its own authorization rules.

Remember the €20 shipping allowance Bob told us about? Alice, the store manager, can authorize an expense above that amount. Bob can't.

| Capability | Bob | Alice |
| --- | :---: | :---: |
| Read order details | ✓ | ✓ |
| Investigate delivery options | ✓ | ✓ |
| Request a replacement | ✓ | ✓ |
| Award goodwill points | ✓ | ✓ |
| Approve additional shipping expenses | | ✓ |

We can use these differences when assembling the model's context. Here's part of the tool definition Fulfillment might advertise for listing outstanding approvals:

```json
{
  "name": "ListPendingApprovals",
  "annotations": { "readOnlyHint": true },
  "_meta": { "example.com/requiredRole": "Fulfillment.Approve" }
}
```

MCP gives us the `_meta` property. We've agreed with Fulfillment to use `example.com/requiredRole` to tell the orchestrator which role the caller needs.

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

Remember `execute(call)` in our agent loop? Let's give it access to the signed-in user and the conversation. This is where we can intercept a proposed invocation and show Bob the arguments:

```text
function execute(call, user, session):
    tool = registry.resolve(call.name)
    authorizeAgentCall(user, tool, call.arguments)

    if requiresConfirmation(tool):
        requestId = session.saveProposal(call)
        suspendForConfirmation(requestId, call)
    else:
        return tool.invoke(call.arguments, user)
```

Let's ask Bob to confirm each operation separately. At `suspendForConfirmation` the runtime pauses the loop and returns the proposal to the workbench. We haven't invoked the tool yet.

What stops us from confusing the two proposals? When Bob clicks *Confirm*, the browser sends back the request identifier and his decision. We retrieve the original call from Bob's session and remove it from the pending proposals in one operation. The browser doesn't have to send us the customer and the amount a second time.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/confirmation.svg" alt="Bob can check the customer, number of points and award identifier before approving or rejecting the goodwill award." />

Here's how we finish the suspended call when Bob responds:

```text
function respondToConfirmation(requestId, decision, user, session):
    call = session.takeProposal(requestId)
    if decision != "Confirm":
        return cancelled()

    tool = registry.resolve(call.name)
    authorizeAgentCall(user, tool, call.arguments)
    return tool.invoke(call.arguments, user)
```

Why check Bob's permissions again? He might have left the proposal open all afternoon. We check what he's allowed to do now, then resume the loop with the result of the call or the cancellation.

What happens if the replacement request succeeds but awarding the points fails?

The two operations are independent in our example. We can tell Bob that we've requested the replacement and couldn't award the points. There's no reason to cancel the replacement.

What if Bob repeats the request because we lost the response? We supplied the order number as the identifier for this goodwill award. Repeating the same request returns the current profile without incrementing the balance again. Reusing the identifier for a different amount results in a conflict.

Now suppose we gave the agent two more instructions: reserve a desk, then release it if the manager declines the shipping expense. Who's going to carry out the second instruction if Bob's shift ends in the meantime?

## Let's close the browser

Orders has accepted the replacement request. Bob signs out.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/after-hours.svg" alt="Bob heads home while a warehouse employee sets aside a desk for ORD-8472." />

We still need to find Emma a desk.

What happened inside `submitForFulfillment` when Orders accepted the replacement?

```text
transaction:
    order.status = "Accepted"
    orders.save(order)

    outbox.add(OrderReadyForFulfillment(
        order.id, order.sku, order.quantity, order.warehouseId))
```

We persist the change to the order and the outgoing integration event in the same local transaction. Once it commits, we can publish the event even if Bob never receives the response. That's the outbox pattern we discussed in [Crossing Boundaries with Integration Events](/2026/08/29/crossing-boundaries-with-integration-events/).

Fulfillment receives the event and starts a business process.

<img id="fig8" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/handover.svg" alt="Orders commits the replacement and the outbox event together before replying Accepted. After Bob signs out, Fulfillment tries Utrecht, holds a desk in Amsterdam and awaits approval for €45." />
<p class="text-center"><small>Figure 8: The business process continues independently of the conversation.</small></p>

Didn't we already know there were no oak desks in Utrecht? We did when Bob asked. Someone might have returned one since then. Besides, Orders accepts replacement requests from callers who haven't investigated the stock at all.

Fulfillment tries the original warehouse first. Utrecht has no oak desks left. Amsterdam can hold one, but shipping it costs an additional €45. Our allowance is €20, so we'll need a manager's decision.

### A durable process manager

A **process manager** keeps track of a business process and decides what to do next as messages arrive. We could persist the state and write the message handlers ourselves, use a saga framework such as MassTransit or NServiceBus, or implement a durable workflow with Temporal or Camunda.

We'll have one fulfillment process per order. The order number tells us which process to resume. A new `OfferId` identifies each warehouse attempt so a decision about one offer can't authorize another.

To keep the example small, we'll give the manager until the stock hold expires and try just one alternative warehouse. Here's what Fulfillment does when Inventory reports that it has set aside the desk:

```text
on StockHeld(offer):
    if offer.extraCost <= shippingAllowance:
        confirmHold(offer)
        return

    process.stage = "AwaitingApproval"
    process.currentOffer = offer

    publish WarehouseApprovalRequested(
        process.orderId, offer.id, offer.warehouseId,
        offer.extraCost, offer.expiresAt)

    schedule OfferTimeout(offer.id) at offer.expiresAt
```

We've recorded that we're waiting for a decision, published an event announcing it and scheduled a timeout. The message handler can now return.

There's no thread waiting for Alice, no open HTTP request and no language model periodically checking for a decision. The next message might arrive twenty minutes later, after the Fulfillment application has restarted. Fulfillment uses the order number to load the process state and the offer identifier to check that the message concerns the current hold.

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

```sql
SELECT OrderId, OfferId, WarehouseId, ExtraCost, ExpiresAt
FROM FulfillmentProgress
WHERE Stage = 'AwaitingApproval'
  AND ExpiresAt > CURRENT_TIMESTAMP
ORDER BY ExpiresAt;
```

For this application, the rows returned by the query *are* the manager's work inbox. We don't have to keep a second list of tasks in sync with the saga.

Let's give the orchestrator a **Work API** with two HTTP endpoints. One retrieves outstanding work for the inbox component. The other submits a decision. We could use this API to bring together work from several bounded contexts. Each would still decide which items are outstanding and who can act on them.

When the browser calls `GET /api/work`, the Work API uses the registry and MCP client to invoke `ListPendingApprovals` on Alice's behalf. There's no reason to involve the language model in rendering a list of pending offers.

### One connection for the workbench

What if Customer starts asking managers to review large goodwill awards? Should Alice's browser open a second SignalR connection to Customer? How many applications would her browser have to know about by the time we're done?

Let's host **one SignalR hub in the orchestrator**, alongside the Work API. Fulfillment publishes `WarehouseApprovalRequested` on the message bus. A handler in the orchestrator subscribes to that event and tells the workbench to refresh. We also want Fulfillment to publish events when someone decides an offer or it expires, so it disappears from the other managers' inboxes.

<img id="fig9" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/work-inbox.svg" alt="Fulfillment publishes an event on the bus. The orchestrator notifies the workbench through its SignalR hub. The inbox queries the Work API, which calls Fulfillment over MCP on Alice's behalf." />
<p class="text-center"><small>Figure 9: The notification tells the client when to look. Fulfillment tells it what needs attention.</small></p>

Notice how much information we discard along the way. The event identifies the order, the offer, the warehouse, the cost and the deadline. The message on `/work-updates` says `changed`. The workbench asks for the current list under Alice's identity. When Customer joins in, we add a subscription and a query in the orchestrator. Customer doesn't need to know that Alice has a browser open.

Suppose Alice's laptop was asleep for half an hour. She might have missed both a request for approval and its expiry. Does she need to receive those two notifications in order? A fresh query tells her everything she needs to know about what's still pending.

### Investigating an approval

Before authorizing the €45 expense, Alice wants to know whether there's a cheaper alternative. She clicks *Investigate*. The application prepares a question for the agent:

> For ORD-8472, can we deliver before Monday for less than €45?

We're back to the kind of work Bob was doing in Fig. 1. Alice can explore the options and ask follow-up questions without losing sight of the offer she's deciding on.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/workbench.svg" alt="Alice's workbench shows the pending €45 shipping decision alongside her investigation of delivery and collection options for ORD-8472." />

Where did *before Monday* come from this time? Look at the columns we retrieved for Alice's inbox. `ExpiresAt` tells us when the warehouse will release the desk. It tells us nothing about Emma's office opening. Alice hasn't inherited Bob's conversation. If we want the workbench to suggest that question, we'll have to record Emma's deadline somewhere Alice can find it.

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

We've decided that Alice should submit the decision herself. When she clicks *Approve €45*, the browser sends the offer identifier and Alice's decision to the Work API. The Work API calls `DecideWarehouseChange` through the registry on her behalf.

Why use an MCP tool for a button click? Couldn't we just call Fulfillment over HTTP?

We could. We've chosen to reuse the MCP clients and delegated authentication we set up for the agent. When we know which tool to call and have its arguments, we can invoke it ourselves.

That leaves us with a problem. We've just registered a tool that Alice may use but that we don't want the model to call, even on her behalf. Here's the relevant part of its definition:

```json
{
  "name": "DecideWarehouseChange",
  "description": "Approve or decline a warehouse offer.",
  "_meta": {
    "example.com/requiredRole": "Fulfillment.Approve",
    "example.com/userOnly": true
  }
}
```

Both tools require the same role. What distinguishes *deciding* an offer from *listing* the offers is a second convention, `example.com/userOnly`. The registry reads the flag when it discovers the tool. Here's how we use it when selecting tools for the model:

```text
function availableToModel(tool, user):
    return tool.enabled
       and not tool.userOnly
       and user.hasPermission(tool)
```

The Work API can invoke `DecideWarehouseChange` directly. The model never gets it as a callable function. We apply the same check in `authorizeAgentCall` in case the model proposes an operation we haven't offered it. Had we exposed the decision exclusively through Fulfillment's HTTP API, we wouldn't have needed the flag.

<img id="fig10" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-paths.svg" alt="Alice either investigates through the agent runtime and investigation tools, or approves or declines through the work API, which calls DecideWarehouseChange directly. Both reach Fulfillment." />
<p class="text-center"><small>Figure 10: Two ways to use the same MCP infrastructure. Only one involves a language model.</small></p>

Could another MCP client ignore `userOnly`? Yes. The flag tells *our orchestrator* how to present the tool. Fulfillment still has to verify the caller's permission and check that the offer is pending. The metadata alone doesn't prove that a person clicked a button.

### What if two managers click Approve?

Alice and another manager might have the same offer open in their browsers. We can't rely on removing the offer from the second manager's screen quickly enough.

What if both requests read `AwaitingApproval` before either one saves the decision? Let's have Fulfillment check the offer's state and expiry as part of the update itself:

```sql
UPDATE FulfillmentProgress
SET Stage = 'DecisionSubmitted',
    Approved = :approved,
    DecidedBy = :managerId
WHERE OfferId = :offerId
  AND Stage = 'AwaitingApproval'
  AND ExpiresAt > CURRENT_TIMESTAMP;
```

Once one manager's decision commits, the other update matches no rows. We return a conflict and refresh the second manager's inbox. The same thing happens if the offer has expired.

Only the successful update gives us a decision to act on. We record who decided, update the stage and enqueue a local `Decision` message for the saga in one transaction. The saga can now resume.

<img id="fig11" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/decision.svg" alt="Alice’s inbox submits her approval through the Work API. Fulfillment records the decision and resumes the saga. Only after Inventory confirms the hold does Fulfillment tell Orders the order is ready for dispatch." />
<p class="text-center"><small>Figure 11: Resuming the business process after a human decision.</small></p>

Notice the distinction between *decision submitted* and *ready for dispatch*. Alice can authorize the expense. Only Inventory can confirm that we still have the desk. If the hold expired in the meantime, the order goes back to Customer Support.

## Where does state belong?

Suppose Bob has promised to call Emma back on Friday. He signs out, Alice hands over to a colleague and we restart the orchestrator. What do we need to recover?

| What do we need? | Who keeps it? | After the orchestrator restarts |
| --- | --- | --- |
| What Bob meant by *the black one* | Orchestrator, in the persisted session | Available when Bob resumes the conversation |
| Proposed goodwill award awaiting Bob's confirmation | Orchestrator, in the same session | Still awaiting Bob's confirmation |
| Accepted replacement request | Orders, in its database | Recorded against the order |
| Desk set aside in Amsterdam | Inventory, in its database | Held until confirmed, released or expired |
| Which warehouse attempt to resume | Fulfillment, in the persisted saga | Loaded on the next message |
| Which offer still needs approval | Fulfillment, in the progress record | Queryable until decided or expired |
| Alice's work inbox | Orchestrator, by querying the sources of work | Rebuilt on refresh |
| Who owes Emma a call on Friday | Customer Support, in a case record | Recoverable if we recorded the promise |

We can rebuild Alice's inbox from information we already persist in Fulfillment. Can we do the same for Bob's promise to call Emma? So far we haven't given Customer Support anywhere to record it or Emma's deadline.

Suppose we deleted Bob's conversation. Would that cancel the replacement request? Would the offer disappear from Alice's inbox?

We can look up the replacement request in Orders and the outstanding offer in Fulfillment. We should never have to ask the model to reconstruct whether a manager approved an expense.

We've persisted every message and every tool result. Will any of them release a desk when the hold expires? We still need someone to schedule the timeout, recognize which offer it refers to and decide what to do about it. **Persisting a conversation doesn't turn the agent into a process manager.**

## Whose authority are we using?

If we looked up who authorized the replacement, the €45 expense and the reservation of the desk, how many names would we expect to find?

Orders records Bob as the person who submitted the replacement. Fulfillment records Alice as the manager who approved the expense. Which of them sent Inventory the `ConfirmHold` command?

### A workload identity for the process manager

Neither. Once Fulfillment has a decision, its process manager has to act on it. Alice might click *Approve* and sign out before the message reaches Inventory. We don't want the outcome to depend on how long her access token has left to run.

Here's how we'd secure the messaging side of the application. We'd give the service hosting the saga a *workload identity*. We could use a managed identity to authenticate Fulfillment to a broker that supports it. We'd grant Fulfillment permission to send `HoldStock`, `ConfirmHold` and `ReleaseHold` to Inventory. Inventory needs permission to receive them and send the corresponding replies. We don't need a new identity for every order.

Where do we enforce those permissions? A broker might only let us grant access to a queue. If anybody who can send a stock inquiry to that queue can also send `ConfirmHold`, defining two message types hasn't bought us much. We could put reservation commands on a separately protected queue. If Inventory needs to verify the original sender itself, we need a trustworthy way to carry that identity through the messaging infrastructure. An arbitrary `SentBy` header won't do.

We can keep the initiator in the audit trail and use the order and offer identifiers to find the work. A correlation identifier lets us follow the exchange, and recording which message caused the next one helps us explain why we sent `ConfirmHold`. None of that requires storing Bob's bearer token in the saga.

### When does the agent need an identity of its own?

Suppose the head of Customer Support asks us to do the following:

> Every morning at eight, find the deliveries likely to be late. Investigate alternatives and open a case for each customer we ought to call.

On whose behalf do we call Orders at eight on Sunday morning?

<img id="fig12" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/identity-and-authority.svg" alt="Bob delegates access to the orchestrator. Fulfillment uses its service identity to reserve inventory. A scheduled monitoring agent uses its own permissions to read deliveries and open cases." />
<p class="text-center"><small>Figure 12: A person, a business event and a schedule can start work. We still have to decide whose authority applies to each operation.</small></p>

For this extension we'd give the delivery monitoring agent its own identity. We could start with a dedicated workload identity and use the [OAuth client credentials flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow) to obtain application access tokens. [Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/) is another option for managing identities specifically for agents.

The runtime obtains a token for the intended resource. The model doesn't handle credentials or choose which identity to use. Each receiving application has to accept application identities and authorize the operations it makes available to them. Our existing delegated user permissions alone wouldn't be enough.

| What may the monitor do? | What must it leave to someone else? |
| --- | --- |
| Read orders at risk of missing their delivery date | Request a replacement |
| Check stock and delivery estimates | Reserve a desk or authorize extra shipping |
| Open a case with the alternatives it found | Promise a delivery date or issue a refund |

If we run the monitor and Bob's interactive agent on the same infrastructure, should Bob be able to ask his agent to *use the monitor's permissions*? We'd bind the monitor's credentials to its own execution environment and give the interactive agent no access to them. Leaving a tool out of a prompt wouldn't establish that boundary.

| | Interactive investigation | Fulfillment saga | Morning investigation |
| --- | --- | --- | --- |
| What starts it? | Bob's question | An accepted order | A schedule |
| Whose authority applies? | Bob's, delegated to the application | Fulfillment's workload identity | The monitor's assigned identity |
| What determines the next step? | Bob and the model, within the available tools | Explicit rules and incoming messages | The assigned goal, instructions and observations |
| Who can change its remit? | The owners of the operations Bob can use | Fulfillment | The monitor's business owner and the teams granting access |

### What if one agent calls another?

Back to the forty transcripts. May the Customer agent read all of them if Bob is only allowed to read ten?

If we're offering Bob a search of the correspondence he can read, we could carry his delegated identity to the document service. It would restrict the search to those ten. If instead Customer offers an operation answering *Has compensation already been promised?*, it might authorize Bob to ask that particular question and use its own identity to examine internal records. Customer would have to decide exactly what it may disclose. Even a quotation or a link to a restricted transcript could give away information Bob shouldn't see.

We could also assign an investigation to an independently authorized agent that picks it up later. We'd have to authorize the assignment, define what the agent may examine and check who may retrieve the findings. Being called through MCP settles none of those questions.

**Delegating work and delegating authority are two different decisions.**

## Who's orchestrating whom?

We've used the word *orchestration* to describe two different parts of our application. Let's put them in the same picture, using the single hub we designed for the workbench in Fig. 9.

<img id="fig13" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-orchestrations.svg" alt="The workbench uses chat and work APIs in the orchestrator. Both share MCP clients. Orders, Inventory and Fulfillment exchange messages. The orchestrator subscribes to events to refresh the inbox through SignalR." />
<p class="text-center"><small>Figure 13: Conversational orchestration and durable business process orchestration. <a href="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/reference-architecture.svg">View the domain-independent version</a>.</small></p>

We have separate API operations for retrieving an order, finding alternative desks and looking up delivery estimates. The agent can combine them to compare options for Bob, then call Customer if he asks about Emma's loyalty balance. We didn't have to model a business process for answering that particular question.

Once we accept a replacement, we have to obtain a stock hold, observe the shipping allowance and release the hold if the manager declines. Although the process spans several bounded contexts, Fulfillment owns its coordination. Inventory still decides whether it can hold a desk. Orders still decides whether an order can be replaced.

| | Orchestrator agent | Process manager |
| --- | --- | --- |
| What do we remember? | Conversation and tool results | Process state and outstanding work |
| How do we decide what comes next? | Model, instructions and observations | Explicit business rules |
| What identifies the work? | A conversation and its tool calls | An order and the current offer |
| What happens when Bob leaves? | The interaction can end | The process continues |

Where exactly did one hand over to the other? When Orders committed the replacement request together with the outgoing `OrderReadyForFulfillment` message. The `Accepted` response in Fig. 8 tells the agent that this happened. What if the response never reached us? Fulfillment would still have work to do.

### When do we need a process manager?

Our orchestrator can delegate several investigations, compare the findings and decide whom to ask next. Isn't that what a process manager does?

Suppose the Customer agent hasn't responded. Bob can still discuss delivery options with Emma and tell her he'll get back to her about the compensation.

Now suppose we've asked Inventory to reserve a desk in Utrecht and haven't heard back. Can we go ahead and reserve one in Amsterdam? What if Utrecht has already set one aside and it's the reply that's late?

We could give an agent a skill describing how to handle late replies. We'd still need to record which reservations we'd requested, match each reply to the right attempt and make sure we release any hold we no longer need. If we build that coordination into the agent runtime, we've given it the responsibilities of a process manager.

There's a difference between *not knowing what will happen next* and *not knowing what to do about it*. We don't know whether Alice will approve the expense. We know exactly what to do in either case.

**Consider an agent when it's easier to describe the goal than to prescribe how to reach it. Model a process manager when the business cares how we coordinate the steps and what happens if one of them never completes.**

We can use both. Suppose Fulfillment works with hundreds of carriers, each with different restrictions. Our process manager could ask an agent to investigate alternatives and recommend a warehouse. Fulfillment would still check the shipping allowance, arrange the hold and remember when to release it.

## Where does the agent fit?

What if, halfway through the conversation, Emma tells Bob that a colleague can collect a desk on Friday? We might stop looking for a warehouse that can deliver it on Saturday. We still owe Emma an answer about the compensation. Where do we keep track of both?

In **case management** we start with the situation we're trying to resolve. Customer Support owns Emma's case. The goal is to agree on a desk she can get before Monday. We can record what she's willing to consider and when we owe her a call without prescribing the sequence of activities that will resolve her complaint.

<img id="fig14" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/spectrum.svg" alt="From looking up stock through fulfilling a replacement to resolving a complaint, discretion increases. The agent can call an operation, start or check a process and help a case worker compare options." />
<p class="text-center"><small>Figure 14: How can the agent help at different points on the spectrum?</small></p>

Where would we put the agent on this [spectrum of work](/2026/12/14/modeling-the-work-between-systems/#processes-cases-and-business-capabilities)? A single conversation might take us across the whole spectrum. Bob can ask for a stock level, explore alternatives with Emma and then request a replacement. That last step starts the same process as clicking *Request replacement* in the order management application.

Is `investigate-delivery` our case? We can use the same skill to investigate Emma's order today and somebody else's tomorrow. In [Case Management Model and Notation (CMMN)](https://www.omg.org/spec/CMMN/), we could model investigating alternatives as a *discretionary task*, one Bob can add to the plan as he learns more. The skill helps him carry it out.

We can reload a skill from a Markdown file. We can't recover a promise we made to Emma by reading it.

Does putting the conversation and the inbox on one screen give us another bounded context? So far we've just presented information from several systems. Once we start talking about assigning a case, handing it over to the next shift and closing it only when we've kept our promises, we have a model of Customer Support's own work. The workbench could serve that bounded context as well.

## What happens when we have fifty bounded contexts?

Suppose Fulfillment changes the allowance from €20 to €50. How many teams have to deploy something before Alice stops seeing requests for €45?

If we've kept the rule in Fulfillment, the workbench has very little to do with this change. It asks for outstanding offers. We haven't put `if (extraCost > 20)` in the browser, the tool selector or the instructions to the model.

But what happens to the €45 offer that's *already* in Alice's inbox? Should we honor the policy that applied when Amsterdam put the desk aside or reconsider every pending offer? That's a decision for the people responsible for the allowance. Fulfillment needs to implement it and test both new and outstanding offers. Customer Support needs to know what to tell Emma.

### Who gets to change what?

I'd start with a **federated operating model**. The teams that understand the work own the capabilities. The platform team gives them a common way to make those capabilities available. Here's how I'd divide the work in our example:

| Question | Who takes the lead? |
| --- | --- |
| What does `Accepted` mean? Can we change the result? | Orders owns the operation, MCP contract and compatibility with callers |
| Which shipping expenses need approval? | The business owner of the policy, with Fulfillment responsible for enforcement |
| How should Bob investigate a complaint? | Customer Support owns the playbook, workbench journey and outcome |
| How do we discover tools, resume sessions and trace calls? | The agent platform team provides the shared runtime and instrumentation |
| Which operations require stronger controls? | Security and data owners set common rules. Domain teams apply them to their operations |
| Who can stop the morning monitor? | Its named service owner can suspend it. Identity administrators can revoke its access |

### From publishing a tool to using it

Let's follow one change. Inventory publishes `ReserveStock`. Our registry receives `notifications/tools/list_changed`. Should the model be able to call it on Bob's next turn?

Remember how much trouble we went to so that Fulfillment could release a hold when the manager declined. What would release a hold Bob created directly?

In a larger installation I'd keep a catalog recording the publishing team, consumers, contract version, data accessed and consequences of each operation. A team could publish a new query under an agreed set of checks. An operation committing stock would need an explicit decision about which callers can use it, who can confirm it and who takes responsibility if the work is abandoned. For our workbench I'd leave `ReserveStock` out. Inventory should also deny the call under Bob's identity.

**Discovering a tool and admitting it to a particular application are separate steps.** We can automate the common checks without having a central committee review every change to a description.

Even a description change deserves a test. Try Bob's original question against the new catalog. Did we still compare collection with delivery? Did the agent reserve anything? Run the same examples when we change a skill or a model. For an incompatible change, publish the replacement alongside the old contract, identify the callers still using the old one and agree on a retirement date with them.

### Who gets the phone call?

Suppose Emma calls on Monday. Two replacement desks have arrived. Where do we start?

I'd like to follow an order from the original request to the tool calls, messages and decisions it caused. For each change we should be able to tell who initiated the work, which identity executed the operation, who or what made the decision and which team owns the implementation. A conversation transcript alone won't tell us which calls committed. Nor should everybody with access to a trace be able to read Emma's correspondence.

Customer Support owns getting back to Emma. Did Orders accept two replacement requests? Did Fulfillment issue two dispatch instructions for one replacement? Did the warehouse act on the same instruction twice? The platform team supplies the identifiers and traces that let the teams follow the order to the point where one desk became two.

I'd give the morning monitor a named business owner, a budget and a date to review its permissions. Track inference and tool costs against that job. When we retire it, disable the schedule and revoke the grants. In the meantime, how many of the cases it opens lead to a call that saves a delivery? How many would the representative have found anyway?

Remember Conway's law? Putting one screen in front of fifty applications hasn't made the relationships between their teams go away. We've had to agree on what a promise means, who can make one and who picks up the phone when we break it.

## Trying it out

I've put together a [sample application](https://github.com/deniskyashif/eshop-nexus) so you can take Bob's call yourself. Follow the [walkthrough](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/doc/walkthroughs/durable-fulfillment.md) to investigate `ORD-8472`, request a replacement and sign out. Sign in as Alice. What's in her inbox?

### Following the request through the code

The application uses Microsoft Agent Framework to run the loop with a model hosted locally through Ollama or deployed in Azure. Each of the four applications exposes its tools through the [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk). Here's where to look as you follow Emma's order:

| Question | Where to look |
| --- | --- |
| How does Bob resume a conversation? | [Chat endpoints](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/ChatEndpoints.cs) and [session store](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/SessionStore.cs) |
| How does the agent find the right tools? | [Tool registry](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/Tools/ToolRegistry.cs), [selector](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/Tools/ToolSelector.cs) and [skills](https://github.com/deniskyashif/eshop-nexus/tree/HEAD/src/EShop.Orchestrator/Skills) |
| What does the model see on each turn? | [Agent setup](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/NexusAgent.cs) and [context provider](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/Tools/ToolContextProvider.cs) |
| Which calls need Bob's confirmation? | [Tool policy](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/Tools/ToolPolicy.cs) |
| Who takes over when Bob signs out? | The [NServiceBus saga in Fulfillment](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Fulfillment/FulfillOrderSaga.cs) |
| How does Alice submit her decision? | The [Work API](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Orchestrator/WorkInbox.cs) and [Fulfillment's decision handler](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Fulfillment/FulfillmentApi.cs) |

### A few simplifications

Remember *before Monday* in Alice's suggested question? The [inbox component](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/chat-client/src/app/components/work-inbox.ts) supplies those words. There's no Customer Support case record yet. Try changing the deadline in Bob's conversation and you'll see why we need one.

Unlike Fig. 9, the demo hosts the [SignalR hub](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/EShop.Fulfillment/InboxHub.cs) in Fulfillment. It only pushes `changed` for new approval requests. The inbox also refreshes after a decision, on reconnect and every fifteen seconds.

The Customer subagent, the morning monitor and the workload permissions we discussed for the message broker are design proposals. The walkthrough covers Bob's and Alice's interactive work and the fulfillment process that connects them.

### Try switching the model off

Here's a useful exercise. Submit an order through the HTTP API and let it take the same route through Fulfillment. Can we still find the pending approval in Alice's inbox? What happens if she declines? Does the stock become available again when the offer expires?

The project includes a set of checks you can run without a language model. From the repository root, start a fresh demo with a short hold and local authentication disabled:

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
- [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) by Anthropic
