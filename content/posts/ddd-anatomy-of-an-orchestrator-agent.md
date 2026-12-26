---
title: "Anatomy of an Orchestrator Agent"
date: 2026-12-14T14:00:00+03:00
draft: false
summary: "How we build an agent that works across bounded contexts, give it access to business capabilities and decide when to hand the work over to a durable process."
tags: ["software-architecture", "domain-driven-design", "ai-agents", "enterprise-integration", "mcp", "distributed-systems"]
---

<style>
main table:has(th:first-child:empty) td:first-child {
    border-right: 1px solid #ccc;
}
</style>

Over the years I've worked on quite a few systems integration projects. Even after we'd connected the applications, I kept hearing the same complaint: doing complex work still meant jumping between several applications, checking dashboards and, of course, working with spreadsheets. For the cases we hadn't anticipated, people were the actual integration layer.

Every minute people spend moving information between applications is a minute they could have spent serving clients and running the business. Hence, **the less time people spend using software, the better.**

What if we could ask a question in our own words and let the software figure out which systems to consult?

## A unified workbench

Bob works in Customer Support. Emma's just called him about an oak desk that arrived damaged. She's opening her office on Monday. She'd prefer the same finish but would consider another one and can collect the desk herself if necessary.

Bob opens the order management application, copies the product number into the inventory application and opens the fulfillment application to compare delivery options.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/call.svg" alt="Emma calls from her empty office while Bob copies a product number between applications." />

Here's what Bob would like to ask instead:

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

We already have most of the information we need. In our example we have four *bounded contexts*, each implemented as a separate application.

| Bounded context | What it knows about |
| --- | --- |
| Orders | What Emma ordered and what happened to the order |
| Inventory | Which desks are in stock and where we can reserve one |
| Fulfillment | Delivery and collection options, and the progress of a shipment |
| Customer | Previous interactions with Emma and her loyalty points |

We could build a screen that retrieves the order, checks the stock and lists the delivery options. Then Emma mentions that someone promised her compensation the last time she called. There goes Bob, opening a fourth application. We know which operations our systems support. We don't necessarily know which ones Bob will need during the call or in what order.

In [Modeling the Work Between Systems](/2026/12/14/modeling-the-work-between-systems/) we explored how to discover the work people do across bounded contexts. Let's build a **workbench** that gives Bob a single place to do it.

<img id="fig1" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/bob-workbench.svg" alt="Bob's workbench compares Saturday delivery of an oak desk with Friday collection of a black one." />
<p class="text-center"><small>Figure 1: Bob can compare the options and ask a follow-up question.</small></p>

The workbench is our *interaction layer*. The browser talks to a single backend. We'll give it an agent to help Bob investigate Emma's options.

We don't have to replace the existing applications. The people counting desks in the warehouse may be perfectly happy with the Inventory screens. Bob just needs a way to check stock without switching applications.

## From a language model to an agent

Suppose we send Bob's question to a large language model. How would it know which desk Emma ordered, let alone how many we have in Amsterdam?

We could retrieve the order, stock and delivery options ourselves and ask the model to compare them. But how would Bob verify what Emma was promised? We haven't given the model any of her correspondence. Let's describe the available operations to the model instead and let it propose which ones to use.

We'll start with a single *tool*. Here's an abbreviated function definition:

```json
{
  "name": "GetOrderDetails",
  "description": "Retrieve an order by its order number.",
  "parameters": {
    "type": "object",
    "properties": { "orderId": { "type": "string" } },
    "required": ["orderId"]
  }
}
```

Given Bob's question and this definition, a model that supports *tool calling* might respond with:

```json
{ "name": "GetOrderDetails", "arguments": { "orderId": "ORD-8472" } }
```

Bob didn't fill in a form. The model inferred that looking up the order might help and that `ORD-8472` looked like the order number. So far nobody's looked up anything. **Our application executes the function** and sends the result back to the model.

<img id="fig2" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/tool-call.svg" alt="The model requests GetOrderDetails. The application calls Orders and returns the result to the model, which proposes FindAlternatives." />
<p class="text-center"><small>Figure 2: The product number returned by Orders supplies an argument for the next call.</small></p>

Let's repeat the exchange until we get an answer. Here's a simplified version of the **agent loop**:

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

Each result gives the model an opportunity to reconsider what to do next. If there are no desks available locally, there's little point looking up collection times. If Bob left out the order number, the next useful action might be to ask him for it.

We now have the beginnings of an **AI agent**. From our application's perspective, an agent is an abstraction that brings together four things:

