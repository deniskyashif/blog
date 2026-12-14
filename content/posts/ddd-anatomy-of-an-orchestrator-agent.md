---
title: "Anatomy of an Orchestrator Agent"
date: 2026-12-14T14:00:00+03:00
draft: true
summary: "How can a support representative explore delivery options across several systems, and how does a pending decision reach the right manager? We bring an AI agent, a work inbox and a business process together around one order."
tags: ["software-architecture", "domain-driven-design", "distributed-systems", "enterprise-integration", "ai-agents"]
---

This article is part of an ongoing series on Domain-Driven Design. You can check out the rest of the series [here](/tags/domain-driven-design/).

Enterprises often rely on dozens, if not hundreds, of systems to run their business processes. One of the most common complaints I hear from users is that these systems don’t work together. When they don’t, the users become the integration layer: they copy information from one system to another, remember which tool to use for each step, and keep track of handoffs that no single system can see.

That doesn’t mean nothing is integrated. Most enterprises already have some integrations, and the ones I’ve seen work well tend to be narrow in scope: they move a specific piece of data or automate a well-defined handoff. They solve a real problem without trying to connect every step of the process.

Wouldn’t it be better if more of the process were connected? In principle, yes. In practice, Conway’s law, legacy systems, political dynamics, a mix of custom and off-the-shelf software, and unofficial workarounds all make integration harder than it sounds. I’ve seen well-intentioned initiatives make things worse by trying to build one system that does everything or by copying data across systems and then struggling to keep it in sync.

Over the past few years, I’ve done my share of integration work. In this article, I’ll share what I’ve learned and outline a design that can serve as a practical starting point. Before we get into the technical details, I recommend reading my previous post, [*Modeling the Work Between Systems*](/2026/12/14/modeling-the-work-between-systems/). Good integration starts with understanding how the work gets done today, including the handoffs people manage themselves. Only then can you decide where connecting systems will make the work easier.

Let's return to Thursday afternoon, shortly after the representative spoke to Emma and before we found a replacement desk. Customer Support has a case to resolve and a promise to call Emma back by Friday afternoon.

Emma is opening an office on Monday. It's Thursday, the desk she ordered was damaged and we've already missed Wednesday's delivery. She'd prefer oak but would consider another finish if it meant having a desk in time.

## Couple the experience, decouple the systems

The representative knows what she wants to find out. Which desks would fit? Where are they in stock? Could Emma collect one sooner than we could deliver it? Our answers are spread across Catalog, Inventory and Fulfillment. Why should she have to know our context map to ask the question?

Now consider the manager who can approve the extra cost of shipping from another warehouse. They might have no idea Emma's order even exists. In this direction it's the process that needs to find a person.

We'll support both interactions. A representative can start a conversation with an agent that selects and calls tools across bounded contexts. A process can put a decision in a manager's work inbox, where they can act on it directly or ask the agent to investigate. Let's follow the same order through both paths.

## Expose business capabilities

Let's give the representative a single place to ask:

> Check Emma's order ORD-8472. Which desks of the same size could we get to her before Monday? Include collection options near her office.

The language model can interpret the question. It doesn't know what Emma ordered, where the desks are or when the next truck leaves. For those answers it needs access to the systems that do.

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) lets an application discover and invoke **tools** exposed by servers. A tool has a name, a description and a schema describing its inputs. Each bounded context can use a tool to expose an operation in its own business language.

| Example tool | What it represents |
|---|---|
| `Support_GetCase` | A query for the customer's constraints, commitments and open questions |
| `Orders_GetOrderDetails` | A query for the product, quantity and delivery destination |
| `Catalog_FindAlternatives` | A query for products matching the requested dimensions |
| `Inventory_GetAvailability` | A query for available stock by location |
| `Fulfillment_GetDeliveryOptions` | A query for delivery estimates and collection options |
| `Orders_RequestReplacement` | A command that can start a long-running process |
| `Loyalty_AwardGoodwillPoints` | A command to make a discretionary award |
| `Fulfillment_ApproveWarehouseChange` | A decision about an outstanding offer |

The distinction between commands, queries and events from the previous articles still holds. An MCP tool call asking Fulfillment to approve an offer is a command. Fulfillment can reject it. `WarehouseChangeApproved` records a decision that has already been made and can travel to interested consumers as an integration event.

The choice of tools determines how much of the business the agent has to understand. If we expose `SetOrderStatus`, `IncrementStock` and `DecrementStock`, every client needs to know how those operations fit together to cancel an order. If we expose `CancelOrder`, the client can express the intent and leave the rules with Ordering. The same application operation can serve an MCP tool, a checkout application and an administrative API.

## Anatomy of an orchestrator agent

The application hosting the agent acts as an MCP client to several servers. Here's how a request reaches those servers and how work comes back to the user, possibly long after the conversation has ended.

