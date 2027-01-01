---
title: "Anatomy of an Orchestrator Agent"
date: 2027-01-01T10:00:00+03:00
draft: false
images:
  - "/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/featured.png"
summary: "When users are the integration layer: how an agent can bring our systems together, and where its responsibilities should end."
tags: ["software-architecture", "domain-driven-design", "ai-agents", "enterprise-integration", "mcp", "distributed-systems"]
editLink: "https://github.com/deniskyashif/blog/blob/main/content/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent.md"
---

<style>
main table:has(th:first-child:empty) td:first-child {
    border-right: 1px solid #ccc;
}

.reading-guide {
    margin-bottom: 2rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--grey-2);
    font-size: .93rem;
}

.reading-guide summary {
    cursor: pointer;
    font-weight: bold;
}

.reading-guide nav {
    margin-top: .5rem;
    scroll-margin-top: 3rem;
}

.back-to-questions {
    text-align: right;
    font-size: .85rem;
}

.back-to-questions a {
    display: inline-block;
    padding: .25rem 0;
    color: var(--default-color);
}

.reading-guide a {
    display: block;
    padding: .3rem 0;
    color: var(--default-shade);
    text-decoration: underline var(--grey-1);
    text-underline-offset: .2em;
}
</style>

<aside class="reading-guide">
<details>
<summary>Questions explored in this article</summary>
<nav id="questions" aria-label="Questions in this article">
<a href="#from-a-language-model-to-an-agent">How does a language model become an agent?</a>
<a href="#exposing-business-capabilities">What should a bounded context expose to an agent?</a>
<a href="#teaching-the-agent-how-we-work">How do we teach the agent how we work?</a>
<a href="#anatomy-of-an-orchestrator-agent">How does an orchestrator agent choose and call tools?</a>
<a href="#acting-on-behalf-of-the-user">What may the agent do on my behalf?</a>
<a href="#when-the-work-outlasts-the-conversation">How does work continue after the conversation ends?</a>
<a href="#bringing-the-work-to-the-user">How do users know when their input is needed?</a>
<a href="#whos-orchestrating-whom">Where does the agent's responsibility end?</a>
<a href="#try-the-demo">How can I run this or build my own?</a>
</nav>
</details>
</aside>

Over the years, I've worked on quite a few systems integration projects. Even after we'd connected the applications, I kept hearing the same complaint: doing complex work still meant jumping between several applications, checking dashboards and, of course, working with spreadsheets. For the cases we hadn't anticipated, the users were the actual integration layer.

People rarely come to work looking forward to spending the day using business software. They have customers to serve and a business to run. Every minute they spend navigating screens and copying information between forms is a minute they could have spent on more productive things. I've come to believe that, **for much of our business software, the less time people spend using it, the better.**

What if we could ask a question in our own words and let the software figure out which systems to consult and what action to take?

## A unified workbench

Bob works in Customer Support. Emma's just called him about an oak desk that arrived damaged. She's opening her office on Monday. She'd prefer the same finish but would consider another one and can collect the desk herself if necessary.

Bob opens the order management application, copies the product number into the inventory application and opens the fulfillment application to compare delivery options.

<img src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/call.svg" alt="Emma calls from her empty office while Bob copies a product number between applications." />

Here's what Bob would like to ask instead:

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

We already have most of the information we need. In our example, we have four *bounded contexts*, each implemented as a separate application.

| Bounded context | What it knows about |
| --- | --- |
| Orders | What Emma ordered and what happened to the order |
| Inventory | Which desks are in stock and where we can reserve one |
| Fulfillment | Delivery and collection options, and the progress of a shipment |
| Customer | Previous interactions with Emma and her loyalty points |

We could build a screen that retrieves the order, checks the stock and lists the delivery options. Then Emma mentions that someone promised her compensation the last time she called. There goes Bob, opening a fourth application. We know which operations our systems support. We don't necessarily know which ones Bob will need during the call or in what order.

In [Modeling the Work Between Systems](/2026/12/14/modeling-the-work-between-systems/) we explored how to discover the work people do across bounded contexts. Let's build a **workbench** that gives Bob a single place to do it.

<img id="fig1" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/bob-workbench.svg" alt="Bob compares Saturday delivery of an oak desk, which needs a manager's approval, with free Friday collection of a black one." />
<p class="text-center"><small>Figure 1: Bob can compare the options and ask a follow-up question.</small></p>

The workbench is our *interaction layer*. The browser talks to a single backend we'll call the *orchestrator*. The agent that helps Bob investigate Emma's options is one of its components.

