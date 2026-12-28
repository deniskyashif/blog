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

What if the Inventory team adds a tool while the orchestrator is running? An MCP server can [notify its clients when its list of tools changes](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#list-changed-notification). When we receive `notifications/tools/list_changed`, we ask that server for its tools again and update its entries in the registry. The new tool could be available on Bob's next turn.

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

Let's put the pieces together.

<img id="fig6" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/orchestrator-anatomy.svg" alt="The browser calls the Chat API, which loads Bob's session and runs the agent. The context provider uses the registry to select tools. The runtime calls the model and uses the registry to invoke tools through MCP clients." />
<p class="text-center"><small>Figure 6: The orchestrator agent and its dependencies. Arrows point from the caller to the component it uses. Responses are omitted.</small></p>

Remember `createAgent`? Here's how we assemble the agent at startup:

```text
on applicationStartup:
    registry = discoverTools(mcpClients)
    skills = loadSkills("skills/")
    contextProvider = createContextProvider(registry, skills)

    agent = createAgent(
        model = languageModel,
        instructions =
            "Help Customer Support representatives investigate orders.",
        contextProvider = contextProvider,
        execute = call => execute(call, registry, toolPolicy))
```

Notice that we're no longer giving the agent a fixed set of tools.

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

With **delegated permissions**, the orchestrator acts on Bob's behalf. Customer can let him award points while Fulfillment still requires a manager to approve the extra €45 for Saturday delivery.

Bob's browser sends an access token intended for the orchestrator. When we invoke a tool, we exchange it for a token intended for the application we're calling. Microsoft Entra ID supports the [OAuth 2.0 On-Behalf-Of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow), while providers such as [Auth0](https://auth0.com/docs/secure/call-apis-on-users-behalf/on-behalf-of-token-exchange) support [OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693).

<img id="fig7" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/on-behalf-of.svg" alt="The orchestrator obtains separate access tokens for Orders and Customer on Bob's behalf." />
<p class="text-center"><small>Figure 7: Calling two systems on behalf of the same user.</small></p>

**The language model never sees the tokens.** The runtime attaches them to outgoing MCP requests.

Alice, the store manager, can review pending shipping expenses. Bob can't. How does the context provider know when to include `ListPendingApprovals`?

MCP lets us attach application-specific metadata to a tool definition using `_meta`. Fulfillment uses it to advertise the role required to list pending approvals:

```json
{
  "name": "ListPendingApprovals",
  "_meta": { "eshop.nexus/requiredRole": "Fulfillment.Approve" }
}
```

The key inside `_meta` is our convention. Our identity provider includes the user's workbench roles in the access token issued to the orchestrator. The context provider can therefore filter tools without obtaining a token for Fulfillment. Alice has `Fulfillment.Approve`. Bob doesn't.

What if a bug lets Bob invoke the tool anyway? **Fulfillment validates the access token and checks the required role on every call.**

## Confirming the user's intent

Bob asked for 100 goodwill points. Suppose the model proposes awarding 1,000. Customer might accept either amount.

**Authorization tells us whether Bob may award points. It doesn't tell us how many he meant to award.**

Remember `execute(call)` in the agent loop? This is where we can intercept a proposed invocation and show Bob the arguments before we send anything to Customer.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/confirmation.svg" alt="Bob can check the customer, number of points and award identifier before confirming the goodwill award." />

Which calls should Bob have to confirm? MCP defines a set of [tool annotations](https://modelcontextprotocol.io/specification/2025-11-25/schema#toolannotations) that describe the effects of an operation. Here's part of the definition Customer publishes:

```json
{
  "name": "AwardGoodwillPoints",
  "annotations": {
    "readOnlyHint": false,
    "destructiveHint": false,
    "idempotentHint": true
  }
}
```

Awarding points isn't destructive, but it changes Emma's balance. Let's require confirmation unless a trusted server explicitly marks a tool as read-only. That way, if Customer introduces `IssueRefund` tomorrow, Bob will have to confirm it too.

**The server describes what the tool does. The orchestrator decides when to ask for confirmation.**

We ask Bob to confirm the replacement and the award separately. Here's the exchange for the award:

```text
Workbench → Chat API    Award Emma 100 goodwill points for ORD-8472.
Chat API → Workbench    Confirm AwardGoodwillPoints("CUST-901", 100, "ORD-8472")?
                        Request ID: R-42

Workbench → Chat API    Confirm R-42
Chat API → Customer     AwardGoodwillPoints("CUST-901", 100, "ORD-8472")
Customer → Chat API     Awarded
Chat API → Workbench    Emma has received 100 goodwill points.
```

The first HTTP request ends when the Chat API saves the proposal in Bob's session and returns it to the workbench. No thread waits for Bob. When he clicks *Confirm*, the browser sends back the request identifier and his decision. The runtime retrieves and removes the saved proposal in one operation. That way we invoke the tool with the arguments Bob reviewed.

We check the orchestrator's policy and Bob's permissions before showing him the proposal and again when he confirms it. If either check fails, the call never leaves the orchestrator. Customer still has the final say on whether Bob may award the points.

The agent loop resumes in the same session. The model learns the result of the call or that Bob cancelled it.

The two operations are independent. If the replacement succeeds but the award fails, we tell Bob exactly that. Customer allows one goodwill award per order and uses the order number as an *idempotency key*. Retrying the call won't give Emma points twice.

Bob can confirm that he wants to request a replacement. He still can't authorize the extra €45 it might cost to deliver it.

## When the work outlasts the conversation

Bob confirms the replacement request and the agent invokes `RequestReplacement` on his behalf. Remember what happens behind this tool? Orders accepts the request and publishes an event that starts a *saga* in Fulfillment.

How much of this work should Bob have to wait for?

Orders can accept the request in a fraction of a second. Getting a replacement to Emma could take days or even weeks. We need a way to carry on after the conversation ends.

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

Shipping the desk from Amsterdam costs an extra €45. That's above Bob's €20 allowance. Fulfillment saves the offer, requests approval and schedules a timeout.

There's no thread waiting for Alice, no open HTTP request and no language model periodically checking for a decision. We could restart Fulfillment while Alice is having lunch and pick up where we left off.

If Alice approves, Fulfillment asks Inventory to confirm the hold. If she declines or the offer expires, it asks Inventory to release the desk.

**Bob's conversation has ended. The business process hasn't.**

## Bringing the work to the user

Alice opens the workbench. There's a €45 shipping expense waiting for her. She's never participated in Bob's conversation and she might not even have been signed in when Fulfillment requested the approval.

<img src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/offer.svg" alt="Alice can investigate, approve or decline the €45 shipping expense for ORD-8472 before the offer expires." />

### A work inbox

Fulfillment already knows which offers are awaiting approval and when they expire. A query for those still pending gives us Alice's **work inbox**. We don't have to keep a second list of tasks in sync with the saga.

Let's add a **Work API** to the orchestrator alongside the Chat API. When the browser calls `GET /api/work`, the Work API calls `GET /pending-approvals` in Fulfillment on Alice's behalf.

<img id="fig9" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/work-inbox.svg" alt="The orchestrator receives an event and notifies the workbench. The inbox queries the Work API, which calls Fulfillment on Alice's behalf." />
<p class="text-center"><small>Figure 9: The notification tells the workbench when to refresh the inbox. Fulfillment tells it what needs attention.</small></p>

The orchestrator subscribes to integration events announcing changes to outstanding work. Its notification hub sends a short message to the workbench: `WorkChanged`. That's enough to tell the workbench to call `GET /api/work` again and replace the contents of the inbox. We could deliver the notification over WebSockets, Server-Sent Events or HTTP long polling.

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

Alice can approve the expense without ever starting a conversation. Here's the part of Fulfillment's HTTP API the Work API uses on her behalf:

```text
GET  /pending-approvals
POST /shipping-offers/{offerId}/approve
POST /shipping-offers/{offerId}/decline
```

Notice how we express business intent here too. Alice approves or declines a shipping expense. She doesn't set the status of a fulfillment record.

Why aren't we using MCP here? We could. An MCP client doesn't need a language model. But when Alice clicks *Approve €45*, we already know which operation to invoke, what arguments to supply and how to interpret the response. An HTTP client will do.

<img id="fig10" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-paths.svg" alt="The agent investigates delivery options through MCP. The Work API submits Alice's decision through Fulfillment's HTTP API." />
<p class="text-center"><small>Figure 10: Both paths use Alice's delegated permissions. Only the investigation involves a language model.</small></p>

Alice has permission to approve the expense. Should that give the agent investigating cheaper alternatives permission to approve it on her behalf?

Remember the two adapters in Fig. 4? We don't have to expose every operation through both. Alice can ask the agent to list pending expenses through `ListPendingApprovals`. Fulfillment exposes the two commands only through its HTTP API, which we haven't given the agent access to. When Alice submits her decision, Fulfillment checks her permission and verifies that the offer is still pending and hasn't expired.

**We can give Alice access to a business capability without giving her agent access to it.**

### What if Alice finds a better option?

Emma could collect a black desk in Utrecht on Friday at no extra cost. Can Alice choose that instead?

Not with the operations we've exposed so far. Declining the €45 expense releases the oak desk in Amsterdam. It doesn't reserve the black one in Utrecht. And before we switch desks, someone ought to call Emma. Is she happy with a different finish if she has to collect the desk herself?

Suppose Emma agrees while the original offer is still pending. We could give Customer Support a `RequestCollection` operation. Fulfillment could then secure the desk in Utrecht before releasing the one in Amsterdam.

## State and authority

Take another look at Alice's investigation. Where did *before Monday* come from this time? The expiry on the offer tells us when the warehouse will release the desk. It tells us nothing about Emma's office opening. Alice hasn't inherited Bob's conversation.

Let's take stock of everything we need to remember about Emma's replacement. **Which application is responsible for remembering what?**

| What do we need to remember? | Where does it live? |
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

<img id="fig12" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/two-orchestrations.svg" alt="The agent uses MCP clients. The Work API calls Fulfillment's HTTP API. Orders, Inventory and Fulfillment exchange messages. The orchestrator subscribes to events to refresh the workbench." />
<p class="text-center"><small>Figure 12: Conversational orchestration and durable business process orchestration.</small></p>

Start at the top. The workbench gives us a conversation, structured results and an inbox. Behind the Chat API, the agent figures out which tools to combine. The Work API already knows which HTTP endpoints to call to fill the inbox and submit Alice's decision.

Now follow `RequestReplacement` into Orders. The handover happens when Orders commits the replacement together with the outgoing `OrderReadyForFulfillment` message. The `Accepted` response tells the agent that this happened. Losing the response wouldn't undo the handover.

| | Orchestrator agent | Process manager |
| --- | --- | --- |
| **What do we remember?** | Conversation and tool results | Process state and outstanding work |
| **How do we decide what comes next?** | Language model, instructions and observations | Explicit business rules |
| **What identifies the work?** | A conversation and its tool calls | An order and its current offer |
| **What happens when Bob leaves?** | The interaction can end | The process continues |

There's a difference between *not knowing what will happen next* and *not knowing what to do about it*. We don't know whether Alice will approve the expense. We know exactly what to do in either case.

**Consider an agent when it's easier to describe the goal than to prescribe how to reach it. Model a process manager when the business cares how we coordinate the steps and what happens if one of them never completes.**

**An agent can start a business process, and a process manager can invoke an agent as one of its steps.** We've seen the former when Bob requested a replacement. For the latter, Fulfillment could ask an agent to compare offers from hundreds of carriers and recommend one. The process manager would still check the allowance, arrange the hold and remember when to release it.

<img id="fig13" src="/images/posts/2026-12-14-ddd-anatomy-of-an-orchestrator-agent/spectrum.svg" alt="An agent can invoke a stock query, start a fulfillment process or help a case worker explore alternatives." />
<p class="text-center"><small>Figure 13: A single conversation can take us across the <a href="/2026/12/14/modeling-the-work-between-systems/#processes-cases-and-business-capabilities">spectrum of work</a>.</small></p>

**Does the orchestrator introduce a fifth bounded context?** So far, no. It combines capabilities from four bounded contexts without introducing a domain model of its own.

Suppose Customer Support starts assigning *cases*, handing them over between shifts and closing them only when we've kept our promises. Now we have a domain model of Customer Support's own work. The workbench could serve that bounded context too. The skill helps Bob investigate. The case tells the next representative what we still owe Emma.

Here's one way to test our boundaries. If the shipping allowance changes from €20 to €50, how many teams have to deploy something before Alice stops seeing new requests for €45? Just one. Fulfillment owns that decision. Neither the agent nor the workbench needs to know the allowance.

**Introducing an agent changes how Bob gets the work done, not who owns the business rules.**

## Trying it out

I've put together a [sample application](https://github.com/deniskyashif/eshop-nexus) so you can take Bob's call yourself. Follow the [walkthrough](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/doc/walkthroughs/durable-fulfillment.md) to investigate `ORD-8472`, request a replacement and sign out. Sign in as Alice. What's in her inbox?

You'll notice two differences from Figure 12. In the sample, the Work API calls Fulfillment through MCP and Fulfillment hosts the SignalR notification hub.

Here's another exercise. **Take the language model out of the loop.** Run the [tests without a model](https://github.com/deniskyashif/eshop-nexus/blob/HEAD/doc/walkthroughs/durable-fulfillment.md#test-without-a-model). Can we still retrieve pending approvals through the Work API? Does the stock become available again if we decline an offer or let it expire?

We can evaluate the agent separately. Did it consider collection? Did it change anything during the investigation? Did it tell Bob the replacement had been *requested* or did it tell him the desk was *on its way*?

## Back to the business

We started with Bob copying a product number from one application into another. We've built an agent that can do that for him.

But why did Bob have to do it in the first place?

Suppose Alice checks three dashboards every morning to find out which orders need her attention. We could give her an agent that checks them on her behalf. Or we could ask the people in Fulfillment how they know when an order needs attention. That's how we ended up with a work inbox. We didn't need a language model to build it.

What if Bob and his colleagues keep asking the agent to compare collection with expedited delivery? Perhaps we've discovered a missing business capability. Could we offer customers that choice before they have to call us at all?

**An agent can help us discover work we shouldn't have to do.**

I'd also question how much of the user interface we need to agree on upfront. With the help of a coding agent, Alice could build herself a screen that groups pending approvals by warehouse and highlights the offers about to expire. She could use the same Work API as our workbench and throw the screen away when she no longer needs it.

The easier it becomes to build and replace applications, the more important it becomes to understand the business, model its rules and expose its capabilities independently of any particular user interface.

There's one assumption we've made throughout this article. Orders and Inventory both use `DESK-OAK-140` to identify the same desk. What if Orders sells the desk as a single item while Inventory stocks the top and the legs separately? Where did Bob learn which parts to look for? How would the agent know?

**We've given the agent access to our applications. How do we help it make sense of what it finds there?**

## Further reading

- [Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) by Gregor Hohpe and Bobby Woolf
- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) by Anthropic