```text
                 Representative or manager
                     ↕              ↑
               Conversation    Work inbox + notifications
                     ↕              ↑
Language model ↔ Agent runtime     Work item projection
                     ↕              ↑
             Execution policy     Integration events
                     ↕              ↑
           Tool registry + MCP     Process manager
                     ↕              ↕
      Support · Orders · Catalog · Fulfillment · Inventory · Loyalty
```

The **tool registry** discovers the available tools and remembers which server provides each one. Prefixing a tool name with its server name lets two contexts both expose a tool called `GetDetails` without ambiguity. The registry knows how to call the tool. It doesn't decide whether Emma needs a replacement.

Before each turn, the runtime assembles the **context** for the model: the conversation, relevant observations, instructions and a selection of tools available to the current user. A small installation might include all of them. As the catalog grows, a selector can narrow the list. A selector that only matches the phrase *late delivery*, for example, might miss collection options. We need to evaluate selection against real requests, including ones expressed in the customer's language.

### Playbooks and skills

A **playbook** captures how experienced representatives approach a situation. For example, *“When comparing collection with delivery, include the store's opening hours and the earliest time the item will be ready.”* We could give the same advice to a new colleague.

We can package that playbook for the agent as a [skill](https://agentskills.io/), together with examples, instructions for using the relevant tools and a template for comparing offers. The runtime can load it when the representative asks about a late delivery.

What if the store must hold an item before we promise collection? Put that rule in the collection service. It has to hold even when the customer uses the website and nobody reads the playbook.

### Choosing the next action

The **language model** proposes the next action. The **runtime** checks the proposal, invokes the tool and returns the observation to the model. A simplified loop looks like this:

```text
while within the task's time and tool-call limits:
    proposal = model.nextAction(conversation, observations, tools)

    if proposal is a question or an answer:
        return it to the user

    check tool access and validate arguments
    if confirmation is required:
        pause and show the proposed action to the user

    result = invoke tool with the appropriate identity
    add result to observations

report completed actions and outstanding work
```

The plan can change after each observation. If there's no matching desk nearby, there's little point querying opening hours. If the order contains two desks of different sizes, the next useful action may be to ask which one Emma meant.

We now have two kinds of orchestration in the same diagram. The agent decides which capabilities might help with the request. The process manager decides how to fulfill a particular business commitment. A synchronous tool call can return `Accepted` and a process identifier in a fraction of a second, while the process it started continues for days.

> **Implementation note:** The reference project runs the order placement workflow in-process with checkpoints for user input. The message-driven replacement saga and work inbox described here are proposed extensions.

## Following a request across systems

Let's run the representative's question through the loop. The following is an illustrative execution trace, with the results abbreviated:

```text
Support_GetCase(ORD-8472)
    → office in Utrecht, needs desk before Monday, prefers oak

Orders_GetOrderDetails(ORD-8472)
    → 140 × 70 cm oak desk, delivery to Utrecht, replacement needed

Catalog_FindAlternatives(140 cm, 70 cm)
    → oak, black, white

Inventory_GetAvailability(oak, black, white, near Utrecht)
    → oak in Amsterdam, black in Utrecht, white unavailable

Fulfillment_GetDeliveryOptions(ORD-8472, available locations)
    → oak: Saturday delivery, €45 extra, approval required
    → black: Friday collection in Utrecht from 14:00 to 18:00
```

The representative gets an answer organized around Emma's deadline:

> The original oak desk could arrive on Saturday if a manager approves €45 in additional shipping. A black desk of the same size is available for collection in Utrecht on Friday between 14:00 and 18:00. Neither option is reserved.

That last sentence matters. We assembled the answer from several observations made at different times. Someone else could have bought the last black desk while we were checking opening hours. A query for availability doesn't give us a reservation.

If every representative asks for these exact details on every call, we should consider building a dedicated read model fed by integration events. The interesting part of this request was that the combination of dimensions, finish, location and deadline emerged from the conversation.

Emma prefers to keep the oak finish. The representative asks:

> Request the Saturday replacement and give Emma 100 goodwill points for the inconvenience.

```text
Orders_RequestReplacement(ORD-8472, oak, Saturday)
    → Accepted: REP-4821, awaiting warehouse approval

Loyalty_AwardGoodwillPoints(Emma, 100, reason: late delivery)
    → Awarded: 100 points
```

The agent can now say *“Emma received 100 points. Replacement REP-4821 is awaiting approval. Saturday delivery hasn't been confirmed.”* Calling both tools successfully doesn't mean both business outcomes have been achieved.

What if the second call times out? The response may have been lost after Loyalty credited the account. Before the first attempt, the application records a stable identifier for the award. If Loyalty recognizes that identifier, we can look up the outcome or safely repeat the same request. Without that support, the agent must report the uncertainty rather than guess from Emma's current balance.

## When the system comes to the user

Let's return to the Saturday replacement. We've eliminated the spreadsheet, but suppose the manager now has to open the warehouse application every few minutes to check for pending approvals. We've kept one particularly wasteful part of the old process: a person polling a system that already knows when it needs their attention.

We can reverse the interaction. When the process manager enters `AwaitingApproval`, it publishes `WarehouseApprovalRequested`. A consumer creates a work item for the responsible manager and sends a notification to the channel where they already work.

```text
Warehouse change requires approval                  REP-4821
Order ORD-8472 · Oak desk · Amsterdam warehouse
Saturday delivery · €45 extra · Hold expires at 15:30

[Approve €45]  [Decline]  [Ask about this offer]
```

The work item carries the process and offer identifiers. Selecting *Ask about this offer* starts a conversation with those references. The agent can fetch the current offer under the manager's identity without copying the representative's entire conversation into a new one.

> Can we deliver before Monday for less?

The agent checks the available routes again. Amsterdam is still the only warehouse that can deliver in time. The black desk in Utrecht is cheaper, but Emma would have to collect it.

> All right, approve the €45.

Whether the manager clicks *Approve* or asks the agent, Fulfillment receives the same `ApproveWarehouseChange(processId, offerId)` command. Accepting it closes the approval task. Fulfillment still has to confirm the hold with Inventory before anyone promises Saturday delivery.

Sending a notification doesn't require a language model. The agent earns its place when the manager asks a question the notification didn't anticipate. It can bring the relevant information into the conversation and submit the decision without asking the manager to find the order in another application.

The notification can be missed. The manager can open it on another device after the offer has expired. Two managers may respond at once. The work inbox needs a durable record, and Fulfillment still has to validate the decision against the current offer. An expired offer should close the corresponding work item just as an accepted decision would.

There's also a difference between *“Do you want me to submit this request?”* and *“Do you authorize the additional €45?”* The first confirms the agent understood the representative. The second is a business decision that only an authorized manager can make.

## Where does state belong?

Imagine the representative signs out, the manager takes over from a colleague and the agent starts with an empty conversation. What do we need to recover?

| Record | What it tells us |
|---|---|
| Conversation | Which alternatives we just compared and what *the cheaper one* refers to |
| Support case | What Emma would accept and who owes her a call by Friday afternoon |
| Fulfillment process | Which offer is current and whether Inventory has confirmed it |
| Work inbox | Which decisions are waiting for the manager on duty |

The inbox is a view of outstanding work. We can route a pending request to the incoming shift without changing the offer. Conversely, a delayed `WarehouseApprovalRequested` mustn't reopen a task we've already closed. We can keep the last process revision applied to each work item, including closed ones, and ignore older updates.

If we lose the conversation, we may have to ask which desk the representative meant. We should never have to ask the model to reconstruct whether the manager approved an expense.

## On whose behalf?

When the representative asks the agent to read Emma's order, we'd expect the same access restrictions to apply as if they opened the order themselves. Delegated access, for example through an on-behalf-of (OBO) token exchange, lets the agent call each service on the user's behalf. Filtering tools helps the model choose relevant operations. The receiving service must still authorize each request.

Now suppose the representative signs out before the manager approves the offer. Should that prevent Fulfillment from confirming the hold? Should the representative need permission to manipulate warehouse stock directly just to request a replacement?

In our example, the representative is authorized to **initiate** the replacement. Once accepted, the process belongs to the business. Its internal commands use the narrowly scoped workload authority of the owning context or process manager. We retain who initiated the request without depending on their original access token to keep the process alive. The manager's approval is a fresh decision under the manager's own authority.

| Action | Whose authority applies? |
|---|---|
| Read Emma's order and request a replacement | The support representative's delegated permissions |
| Confirm the warehouse hold | Fulfillment's workload identity |
| Approve the additional €45 | The approving manager's permissions |
| Independently investigate delayed deliveries every morning | An explicitly authorized agent identity, if we assign it that responsibility |

That last row introduces a different arrangement. Suppose we ask an agent to monitor delays, investigate unusual cases and prepare recommendations before anyone starts a conversation. We can give that agent an identity with permission to read relevant shipments and create cases, without granting it permission to approve costs or issue refunds.

An agent can also be identifiable as the calling application while acting under delegated user authority. *Which software made the call?* and *Whose authority permitted this action?* are separate questions. We want to be able to answer both when we look back at Emma's order.

## What did we learn from the agent?

The representative went looking for delivery options. The approval request found its way to the manager. Both could ask questions about the same order, and both could close the conversation without abandoning the replacement.

The boundary between the two will move. If representatives keep asking the agent to compare local collection with expedited delivery, take those cases back to the people who own Fulfillment. Perhaps collection should be an option in the original process. Perhaps we could offer it to the customer before they have to call us at all.

That's a good outcome for an orchestrator agent: one less routine task for anyone, including the agent, to perform.

## Further reading

- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) by Anthropic
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Agent Skills](https://agentskills.io/)