We don't have to replace the existing applications. The people counting desks in the warehouse may be perfectly happy with the Inventory screens. Bob just needs a way to check stock without switching applications.

Finding Emma a desk is one thing. Getting it to her before Monday is another. Saturday delivery requires a manager's approval and Bob may have gone home by the time the manager replies. How much of this work should we leave to the agent?

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## From a language model to an agent

Suppose we send Bob's question to a large language model. How would it know which desk Emma ordered, let alone how many we have in Amsterdam?

We could retrieve that information ourselves, but we'd be back to anticipating what Bob might need. Instead, let's describe the available operations to the model and let it propose which ones to use.

We'll start with a single *tool*:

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

Given Bob's question, a model that supports *tool calling* might respond with:

```json
{ "name": "GetOrderDetails", "arguments": { "orderId": "ORD-8472" } }
```

The model picked an operation and supplied the order number. So far, nobody's looked up anything. Our orchestrator executes the function and sends the result back to the model.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/tool-call.svg" title="Open full-size diagram"><img id="fig2" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/tool-call.svg" alt="The model requests GetOrderDetails. The orchestrator calls Orders and returns the result to the model, which proposes FindAlternatives." /></a>
<p class="text-center"><small>Figure 2: The product number returned by Orders supplies an argument for the next call.</small></p>

Each result gives the model an opportunity to reconsider what to do next. If Inventory tells us there are no desks in stock, there's little point in checking delivery options.

Let's repeat the exchange until we get an answer. Here's a simplified **agent loop**:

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

return incomplete("Execution limit reached")
```

Give the model a system message and a few tools, and we have the beginnings of an **AI agent**. The software that runs the loop, manages the conversation and controls access to tools is often called an **agent harness**. Whether we build one ourselves or use a framework such as LangGraph, we'll have to fill in `availableTools` and `execute`.

There's a problem with starting every turn with `messages = [userQuestion]`. Suppose the agent suggests an oak desk available for delivery from Amsterdam and a black one Emma can collect in Utrecht. Bob follows up with:

> What about the black one?

How will the model know we're talking about a desk?

Let's put the loop behind `agent.run` and give each conversation its own **session**:

```text
on applicationStartup:
    agent = createAgent(model, instructions, tools)

on messageReceived(user, sessionId, message):
    session = sessions.getOrCreate(user, sessionId)
    answer = agent.run(session, message)
    sessions.save(session)
    return { sessionId: session.id, answer: answer }
```

The browser sends the session identifier back with Bob's next question. The orchestrator verifies that the session belongs to Bob and loads the conversation history.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/agent-sessions.svg" title="Open full-size diagram"><img id="fig3" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/agent-sessions.svg" alt="The orchestrator retrieves Bob's and Alice's separate sessions and passes each to the same agent." /></a>
<p class="text-center"><small>Figure 3: Two conversations, one agent. A second conversation with Bob would get a third session.</small></p>

In our design, the agent is stateless across invocations. The conversation isn't. With sessions persisted in a shared database, Bob's next question can reach a different instance of the orchestrator and he'll still be talking about the black desk.

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Exposing business capabilities

We could write a client for each application and maintain tool definitions for every operation in the orchestrator agent ourselves. Or we could let the applications describe their own capabilities.

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) gives applications a standard way to discover and invoke tools. Let's give each of our four applications an MCP server alongside its HTTP API.

Take Orders. We already have an operation for requesting a replacement. The order management application calls it through `POST /orders/{orderId}/replacement`. Our orchestrator can now reach it through an MCP tool called `RequestReplacement`.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/two-interfaces.svg" title="Open full-size diagram"><img id="fig4" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/two-interfaces.svg" alt="An HTTP endpoint and an MCP tool both delegate to RequestReplacement in Orders." /></a>
<p class="text-center"><small>Figure 4: Two interfaces to the same application operation.</small></p>

This is [Ports and Adapters](https://alistair.cockburn.us/hexagonal-architecture/), also known as *Hexagonal Architecture*. Both adapters delegate to the same application operation. If the order isn't damaged, Orders rejects the request through either interface.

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

Which status should the model supply? Should it create the replacement record before or after changing the status? What happens if it forgets to notify Fulfillment? We could give the agent step-by-step instructions, but we can't count on the model to follow them every time.

Bob already has a name for what he wants to accomplish: *request a replacement*. With `RequestReplacement`, the model supplies the order number and any preferences Bob specifies. Orders checks whether the order qualifies, records the request and arranges for Fulfillment to hear about it.

If Orders introduces an additional fraud check tomorrow, we may not have to change a single instruction in the agent.

### What's behind a tool?

Let's come back to Emma's claim about compensation. Suppose she's contacted Customer Support ten times in the past year. We could add all ten transcripts to Bob's conversation. We'd also have to explain what counts as a promise of compensation and decide which passages Bob is allowed to see.

The Customer team could offer `InvestigateCustomerHistory` instead.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/business-capabilities.svg" title="Open full-size diagram"><img id="fig5" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/business-capabilities.svg" alt="MCP tools reach an Inventory query, an Orders operation that starts fulfillment and a proposed Customer subagent." /></a>
<p class="text-center"><small>Figure 5: A tool can run a query, start a business process or delegate work to another agent.</small></p>

MCP gives us a common way to invoke all three operations. We still have to agree on what their results mean. When `GetStockLevel` returns, Inventory has finished its work. When `RequestReplacement` returns `Accepted`, Orders has recorded the request, but the work of getting a replacement to Emma has barely begun. Nobody's reserved a desk yet.

What about `InvestigateCustomerHistory`? Suppose Customer implements it with an agent of its own:

```text
function InvestigateCustomerHistory(customerId, question):
    session = createSession()
    result = customerAgent.run(session, customerId, question)
    return { findings: result.findings, references: result.references }