- A **language model** that proposes what to do next.
- **Instructions** that describe the agent's purpose and how to approach the work.
- Access to **tools** that let the agent interact with other systems.
- An **execution loop** that passes tool results back to the model until it produces an answer or we reach an execution limit.

Here's what using our agent might look like:

```text
agent = createAgent(
    model = languageModel,
    instructions =
        "Help Customer Support representatives investigate orders.",
    tools = availableTools)

answer = agent.run(userQuestion)
```

Behind `run` is the loop we just wrote. A single call to `run` might involve several calls to the language model and a dozen tool invocations.

The software that runs the loop, manages the conversation and controls access to tools is often called an **agent harness**. We can build one ourselves or use a framework such as LangGraph, the OpenAI Agents SDK, Microsoft Agent Framework (MAF), or Google ADK. Either way, we'll have to fill in `availableTools` and `execute`.

There's a problem with our implementation, though. Suppose Bob follows up with:

> What about the black one?

If we start every call to `run` with `messages = [userQuestion]`, how will the model know we're talking about a desk?

Let's give each conversation its own **session** and pass it to `run` along with the question:

```text
on applicationStartup:
    agent = createAgent(model, instructions, tools)

on messageReceived(user, sessionId, message):
    session = sessions.getOrCreate(user, sessionId)
    answer = agent.run(session, message)
    sessions.save(session)
    return { sessionId: session.id, answer: answer }
```

The browser sends the session identifier back with Bob's next question. The orchestrator checks that the session belongs to Bob before loading it. This time `run` starts with the conversation history from the session and appends Bob's question. Now the model can tell that "the black one" is the black desk it suggested a moment ago.

<img id="fig3" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/agent-sessions.svg" alt="The orchestrator retrieves Bob's and Alice's separate sessions and passes each to the same agent." />
<p class="text-center"><small>Figure 3: Two conversations, one agent. A second conversation with Bob would get a third session.</small></p>

**In our design, the agent is stateless across invocations. The conversation isn't.** We can persist sessions in a database shared by all instances of the orchestrator. Bob's next question can reach a different instance and he'll still be talking about the black desk.

## Exposing business capabilities

So far we've supplied the tool definition ourselves. We could write a client for each application and maintain descriptions and parameter schemas for every operation we'd like the agent to use. Alternatively, we can let the applications describe their own capabilities.

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) gives applications a standard way to discover and invoke tools. Let's give each of our four applications an MCP server alongside its HTTP API.

Take Orders. We already have an operation for requesting a replacement. The order management application calls it through `POST /orders/{orderId}/replacement`. Our orchestrator can now reach it through an MCP tool called `RequestReplacement`.

<img id="fig4" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-interfaces.svg" alt="An HTTP endpoint and an MCP tool both delegate to RequestReplacement in Orders." />
<p class="text-center"><small>Figure 4: Two interfaces to the same application operation.</small></p>