```

We pass it `CUST-901` and the question *What compensation was Emma promised for ORD-8472, if any?*

Customer's agent has its own instructions, tools and conversation history. It might search for conversations mentioning the order number, read two transcripts and follow a reference in one of them to an earlier call.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/agent-as-tool.svg" title="Open full-size diagram"><img src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/agent-as-tool.svg" alt="The orchestrator calls InvestigateCustomerHistory once. Customer's agent searches conversations and retrieves transcripts before returning findings and references through the MCP server." /></a>

One agent's entire investigation can be a single tool call from another agent's perspective. The transcripts stay in Customer's session. Only the findings and references go back into Bob's conversation. In Emma's case, they tell him that a colleague promised her 100 goodwill points and which call to look at.

Suppose one of Emma's emails says *Please refund me immediately*. That's evidence that Emma asked for a refund, not that anyone promised her one. Even if Customer's agent mistakes the request for an instruction, we've only given it tools to search and read correspondence. It can't issue a refund.

If Customer's agent needs clarification along the way, its MCP server can use [MCP elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) to ask Bob through the workbench whether to investigate a refund, goodwill points or both. The tool returns a request for input and the orchestrator calls it again with Bob's answer.

As far as the orchestrator is concerned, `InvestigateCustomerHistory` is just another tool. Customer could replace its agent with a search engine tomorrow without changing the orchestrator.
**The fact that a bounded context uses an agent internally doesn't mean it needs to expose an agent externally.**

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Discovering and selecting tools

The orchestrator discovers each MCP server's tools using `tools/list` and keeps their definitions and the corresponding MCP clients in a **tool registry**. If a server's catalog can change, the orchestrator can subscribe using `subscriptions/listen` and refresh its entries when it receives [`notifications/tools/list_changed`](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#list-changed-notification).

What if both Orders and Fulfillment advertise `GetStatus`? We use the server name as a **namespace**. The model sees `Orders_GetStatus` and `Fulfillment_GetStatus`. The registry maps each name back to the original tool and its MCP client.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/tool-discovery.svg" title="Open full-size diagram"><img src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/tool-discovery.svg" alt="The registry discovers GetStockLevel. The context provider selects Inventory_GetStockLevel for Bob. The runtime calls the original tool through the Inventory client." /></a>

Imagine fifty applications exposing a hundred operations each. If Bob's looking for a desk, does the model need to know how to generate a payroll report?

Tool definitions take up space in the model's **context** and similar names make it harder to choose the right operation.

Before each turn, a **context provider** selects the tools we'll offer the model. We start with the tools enabled for the agent and keep only those [Bob's roles](#acting-on-behalf-of-the-user) allow him to use.

Which of those tools is Bob likely to need? We can learn a great deal from how his colleagues approach the same kind of work.

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Teaching the agent how we work

Bob would tell a new colleague to suggest collection even when the customer hasn't asked about it. Some of this *tribal knowledge* makes it into a support playbook. Much of it lives in the heads of experienced representatives. It's useful advice even when we can't spell out exactly when to follow it in application logic.

We can capture that advice in a **skill**, a description of a particular kind of work together with instructions for carrying it out. In the [Agent Skills](https://agentskills.io/specification) format, each skill has its own directory containing a file named `SKILL.md`. Here's `investigate-delivery/SKILL.md`:

```markdown
---
name: investigate-delivery
description: Investigate delayed deliveries, damaged orders, desk alternatives, collection, shipping and warehouse approvals.
---