This design pattern is an example of [Ports and Adapters](https://alistair.cockburn.us/hexagonal-architecture/), also known as *Hexagonal Architecture*. The HTTP endpoint and the MCP tool are both adapters and delegate to the same application operation. If the order isn't damaged, Orders rejects the request regardless of how it reached us.

In Domain-Driven Design we develop a *ubiquitous language* with the people who understand the business. That language finds its way into our domain model, our application operations and, eventually, our tool definitions.

**An application designed around business intent rather than data manipulation is a much better fit for a language model.**

Suppose Bob asks:

> Request a replacement for ORD-8472.

What if, instead of `RequestReplacement`, we'd exposed the following tools?

```text
ChangeOrderStatus(orderId, status)
CreateReplacementRecord(orderId, reason)
NotifyFulfillment(orderId)
```

Which status should the model supply? Should it create the replacement record before or after changing the status? What happens if it forgets to notify Fulfillment?

We could give the agent instructions explaining how to request a replacement. Where would we get those instructions from? We've already implemented the procedure in Orders.

Bob already has a name for what he wants to accomplish: *request a replacement*. With `RequestReplacement`, the model only has to recognize Bob's intent and supply the order number. Orders checks whether the order qualifies, records the request and arranges for Fulfillment to hear about it.

If Orders introduces an additional fraud check tomorrow, we may not have to change a single instruction in the agent.

### What's behind a tool?

Let's come back to Emma's claim about compensation. Suppose she's contacted Customer Support ten times in the past year. We could add all ten transcripts to Bob's conversation. We'd also have to explain what counts as a promise of compensation and decide which passages Bob is allowed to see.

The Customer team could offer `InvestigateCustomerHistory` instead. Suppose they implement it with a specialized agent that examines the correspondence in its own context and returns its findings with references to the original conversations.

<img id="fig5" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/business-capabilities.svg" alt="MCP tools reach an Inventory query, an Orders operation that starts fulfillment and a proposed Customer subagent." />
<p class="text-center"><small>Figure 5: A tool can run a query, start a business process or delegate work to another agent.</small></p>

By the time each tool returns, how much of the work is done?

| Tool | What happens behind the call | What the orchestrator gets back |
| --- | --- | --- |
| `GetStockLevel` | Inventory runs a synchronous query. | The current stock level. |
| `RequestReplacement` | Orders records the request and an outgoing event in one transaction. The event starts a saga in Fulfillment. | An acknowledgement that Orders accepted the request. |
| `InvestigateCustomerHistory` | Customer runs its own agent loop. | Findings with references to the original conversations. |

MCP gives us a common way to invoke all three operations. We still have to agree on what their results mean. For example, the description of `RequestReplacement` should tell us that `Accepted` means Orders has accepted the request. Nobody's reserved a desk yet.

### When one agent calls another

How does Bob's agent ask Customer's agent to investigate? It proposes a call to `InvestigateCustomerHistory` just as it did for `GetOrderDetails`. The difference is in the implementation of the tool on Customer's MCP server:

```text
function InvestigateCustomerHistory(customerId, question):
    session = createSession()
    result = customerAgent.run(session, customerId, question)
    return { findings: result.findings, references: result.references }
```

Suppose we pass it `CUST-901` and the question *What compensation was Emma promised for ORD-8472, if any?* Customer's agent has its own instructions, tools and conversation history. It might search for conversations mentioning the order number, read two transcripts and follow a reference in one of them to an earlier call.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/agent-as-tool.svg" alt="The orchestrator calls InvestigateCustomerHistory once. Customer's agent searches conversations and retrieves transcripts before returning findings and references through the MCP server." />

**One agent's entire investigation can be a single tool call from another agent's perspective.** The transcripts stay in Customer's session. Only the findings and references go back into Bob's conversation.

Shouldn't we use the [Agent2Agent (A2A) protocol](https://a2a-protocol.org/) when one agent calls another?

**The fact that a bounded context uses an agent internally doesn't mean it needs to expose an agent externally.**

Notice that `InvestigateCustomerHistory` creates a new session for every investigation. Customer returns its findings and we're done. The Customer team could replace the agent with a search engine tomorrow without changing the orchestrator.

Suppose Bob asks who promised Emma the goodwill points and then whether the same representative spoke to her about a refund. We'd like Customer's agent to pick up where it left off. A2A gives us a standard way to exchange messages, group related tasks into a conversation and refer to the results of earlier work. With MCP we'd have to agree on our own conventions for linking one investigation to the next.

In our design we've chosen to expose the investigation as a business capability and keep the agent behind it.

## Discovering and selecting tools

When the orchestrator connects to an MCP server, it asks for its tools using `tools/list`. We keep the definitions in a **tool registry** along with the clients we'll use to invoke them.

Suppose both Orders and Fulfillment advertise `GetStatus`. We use each server's configured name as a **namespace**, prefixing the tool names we show the model. That's our convention. When the model proposes `Fulfillment_GetStatus`, the registry tells us to send a `tools/call` request for `GetStatus` through the Fulfillment client.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/tool-discovery.svg" alt="The registry discovers GetStockLevel. The context provider selects Inventory_GetStockLevel for Bob. The runtime calls the original tool through the Inventory client." />

Imagine fifty applications exposing a hundred operations each. If Bob's looking for a desk, does the model need to know how to generate a payroll report? Tool definitions take up space in the model's **context** and similar names make it harder to choose the right operation.

Before each turn, a **context provider** checks which tools we've enabled for the agent and keeps only those the current user is authorized to invoke. A **tool selector** then ranks them by matching words in Bob's message against tool names and descriptions. We take the best match from each server in turn so a dozen similar operations from Orders don't crowd out Inventory.

## Teaching the agent how we work

Bob would tell a new colleague to suggest collection even when the customer hasn't asked about it. Some of this *tribal knowledge* makes it into a support playbook. Much of it lives in the heads of experienced representatives. It's useful advice even when we can't spell out exactly when to follow it in application logic.

We can capture that advice in a **skill**, a description of a particular kind of work together with instructions for carrying it out.

In the [Agent Skills](https://agentskills.io/specification) format, each skill has its own directory containing a file named `SKILL.md`. Here's `investigate-delivery/SKILL.md`:

```markdown
---
name: investigate-delivery
description: Investigate delayed deliveries, damaged orders, desk alternatives and collection.
---

Read Orders_GetOrderDetails and Fulfillment_GetStatus.
Compare Inventory_FindAlternatives against Fulfillment_GetDeliveryOptions.
Include collection options even if the customer hasn't asked about them.
Preserve the customer's finish preferences. Stock and estimates aren't promises.
Don't change anything during an investigation.
```

At startup we read each skill's name and description. When Bob mentions a damaged desk, the context provider adds the skill's instructions to the model's context and sets aside room for the four tools it references. We skip the skill if Bob lacks access to any of them.

Even if Bob had left out *Include collection*, the agent would still have had a reason to look into it.

Bob has another piece of advice for his colleague:

> I can spend up to an extra €20 on shipping. Anything above that needs a manager's approval.

Should we put that in the skill? It might help the agent explain why we're waiting for a decision. But the same allowance applies when someone requests a replacement through the website. Fulfillment has to enforce it as a business rule.

**A useful test for an instruction is to ask what happens if the agent ignores it.** Our skill asks the agent to refrain from making changes. If we need to guarantee a read-only investigation, the runtime should allow only read operations.

We ship `investigate-delivery` with the orchestrator. Who writes the instructions? The people who teach new representatives how to handle Emma's call: Customer Support.

Customer's agent can have its own skill for examining correspondence. The orchestrator sees only `InvestigateCustomerHistory`. **The orchestrator knows when to ask. Customer knows how to answer.**

## Anatomy of an orchestrator agent

Let's put the pieces together. Once at startup we connect to the MCP servers, populate the registry, load the skills and create the agent with its context provider.

<img id="fig6" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/orchestrator-anatomy.svg" alt="The browser calls the Chat API, which loads Bob's session and runs the agent. The context provider uses the registry to select tools. The runtime calls the model and uses the registry to invoke tools through MCP clients." />
<p class="text-center"><small>Figure 6: The orchestrator agent and its dependencies. Arrows point from the caller to the component it uses. Responses are omitted.</small></p>

When Bob sends a message from his browser, the Chat API checks that the session belongs to him, loads it and passes it to the agent runtime along with his question.

What should we send to the language model? We already have the agent's instructions and Bob's conversation history. We still have to decide which skills apply and which tools to offer. That's the job of the **context provider**.

Notice the two arrows pointing to the tool registry in Fig. 6. First, the context provider consults it to select the tools we'll describe to the model. Here's what the provider does each time Bob sends a message:

```text
function provideContext(user, session, message):
    allowed = registry.tools.filter(tool => availableToModel(tool, user))
    relevantSkills = skills.match(message, allowed)

    pinned = toolsReferencedBy(relevantSkills)
           ∪ recentlyUsedTools(session.history)
           ∪ toolsAwaitingConfirmation(session.pendingProposals)

    selected = pinned ∩ allowed
    ranked = rankByRelevance(message, allowed - selected)
    addRelevantTools(selected, roundRobinByServer(ranked))

    return { tools: selected, instructions: relevantSkills.instructions }
```

Why keep recently used tools? Suppose Bob asks *What about the black one?* There's little in that question to suggest we should be looking up delivery options. The previous turn gives us a better clue. We keep those tools available, along with the ones required by the matching skills and any whose calls are awaiting confirmation. We check them all against Bob's current permissions.

The second arrow comes into play when the model proposes a call. The agent runtime checks whether the invocation may proceed, looks up the tool in the registry and uses the corresponding MCP client to invoke it.

**The tool selector determines which operations the model sees. The model proposes which ones to call. The agent runtime enforces the rules for invoking them.**

Let's follow Bob's question through the loop:

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

```text
Orders_GetOrderDetails("ORD-8472")
    → Customer: CUST-901, product: DESK-OAK-140, status: Damaged

Fulfillment_GetStatus("ORD-8472")
    → No fulfillment record yet

Inventory_FindAlternatives("DESK-OAK-140")
    → Amsterdam: 5 oak desks
      Utrecht: 3 black desks

Fulfillment_GetDeliveryOptions()
    → Amsterdam: Saturday delivery, €45 extra
      Utrecht: Friday collection, 14:00–18:00, free
```

All four calls happen in one turn. Bob supplied the order number up front. Had he left it out, the agent could have asked him for it before making the first call.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/investigation.svg" alt="Bob can offer Saturday delivery of an oak desk or free Friday collection of a black one. Neither has been reserved." />

Where did *before Monday* come from? Neither Orders nor Fulfillment knew about Emma's office opening. Bob supplied that information in the conversation. It changes how we interpret the results without changing the order.

## Acting on behalf of the user

Emma would like to keep the oak finish. Bob asks:

> Request a replacement for ORD-8472 and award Emma 100 goodwill points for the inconvenience.

We're about to change the state of two systems. Who should appear in the records as having awarded the points?

If we gave the orchestrator a service account with access to every operation, Customer would see the same caller whether the person at the keyboard worked in Customer Support or in the warehouse. Let's have the orchestrator act **on behalf of the authenticated user** so Customer can check Bob's permissions.

Bob's browser sends an access token intended for the orchestrator. Orders and Customer are different resources. We need a token for each of them. Microsoft Entra ID supports the [OAuth 2.0 On-Behalf-Of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow). Keycloak, Okta and [Auth0](https://auth0.com/docs/secure/call-apis-on-users-behalf/on-behalf-of-token-exchange) support a different grant for the same purpose, [OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693).

<img id="fig7" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/on-behalf-of.svg" alt="The orchestrator obtains separate access tokens for Orders and Customer on Bob's behalf." />
<p class="text-center"><small>Figure 7: Calling two systems on behalf of the same user.</small></p>

The application attaches the appropriate token to each outgoing MCP request. The model never sees it. Each receiving system authenticates the caller and applies its own authorization rules.

For instance, Alice, the store manager, can review pending shipping expenses. Bob can't. Here's part of the tool definition Fulfillment publishes:

```json
{
  "name": "ListPendingApprovals",
  "_meta": { "eshop.nexus/requiredRole": "Fulfillment.Approve" }
}
```

The key inside `_meta` is our convention. It helps the context provider leave this tool out of Bob's conversation. Fulfillment still checks the role in the delegated token on every call.

### Before we make a change

Bob has permission to award points. How do we know the model picked the right customer?

Remember `execute(call)` in the agent loop? This is where we can intercept a proposed invocation and show Bob the arguments before we send anything to Customer.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/confirmation.svg" alt="Bob can check the customer, number of points and award identifier before confirming the goodwill award." />

We ask Bob to confirm each operation separately. Which calls require confirmation? The orchestrator can use MCP's `readOnlyHint` and `destructiveHint` annotations as a starting point. Awarding points changes Emma's balance even though it isn't destructive. In the sample we explicitly set `Tools:Policies:Customer_AwardGoodwillPoints:RequiresApproval` to `true` in the orchestrator's configuration.

Here's how we'd expand `execute` in the loop:

```text
function execute(call):
    checkAllowed(user, call)
    if requiresConfirmation(call):
        requestId = session.saveProposal(call)
        decision = suspendForConfirmation(requestId, call)
        call = session.takeProposal(requestId)
        if decision != "Confirm":
            return cancelled()
        checkAllowed(user, call)
    return invoke(call, user)
```

`checkAllowed` checks the orchestrator's policy and Bob's current permissions. Bob's confirmation tells us he wants to award the points. Customer has the final say on whether he's allowed to.

`suspendForConfirmation` spans two HTTP requests. The runtime saves the loop's progress and returns the proposal to the workbench. No thread waits for Bob. When he responds, the browser sends back just the request identifier and his decision.

The runtime resumes in Bob's session, retrieves and removes the saved proposal in one operation and rechecks his permissions before invoking it with the arguments he reviewed. Either way, the loop adds a `toolResult` for the original call, so the model learns whether the operation ran or Bob cancelled it.

If the replacement succeeds but the award fails, we tell Bob exactly that. The two operations are independent. Customer uses the award ID as an *idempotency key*. We allow one goodwill award per order, so the order number doubles as the award ID. Retrying the same award after a lost response won't credit Emma twice.

## When the work outlasts the conversation

How long should Bob wait for a reply? Orders can accept his request in a fraction of a second. Getting a replacement to Emma could take days or even weeks. We need a way to carry on after the conversation ends.

Orders accepts the request. Bob signs out.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/after-hours.svg" alt="Bob heads home while a warehouse employee sets aside a desk for ORD-8472." />

We still need to find Emma a desk.

Suppose we'd told the agent to reserve a desk, arrange shipment if the manager approves the extra cost and release the desk if she declines. Who's going to act on her decision now that Bob's gone home? What if she never replies?

When Orders accepts the replacement, it records the change to the order and an `OrderReadyForFulfillment` event in the same local transaction. That's the [transactional outbox pattern](/2026/08/29/crossing-boundaries-with-integration-events/). Once the transaction commits, we can publish the event even if Bob never receives the response.

<img id="fig8" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/handover.svg" alt="Orders commits the replacement and the outgoing event together. Fulfillment arranges a stock hold in Amsterdam and waits for approval of the €45 expense." />
<p class="text-center"><small>Figure 8: The business process continues independently of the conversation.</small></p>

The event starts a *saga* in Fulfillment. A **process manager** keeps track of the work for each order and decides what to do next as messages arrive. Here's how it handles a reply from Inventory saying it has set aside a desk:

```text
on StockHeld(offer):
    if offer.extraCost <= shippingAllowance:
        confirmHold(offer)
        return

    process.stage = "AwaitingApproval"
    process.currentOffer = offer
    publish WarehouseApprovalRequested(orderId, offer)
    schedule OfferTimeout(offer.id) at offer.expiresAt
```

Amsterdam can supply an oak desk, but shipping it costs an extra €45. That's above Bob's €20 allowance. Fulfillment persists the pending offer, publishes the request for approval and schedules a timeout. The handler can now return.

There's no thread waiting for Alice, no open HTTP request and no language model periodically checking for a decision. The next message might arrive twenty minutes later, after Fulfillment has restarted. The order number tells us which process to resume and the offer identifier tells us which hold the decision concerns.

If Alice approves, Fulfillment asks Inventory to confirm the hold. Once Inventory confirms, Fulfillment marks the order ready for dispatch. If Alice declines or the offer expires, Fulfillment asks Inventory to release the desk. Bob needed permission to request a replacement. He didn't need permission to reserve stock. Fulfillment takes responsibility for that part of the work under its own identity.

## Bringing the work to the user

Alice opens the workbench. There's a €45 shipping expense waiting for her. She's never participated in Bob's conversation and she might not even have been signed in when Fulfillment requested the approval.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/offer.svg" alt="Alice can investigate, approve or decline the €45 shipping expense for ORD-8472 before the offer expires." />

### A work inbox

Fulfillment already knows which offers are awaiting approval and when they expire. A query for those still pending gives us Alice's **work inbox**. We don't have to keep a second list of tasks in sync with the saga.

Let's add a **Work API** to the orchestrator alongside the Chat API. When the browser calls `GET /api/work`, the Work API uses the registry and MCP client to invoke `ListPendingApprovals` on Alice's behalf. We know exactly which operation to call. There's no reason to involve the language model.

<img id="fig9" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/work-inbox.svg" alt="The orchestrator receives an event and notifies the workbench. The inbox queries the Work API, which calls Fulfillment on Alice's behalf." />
<p class="text-center"><small>Figure 9: The notification tells the client when to look. Fulfillment tells it what needs attention.</small></p>

The orchestrator subscribes to integration events announcing changes to outstanding work. Its notification hub sends a short message to the workbench: `changed`. That's enough to tell the workbench to call `GET /api/work` again and replace the contents of the inbox. We could deliver the notification over WebSockets, Server-Sent Events or HTTP long polling.

If Alice's laptop was asleep when an offer arrived and expired, she doesn't need to replay both notifications. A fresh query on reconnect gives her everything she needs. When another bounded context contributes work, we can add a subscription and a query in the orchestrator. The browser still talks to one backend.

### Two kinds of approval

Before authorizing the expense Alice clicks *Investigate*. She can ask the agent to look for a cheaper alternative while keeping the original offer in view.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/workbench.svg" alt="Alice's investigation appears alongside the pending offer and its decision buttons." />

We've already built a mechanism for asking Bob to confirm a tool invocation. Why don't we use it for Alice's approval as well?

| | Tool confirmation | Business approval |
| --- | --- | --- |
| **Question** | May I execute this proposed call? | May we spend the extra €45? |
| **Requested by** | Agent runtime | Fulfillment context |
| **Answered by** | Current user | Authorized manager |
| **Pending state** | Agent session | Fulfillment database |
| **On acceptance** | Invoke the tool | Resume the process |

Alice can approve the offer without ever starting a conversation. When she clicks *Approve €45*, the Work API invokes `DecideWarehouseChange` directly, reusing the MCP client and delegated authentication we set up for the agent.

<img id="fig10" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-paths.svg" alt="Investigate goes through the agent runtime. Approve and Decline go through the Work API. Both paths reach Fulfillment." />
<p class="text-center"><small>Figure 10: Two ways to use the same MCP infrastructure. Only one involves a language model.</small></p>

Alice has permission to approve the expense. Should that give the agent investigating cheaper alternatives permission to approve it on her behalf?

We want Alice to submit the decision herself. Fulfillment marks `DecideWarehouseChange` with `"eshop.nexus/userOnly": true` in `_meta`. That's our convention. The registry reads the flag and the context provider uses it in the filter we saw earlier:

```text
availableToModel(tool, user) = not tool.userOnly and allowed(user, tool)
```

The runtime rejects calls to tools it didn't offer the model. The Work API can still invoke the tool when Alice clicks a button. Fulfillment verifies her permission and accepts a decision only if the offer is pending and hasn't expired.

## State and authority

Take another look at Alice's investigation. Where did *before Monday* come from this time? The expiry on the offer tells us when the warehouse will release the desk. It tells us nothing about Emma's office opening. Alice hasn't inherited Bob's conversation.

Suppose we restart the orchestrator between shifts. Here's what we need to recover:

| What do we need? | Where do we find it? |
| --- | --- |
| What Bob meant by *the black one* | Bob's persisted session in the orchestrator |
| A proposed award awaiting confirmation | The same session |
| The accepted replacement request | Orders |
| The desk set aside in Amsterdam | Inventory |
| The offer awaiting a decision | Fulfillment's process state |
| Alice's inbox | Rebuilt by querying the sources of work |
| Emma's deadline and a promise to call her back | A Customer Support case, if we recorded them |

We haven't given Customer Support a case record yet. Keeping every message in Bob's conversation won't put the deadline in Alice's inbox any more than it will release a desk when the hold expires.

Now consider who acted. Bob requested the replacement. Alice approved the expense. Neither sent Inventory the command to confirm the hold. Fulfillment did, using a **workload identity** with permission to issue reservation commands. We can record who initiated and approved the work without storing either person's access token in the saga.

### When does the agent need an identity of its own?

Suppose Customer Support sets up a delivery monitor. Fulfillment supplies the delivery estimates. Customer Support's agent investigates deliveries likely to be late and opens a case for each customer we ought to call. Whose authority would it use at eight on Sunday morning?

<img id="fig11" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/identity-and-authority.svg" alt="Bob delegates access to the orchestrator. Fulfillment uses a workload identity. Customer Support's delivery monitor has its own limited permissions." />
<p class="text-center"><small>Figure 11: Three ways to start work and three sources of authority.</small></p>

| | Interactive agent | Process manager | Delivery monitor |
| --- | --- | --- | --- |
| **Trigger** | Bob's question | An accepted replacement | A schedule |
| **Authority** | Delegated access (OAuth OBO) | Fulfillment's workload identity | The monitor's agent identity |
| **Next step** | Bob and the model | Business rules and messages | The assigned goal and observations |

We'd give the monitor its own **agent identity** so we can grant, audit and revoke its access independently of the application hosting it. A dedicated workload identity can serve that purpose. [Microsoft Entra](https://learn.microsoft.com/en-us/entra/agent-id/agent-identities) represents an agent identity as a specialized service principal that can act on its own or on behalf of a user. [Auth0](https://auth0.com/docs/ai-agents-mcp/agent-as-principal/agent-identity-in-tokens), Okta and Amazon Bedrock AgentCore also support agent identities.

We'd let the monitor read delivery estimates and open cases, leaving reservations and refunds to others. The runtime supplies the credentials for the job. The model doesn't choose an identity.

The same question arises when one agent calls another. The orchestrator calls `InvestigateCustomerHistory` on Bob's behalf. Customer could limit the search to correspondence Bob may read. Alternatively, it could let Bob ask what compensation Emma was promised and use its own workload identity to examine internal records. In that case Customer must check what Bob may see in both the answer and the supporting passages.

Asking Customer's agent to investigate a promise of compensation doesn't give it permission to award the points. **Delegating work and delegating authority are two different decisions.**

## Who's orchestrating whom?

We've used the word *orchestration* to describe two different parts of our application. Let's put them in the same picture.

<img id="fig12" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-orchestrations.svg" alt="The Chat and Work APIs share MCP clients. Orders, Inventory and Fulfillment exchange messages. The orchestrator subscribes to events to refresh the workbench." />
<p class="text-center"><small>Figure 12: Conversational orchestration and durable business process orchestration.</small></p>

Start at the top. The workbench gives us a conversation, structured results and an inbox. The Chat API and the Work API share access to the same business capabilities. Only the conversation needs the agent to figure out which ones to combine.

Now follow `RequestReplacement` into Orders. The handover happens when Orders commits the replacement together with the outgoing `OrderReadyForFulfillment` message. The `Accepted` response tells the agent that this happened. Losing the response wouldn't undo the handover.

| | Orchestrator agent | Process manager |
| --- | --- | --- |
| **What do we remember?** | Conversation and tool results | Process state and outstanding work |
| **How do we decide what comes next?** | Language model, instructions and observations | Explicit business rules |
| **What identifies the work?** | A conversation and its tool calls | An order and its current offer |
| **What happens when Bob leaves?** | The interaction can end | The process continues |

There's a difference between *not knowing what will happen next* and *not knowing what to do about it*. We don't know whether Alice will approve the expense. We know exactly what to do in either case.

**Consider an agent when it's easier to describe the goal than to prescribe how to reach it. Model a process manager when the business cares how we coordinate the steps and what happens if one of them never completes.**

We can use both. Fulfillment could ask an agent to compare offers from hundreds of carriers and recommend one. The process manager would still check the allowance, arrange the hold and remember when to release it.

<img id="fig13" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/spectrum.svg" alt="An agent can invoke a stock query, start a fulfillment process or help a case worker explore alternatives." />
<p class="text-center"><small>Figure 13: A single conversation can take us across the <a href="/2026/12/14/modeling-the-work-between-systems/#processes-cases-and-business-capabilities">spectrum of work</a>.</small></p>

Does the orchestrator introduce a fifth bounded context? A bounded context defines where a particular domain model applies. So far our orchestrator has combined capabilities from four bounded contexts without introducing a domain model of its own.

Now suppose Customer Support starts assigning *cases*, handing them over between shifts and closing them only when we've kept our promises. There's a domain model of Customer Support's own work emerging here. The workbench could serve that bounded context too. The skill helps Bob investigate. The case tells the next representative what we still owe Emma.

Here's one way to test our boundaries. Suppose the shipping allowance changes from €20 to €50. How many teams have to deploy something before Alice stops seeing new requests for €45? Just one. Fulfillment decides whether to ask for approval. The workbench displays whatever's pending. Neither the browser nor the agent needs to know the allowance.

## Trying it out

I've put together a [sample application](https://github.com/deniskyashif/eshop-nexus) so you can take Bob's call yourself. Follow the [walkthrough](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/doc/walkthroughs/durable-fulfillment.md) to investigate `ORD-8472`, request a replacement and sign out. Sign in as Alice. What's in her inbox?

The sample uses Microsoft Agent Framework, the MCP C# SDK and an [NServiceBus saga](https://docs.particular.net/nservicebus/sagas/). By default the orchestrator offers the language model all the tools it's allowed to use. To try the ranking algorithm from Fig. 6, change `Tools:Selection:Mode` from `All` to `Search` in `src/EShop.Orchestrator/appsettings.json`.

Unlike Fig. 9, the demo hosts its **SignalR** notification hub in Fulfillment. SignalR negotiates the transport. Independently, the [inbox](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/src/chat-client/src/app/components/work-inbox.ts) refreshes on reconnect and every 15 seconds to catch missed updates.

The UI supplies *before Monday* in Alice's suggested question. Try changing the deadline in Bob's conversation and you'll see why we need a case record. The Customer subagent and scheduled monitor are proposed extensions.

Here's a useful exercise. **Switch the language model off.** Submit an order through the HTTP API. Can Alice still find the approval in her inbox? Does the stock become available again if she declines?

We can evaluate the agent separately. Did it consider collection? Did it change anything during the investigation? Did it tell Bob the replacement had been *requested* or did it tell him the desk was *on its way*?

## Back to the business

Over time, applications like Inventory may serve more of their users through APIs than through their own screens. That gives us room to build the interaction layer around the job at hand. With a language model helping us assemble a view, Bob could get a side-by-side comparison of desks and Alice a list of expiring offers, both drawing on the same capabilities.

How much of this work should we keep doing in a conversation? If representatives keep asking the agent to compare collection with expedited delivery, I'd take those examples back to the people who own Fulfillment. Perhaps we could offer the customer that choice before they have to call us at all.

That's a good outcome for an orchestrator agent: one less routine task for anyone, including the agent, to perform.

Bob and Alice can both close their browsers. Who should remember that we owe Emma a call on Friday? Customer Support. That's what we'd add a case record for.

### What we left out

We've barely touched on how to trace and evaluate an investigation, protect the agent from instructions embedded in customer correspondence or decide what it should remember across conversations. We've also assumed someone designed the workbench ahead of time. How much of it could we generate as the work unfolds and dynamically give each user a personalized view?

We started with Bob copying a product number from one application into another. Have we just given Bob's old job to a language model?

Partly. We've relied on Orders and Inventory using `DESK-OAK-140` to identify the same desk. What if Orders sells a desk as a single item while Inventory stocks the top and the legs separately? Where did Bob learn which parts to look for? How would the agent know?

Now suppose Alice asks:

> Which customers have experienced more than two delayed deliveries in the last three months and haven't received any compensation?

In the next article we'll explore what Domain-Driven Design can teach us about building a **context layer** for AI agents.

## Further reading

- [Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) by Gregor Hohpe and Bobby Woolf
- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) by Anthropic