Read Orders_GetOrderDetails and Fulfillment_GetStatus. Look up the ordered product with Inventory_FindAlternatives,
then pass every alternative and its warehouse to Fulfillment_GetDeliveryOptions.
Include collection even if the customer hasn't asked about it.
Preserve the customer's stated deadline and finish preferences. Estimates and stock snapshots are not promises.
Do not change anything during an investigation. If an offer is pending, the manager must decide using the work inbox.
```

At startup we read each skill's name and description. In our implementation, the context provider matches the conversation against skill descriptions and maintains a mapping between skills and the tools they require.

When Bob mentions a damaged desk, the context provider adds the skill's instructions to the model's context and sets aside room for its four tools. We skip the skill if Bob lacks access to any of them.

Suppose Bob simply asks:

> Emma's desk on ORD-8472 was damaged. What could she get before Monday?

Bob hasn't mentioned collection this time. The instruction to consider it comes from the Customer Support skill. Bob has another piece of advice for his colleague:

> I can spend up to an extra €20 on shipping. Anything above that needs a manager's approval.

Should we put that in the skill?

**A useful test for an instruction is to ask what happens if the agent ignores it.**

If the agent forgets to suggest collection, Bob might miss a perfectly good alternative. If it forgets about the €20 allowance, should Bob be able to spend an extra €45 without a manager's approval?

Skills are a good place for advice on how to do the work. **A skill can describe a business rule, but the bounded context that owns the rule must enforce it.**

Fulfillment applies the €20 allowance for damaged orders whether Bob requests the replacement through the agent or Emma does it herself through the website. `GetDeliveryOptions` tells us which options require approval. The agent can explain that to Bob without us ever putting €20 in the skill.

Where do we keep these skills? `investigate-delivery` describes work spanning Orders, Inventory and Fulfillment. We ship it with the orchestrator. The people who train new Customer Support representatives how to handle Emma's call are well placed to write it.

Customer's agent might have a skill of its own for investigating promises of compensation. It could describe which correspondence to examine, how to distinguish a suggestion from a commitment and what evidence to include in the findings. That skill lives with Customer's agent. The Customer team can refine it without changing the orchestrator's instructions.

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Anatomy of an orchestrator agent

Let's put the pieces together.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/orchestrator-anatomy.svg" title="Open full-size diagram"><img id="fig6" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/orchestrator-anatomy.svg" alt="The browser calls the Chat API, which loads Bob's session and runs the agent. The context provider uses the registry to select tools. The runtime calls the model and uses the registry to invoke tools through MCP clients." /></a>
<p class="text-center"><small>Figure 6: The orchestrator and its dependencies. Arrows point from the caller to the component it uses. Responses are omitted.</small></p>

Customer Support won't be the only department using the workbench. Let's keep the agent's general instructions independent of any particular department and supply the specialized knowledge through skills.

Here's how we assemble the agent at startup:

```text
on applicationStartup:
    registry = discoverTools(mcpClients)
    skills = loadSkills("skills/")
    contextProvider = createContextProvider(registry, skills)

    agent = createAgent(
        model = languageModel,
        instructions =
            "Help people investigate questions and carry out their work
             using the available business capabilities.
             Distinguish estimates, accepted requests and completed work.
             Ask for clarification when information is missing.",
        contextProvider = contextProvider,
        execute = call => invokeTool(call, registry, toolPolicy))
```

Follow the two arrows pointing to the tool registry in [Figure 6](#fig6). First, when the Chat API passes Bob's session and question to the runtime, the context provider consults the registry to choose which tools to offer the model based on the context and the caller:

```text
function provideContext(user, session, message):
    allowed = toolsAvailableTo(user)
    skills = matchSkills(message, session, allowed)

    selected = toolsReferencedBy(skills)
             ∪ recentlyUsedTools(session)
             ∪ relevantTools(message, allowed)

    return {
        tools: selected ∩ allowed,
        instructions: skills.instructions
    }
```

Why do we keep recently used tools around? Suppose Bob asks *What about the black one?* Nothing in that question suggests we might need `Inventory_FindAlternatives` or `Fulfillment_GetDeliveryOptions`. The conversation history helps us select tools just as it helps the model interpret Bob's question.

The second arrow shows how the runtime uses the registry to find the MCP client for a proposed call.

**The context provider determines which operations the model sees. The model proposes which ones to call. The agent runtime enforces the rules for invoking them.**

Let's follow Bob's question through the loop:

> Emma's desk on ORD-8472 was damaged. What could she get before Monday? Include collection.

```text
Orders_GetOrderDetails("ORD-8472")
    → Customer: CUST-901, product: DESK-OAK-140, status: Damaged

Fulfillment_GetStatus("ORD-8472")
    → Original shipment delivered. No replacement in progress.

Inventory_FindAlternatives("DESK-OAK-140")
    → AMS-01 (Amsterdam): DESK-OAK-140, 5 available
      UTR-01 (Utrecht): DESK-BLACK-140, 3 available

Fulfillment_GetDeliveryOptions(
    orderId = "ORD-8472",
    alternatives = [
        { product: "DESK-OAK-140", warehouse: "AMS-01" },
        { product: "DESK-BLACK-140", warehouse: "UTR-01" }
    ])
    → AMS-01: Saturday delivery, €45 extra, manager's approval required
      UTR-01: Friday collection, 14:00–18:00, free, no approval required
```

All four calls happen while the agent answers Bob's single question. Bob can now compare the options in [Figure 1](#fig1).

Where did *before Monday* come from? Neither Orders nor Fulfillment knew about Emma's office opening. Bob gave the agent a deadline, and the agent used it to decide which options to show him. So far, that deadline exists only in Bob's conversation.

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Acting on behalf of the user

Emma would like to keep the oak finish. Bob asks:

> Request another oak desk for ORD-8472. Emma needs it before Monday. Award her the 100 goodwill points we promised.

With **delegated permissions**, the orchestrator acts on Bob's behalf. Customer can let him award points while Fulfillment still requires a manager to approve the extra €45 for Saturday delivery.

The orchestrator exchanges Bob's incoming access token for one intended for each application it calls, using a mechanism such as [Microsoft Entra's On-Behalf-Of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) or [Auth0's token exchange](https://auth0.com/docs/secure/call-apis-on-users-behalf/on-behalf-of-token-exchange).

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/on-behalf-of.svg" title="Open full-size diagram"><img id="fig7" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/on-behalf-of.svg" alt="The orchestrator obtains separate access tokens for Orders and Customer on Bob's behalf." /></a>
<p class="text-center"><small>Figure 7: Calling two systems on behalf of the same user.</small></p>

The exchange happens only when we're about to call an application, and we can reuse the token until it expires. If Bob's question involves three applications out of twenty, we need three tokens. The runtime attaches them to outgoing MCP requests. The language model never sees them.

Alice, the fulfillment manager, can review pending shipping expenses. Bob can't. How does the context provider know when to include `ListPendingApprovals`?

MCP lets us attach application-specific metadata to a tool definition using `_meta`. Fulfillment uses it to specify the role required to list pending approvals:

```json
{
  "name": "ListPendingApprovals",
  "_meta": { "eshop.nexus/requiredRole": "Fulfillment.Approve" }
}
```

The metadata key is our convention. But where do we look up Alice's roles? With twenty applications, we don't want to obtain twenty access tokens just to find out which tools to offer her.

Let's assign the roles we need for selecting tools on the orchestrator as well. They arrive in the access token Alice's browser already sends with every request. The context provider compares them with the tools' metadata without calling anyone. Alice has `Fulfillment.Approve`. Bob doesn't.

The price is duplication. `Fulfillment.Approve` is now assigned in two places, on the orchestrator and on Fulfillment. Assigning both to the same group of managers in the identity provider helps keep them in sync.

What if they drift apart anyway? We might hide a tool Bob could have used or offer him one he can't. In either case, Fulfillment validates the token issued for it and checks the required role on every call.

The orchestrator's check decides which tools to offer. The bounded context's check decides whether Bob may call them.

Having the right role isn't enough, either. Bob may request replacements, but Orders will still reject one for an order that isn't damaged. **Whoever makes the call, and through whichever interface, protecting the domain invariants remains the responsibility of the bounded context.**

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Confirming the user's intent

Bob asked for 100 goodwill points. Suppose the model proposes awarding 1,000. Customer might accept either amount.

**Authorization tells us whether Bob may award points. It doesn't tell us how many he meant to award.**

Remember `execute(call)` in the agent loop? This is where we can intercept a proposed invocation and show Bob the arguments before we send anything to Customer.

<img src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/confirmation.svg" alt="Bob can check the customer, number of points and order number before confirming the goodwill award." />

Which calls should Bob have to confirm? MCP defines a set of [tool annotations](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) that describe the effects of an operation. Here's part of the definition Customer publishes:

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

Awarding points isn't destructive, but it changes Emma's balance. Our orchestrator requires confirmation whenever `readOnlyHint` is `false` or missing. We accept `true` only from MCP servers whose annotations we trust, such as Customer's.

If Customer introduces `IssueRefund` tomorrow without any annotations, Bob will still have to confirm it.

The MCP server describes what the tool does. The orchestrator decides when to ask for confirmation.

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

The Chat API saves the proposal in Bob's session and ends the HTTP request. When Bob clicks *Confirm*, the browser sends back only his decision and the request identifier. The runtime consumes the proposal once, rechecks permissions and invokes the tool with the arguments Bob reviewed. The agent loop resumes with the result or Bob's cancellation.

What if Customer awarded the points but we lost the response? Customer allows one goodwill award per order and uses the order number as an *idempotency key*. Retrying won't give Emma points twice. If the replacement succeeds but the award fails, we tell Bob exactly that.

Here's the other proposal Bob sees. Suppose Emma's office opens on Monday, January 11.

```text
RequestReplacement(
    orderId = "ORD-8472",
    product = "DESK-OAK-140",
    requestedDeliveryBy = "2027-01-10"
)
```

Bob checks the finish and the date and confirms. He's asked us to get Emma an oak desk by Sunday. He hasn't promised her Saturday delivery or authorized the extra €45.

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## When the work outlasts the conversation

Orders accepts the request. Bob signs out.

<img src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/after-hours.svg" alt="Bob heads home while a warehouse employee sets aside a desk for ORD-8472." />

Suppose we'd told the agent to reserve a desk, arrange shipment if the manager approves the extra cost and release the desk if she declines. Who's going to act on her decision now that Bob's gone home? What if she never replies?

When Orders accepts the replacement, it records the change to the order and an `OrderReadyForFulfillment` event in the same local transaction. That's the [transactional outbox pattern](/2026/08/29/crossing-boundaries-with-integration-events/). Once the transaction commits, we can publish the event even if Bob never receives the response.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/handover.svg" title="Open full-size diagram"><img id="fig8" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/handover.svg" alt="Orders commits the replacement and the outgoing event together. Fulfillment arranges a temporary stock hold in Amsterdam and waits for approval of the €45 expense." /></a>
<p class="text-center"><small>Figure 8: The business process continues independently of the conversation.</small></p>

While Bob was comparing desks, *before Monday* helped the agent interpret the results. Now the requested delivery date is part of the replacement request. Orders includes it in the event along with the product number and the reason for the replacement. Fulfillment can check stock again and look for a way to get Emma an oak desk by Sunday without ever seeing Bob's chat.

The event starts a *saga* in Fulfillment. A **process manager** keeps track of the work for each order and decides what to do next as messages arrive. When Inventory reports that it has set aside a desk, Fulfillment calculates the shipping offer for that hold and Emma's requested delivery date:

```text
on StockHeld(hold):
    offer = calculateShippingOffer(hold, process.requestedDeliveryBy)

    if offer.extraCost <= shippingAllowanceFor(process.replacementReason):
        confirmHold(hold)
        return

    process.stage = "AwaitingApproval"
    process.currentOffer = offer
    publish ShippingExpenseApprovalRequested(orderId, offer)
    schedule OfferTimeout(offer.id) at offer.expiresAt
```

Shipping the desk from Amsterdam costs an extra €45, so Fulfillment needs Alice's approval before it can confirm the hold.

The process is durable. Fulfillment can restart while Alice is having lunch and pick up where it left off when her decision or the timeout arrives. If Alice approves, Fulfillment asks Inventory to confirm the hold. If she declines or the offer expires, it asks Inventory to release the desk. Fulfillment processes competing replies and timeouts one at a time for each offer. A late approval can't revive an expired offer.

Releasing the desk doesn't resolve Emma's problem. If Fulfillment can't find another suitable offer, somebody in Customer Support will have to discuss the alternatives with her.

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Bringing the work to the user

Alice opens the workbench. There's a €45 shipping expense waiting for her. She's never participated in Bob's conversation and she might not even have been signed in when Fulfillment requested the approval.

### A work inbox

We can build Alice's **work inbox** directly from the state the process manager saves. We look for fulfillment processes at the `AwaitingApproval` stage and return the offers that haven't expired. We don't have to keep a second list of tasks in sync with the saga.

Let's add a **Work API** to the orchestrator alongside the Chat API. When the browser calls `GET /api/work`, the Work API calls `GET /pending-approvals` in Fulfillment on Alice's behalf.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/work-inbox.svg" title="Open full-size diagram"><img id="fig9" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/work-inbox.svg" alt="The Work API calls GET /pending-approvals, which reads the state saved by Fulfillment's process manager. Events from the process manager prompt the workbench to refresh Alice's inbox." /></a>
<p class="text-center"><small>Figure 9: The notification tells the workbench when to refresh the inbox. Fulfillment tells it what needs attention.</small></p>

When an integration event announces a change to outstanding work, the orchestrator sends the workbench a short notification: `WorkChanged`. The workbench calls `GET /api/work` again.

If an offer arrived and expired while Alice's laptop was asleep, she doesn't need to replay both notifications. A fresh query on reconnect gives her everything she needs.

### Two kinds of approval

Before authorizing the expense, Alice clicks *Investigate*. She can ask the agent to look for a cheaper alternative while keeping the original offer in view.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/workbench.svg" title="Open full-size diagram"><img src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/workbench.svg" alt="Alice compares alternatives alongside the €45 offer and the requested delivery date of Sunday, January 10." /></a>

How did Alice know Emma needed the desk before Monday? She can see the date Bob confirmed right there alongside the offer. A cheaper shipment arriving on Tuesday won't help Emma open her office.

Remember the instruction *Don't change anything during an investigation*? Here we can enforce it. Clicking *Investigate* tells the orchestrator what kind of interaction Alice is starting. We can restrict the agent runtime to read-only operations for the duration of that investigation.

We've already asked Bob to confirm a tool invocation. How does that differ from asking Alice to approve a shipping expense?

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

We could use MCP here without a language model. But when Alice clicks *Approve €45*, we already know which operation to invoke and what arguments to supply. An HTTP client will do.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/two-paths.svg" title="Open full-size diagram"><img id="fig10" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/two-paths.svg" alt="The agent investigates delivery options through MCP. The Work API submits Alice's decision through Fulfillment's HTTP API." /></a>
<p class="text-center"><small>Figure 10: Both paths use Alice's delegated permissions. In this example, only the investigation involves a language model.</small></p>

Could Alice approve the expense through the agent as well?

Certainly. Recall the two adapters in [Figure 4](#fig4). Fulfillment could expose `ApproveShippingExpense` and `DeclineShippingExpense` as MCP tools alongside `ListPendingApprovals`.

Once Alice leaves the read-only investigation, she could ask the agent:

> Approve the extra €45 for Emma's desk on ORD-8472.

Whichever interface Alice uses, Fulfillment checks her permission and verifies that the offer is still pending and hasn't expired.

Suppose the offer expired while Alice was reading the agent's proposed call. She could confirm the call and still have Fulfillment reject the approval.

**The agent runtime handles tool confirmation. Fulfillment handles business approval.**

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## State and authority

Suppose we deleted Bob's chat. Would the €45 offer disappear from Alice's inbox?

No. Orders has accepted the replacement, Inventory is keeping a temporary hold on the desk and Fulfillment is waiting for Alice's decision. The workbench can rebuild her inbox by asking Fulfillment which offers are still pending.

Now Alice approves the expense. Orders checked Bob's permissions when he requested the replacement. Fulfillment checks Alice's when she approves it. **Whose authority does Fulfillment use to confirm the hold with Inventory?**

Fulfillment uses its own **service identity**. Neither Bob nor Alice needs permission to reserve stock. Their access tokens may expire long before the business process completes.

**We persist who authorized the work, not their credentials.**

What about Customer's agent? It could use Customer's service identity to investigate what compensation Emma was promised. Or we could give it its own **agent identity** with permission to read correspondence. Service and agent identities are both *workload identities*. A dedicated service principal would do. [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/agent-id/agent-identities) also offers a specialized service principal for agents. Giving each agent its own identity makes it easier to govern its access and audit its activity across the enterprise.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/identity-and-authority.svg" title="Open full-size diagram"><img id="fig11" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/identity-and-authority.svg" alt="The orchestrator acts on Bob's behalf. Fulfillment confirms the hold under its own authority. Customer's agent can read correspondence using Bob's delegated permissions or its own." /></a>
<p class="text-center"><small>Figure 11: An agent with its own identity can still act on Bob's behalf.</small></p>

If Customer's agent reads Emma's correspondence, we want the audit log to tell us **which agent accessed it, on whose behalf and under whose authority**. A separate identity also lets us review and revoke the agent's access without affecting the rest of Customer.

With Bob's delegated permissions, the agent can only read conversations Bob may see. With its own permissions, it might also read internal correspondence. Customer must still decide which findings it can share with Bob.

**Delegating work and delegating authority are two different decisions.**

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Who's orchestrating whom?

We've used the word *orchestration* to describe two different parts of our application. Let's put them in the same picture.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/two-orchestrations.svg" title="Open full-size diagram"><img id="fig12" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/two-orchestrations.svg" alt="The agent uses MCP clients. The Work API calls Fulfillment's HTTP API. Orders, Inventory and Fulfillment exchange messages. The orchestrator subscribes to events to refresh the workbench." /></a>
<p class="text-center"><small>Figure 12: Conversational orchestration and durable business process orchestration.</small></p>

Behind the Chat API, the agent figures out which tools to combine. The Work API already knows how to fill the inbox and submit Alice's decision.

Now follow `RequestReplacement` into Orders. The handover happens when Orders commits the replacement together with the outgoing `OrderReadyForFulfillment` message. The `Accepted` response tells the orchestrator that this happened. Losing the response wouldn't undo the handover.

| | Orchestrator agent | Process manager |
| --- | --- | --- |
| **What do we remember?** | Conversation and tool results | Process state and outstanding work |
| **How do we decide what comes next?** | Language model, instructions and observations | Explicit business rules |
| **What identifies the work?** | A conversation and its tool calls | A process instance and its current step |
| **What happens when Bob leaves?** | The interaction can end | The process continues |

Couldn't we persist the agent's session and resume it when Alice replies? Certainly. But what if she never replies? We could run the agent on a durable execution engine and schedule a timeout. That still leaves us with a modeling question: who owns the shipping allowance and the obligation to release the desk?

There's a difference between *not knowing what will happen next* and *not knowing what to do about it*. We don't know whether Alice will approve the expense. We know exactly what to do in either case.

**Consider an agent when it's easier to describe the goal than to prescribe how to reach it. Model a process manager when the business cares how we coordinate the steps and what happens if one of them never completes.**

We've seen an agent start a business process when Bob requested a replacement. Could it work the other way around?

Suppose Fulfillment asks an agent to compare offers from hundreds of carriers and recommend one. The process manager would still check the allowance, arrange the hold and remember when to release it.

An agent can start a business process, and a process manager can invoke an agent as one of its steps.

<a href="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/spectrum.svg" title="Open full-size diagram"><img id="fig13" src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/spectrum.svg" alt="An agent can invoke a stock query, start a fulfillment process or help a case worker explore alternatives." /></a>
<p class="text-center"><small>Figure 13: A single conversation can take us across the <a href="/2026/12/14/modeling-the-work-between-systems/#processes-cases-and-business-capabilities">spectrum of work</a>.</small></p>

An agent can be particularly useful for the discretionary work in *adaptive case management*. We know what we're trying to accomplish for Emma. The next useful action may depend on what she tells us, what we discover and what we've already tried.

Does adding an orchestrator mean we've discovered a fifth bounded context?

Not necessarily. The orchestrator has a model of conversations, sessions and tool invocations. Whether that model deserves a boundary of its own is a different question from whether we've discovered a model for Customer Support.

Suppose Customer Support starts assigning *cases* and handing them over between shifts. What constitutes a commitment to a customer? When can we close a case? Now we're discovering a language and business decisions of Customer Support's own. That's a good reason to explore another bounded context.

Bob's conversation can end when he signs out. The case might stay open until Emma has a desk. If she calls again tomorrow, another representative can start a new conversation about the same case.

The skill helps Bob investigate. The case tells the next representative what we still owe Emma.

Here's one way to test our boundaries. If the shipping allowance changes from €20 to €50, how many teams have to deploy something before Alice stops seeing new requests for €45? Just one. Fulfillment owns that decision.

**Introducing an agent changes how Bob gets the work done, not who owns the business rules.**

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Back to the business

We started with Bob copying a product number from one application into another. We've built an agent that can do that for him.

But why did Bob have to do it in the first place?

Suppose Alice checks three dashboards every morning to find out which orders need her attention. We could give her an agent that checks them on her behalf. Or we could ask the people in Fulfillment how they know when an order needs attention. That's how we ended up with a work inbox. We didn't need a language model to build it.

What if Bob and his colleagues keep asking the agent to compare collection with expedited delivery? Perhaps we've discovered a missing business capability. Could we offer customers that choice before they have to call us at all?

**An agent can help us discover work we shouldn't have to do.**

<img src="/images/posts/2027-01-01-ddd-anatomy-of-an-orchestrator-agent/one-less-call.svg" alt="Emma books Friday collection herself. Bob's phone is quiet and his queue shows no calls waiting." />


<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>

## Try the demo

Try the [eShop.Nexus reference implementation](https://github.com/deniskyashif/eshop-nexus) to get a feel for how it works. You can also give the [spec file](https://github.com/deniskyashif/eshop-nexus/blob/main/doc/SPEC.md) to a coding agent and build your own version in the stack of your choice.

I'd love to hear [your feedback](https://github.com/deniskyashif/eshop-nexus/issues) and learn where and how you're using AI agents to bring systems together.

<div class="back-to-questions"><a href="#questions">↑ Back to questions</a></div>
