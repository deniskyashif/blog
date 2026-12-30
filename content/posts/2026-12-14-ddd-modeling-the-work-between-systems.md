---
title: "Modeling the Work Between Systems"
date: 2026-12-14T08:00:00+03:00
draft: false
images:
  - "/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/featured.png"
summary: "What people do when our systems fall short, and what that tells us about our domain model."
tags: ["domain-driven-design", "software-architecture", "business-processes", "enterprise-integration", "product-development"]
editLink: "https://github.com/deniskyashif/blog/blob/main/content/posts/2026-12-14-ddd-modeling-the-work-between-systems.md"
---

In [Modeling Facts and Reactions with Domain Events](/2026/07/25/modeling-facts-and-reactions-with-domain-events/), we saw how a model records a business fact and lets each interested party decide how to react. In [Crossing Boundaries with Integration Events](/2026/08/29/crossing-boundaries-with-integration-events/), we followed one such fact from Ordering to Fulfillment and looked at what it takes to deliver it reliably.

In both articles we looked at the system **from the inside out**. We started with a domain model, explored how different parts of it interact and gradually expanded our view to include other bounded contexts.

This time, let's work **from the outside in**. We'll use a single customer's order as an exercise in **domain discovery**. What is the business trying to accomplish? How do people and software work together to get there? How much of that work would we recognize in our domain model?

Let's extend the example from the previous article a little. Ordering takes the customer's order and Fulfillment arranges for the goods to be shipped. Fulfillment asks Inventory to reserve the items and, once they're reserved, instructs the warehouse staff through their warehouse management system.

<img id="fig1" src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/dispatch.svg" alt="Ordering hands the order to Fulfillment, which reserves stock with Inventory, requests shipment and reports dispatch to Ordering." />
<p class="text-center"><small>Figure 1: From taking an order to dispatching it.</small></p>

It's Tuesday. We've promised to deliver an oak desk to Emma on Wednesday. She's just received a message saying there's a problem with her order and calls to find out what's happened. We can tell her that Fulfillment received the order, Inventory reserved a desk and the warehouse reported that the last one on the shelf was damaged.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/emma.svg" alt="Emma calls from her empty office with a laptop balanced on her knees." />

She has a reasonable follow-up question:

> So who's getting me another desk?

We can account for every message we've exchanged so far and still have trouble answering Emma's question. **A business process exists whether we've modeled it in software or not.** If our systems don't coordinate the work, the people using them will often find a way to do it themselves.

## How does the business actually work?

Let's ask someone from Customer Support what happens when a reserved item turns out to be damaged.

> We find another warehouse that can ship it.

That sounds straightforward enough. We ask the representative to show us how she'd do it for Emma's order. She looks up the date we promised Emma, finds another warehouse with a desk in stock and checks when the next truck leaves. She can get the desk there on time, but it'll cost us an extra €45.

She asks the warehouse to set the desk aside and shows us what she does next.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/conversation.svg" alt="A developer takes notes as the support representative points to the €45 quote on her screen and says, ‘Then I copy the order number and the shipping quote into Excel…’" />

She posts a link to the spreadsheet in a group chat. We ask what she's waiting for.

> Anything over €20 needs an approval from a manager.

Why does she keep refreshing the warehouse application?

> They'll only hold it for 30 minutes. Sometimes I get the thumbs-up and the desk is already gone.

And the spreadsheet? Couldn't she just post the quote in the chat?

> My shift ends in ten minutes. How would the next person know which orders we're still waiting on?

Let's get the warehouse staff, representatives and managers together and walk through a few orders, including one where the approval came too late. In a large organization it's quite common for each department to know its part of a process without anyone having the complete picture. Some of the rules are in the training material. Others are part of the company's *tribal knowledge*.

We can use [EventStorming](https://www.eventstorming.com/) to put what happened on a timeline. Let's ask the manager to mark when they approved the expense and the representative to mark when she learned about it. We might find *Hold expired* right between the two.

## When people become the integration layer

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/integration.svg" alt="A support representative moves information between applications as the clock ticks." />

The spreadsheet and the chat are absent from the official description of Fulfillment. Remove either tomorrow and we'd have trouble getting desks to customers. We've discovered a **shadow process**.

### The spreadsheet as a source of domain knowledge

The good news is that the story behind a single row in the spreadsheet can tell us a great deal about how the business works. Let's ask the representative to explain each column.

| What we see in the spreadsheet | What the business uses it for |
|---|---|
| Order number and shipping quote | Match a decision to a particular offer |
| Empty approval column | Find work that's still pending |
| Manager's initials and a timestamp | Record who decided and when |
| Notes for the next shift | Hand over unfinished work |

Before we retire the spreadsheet, we'd better understand who's going to take over each of those jobs.

Whenever we see someone copying information between applications, it's worth asking what happens between reading it in one and entering it into the other. Sometimes the answer is *nothing*. We've found a missing integration.

But suppose the representative reads Friday in the warehouse application and enters Monday in the customer support application. Why Monday?

Friday is the earliest the warehouse can dispatch the desk. The carrier takes one working day to deliver and doesn't deliver on weekends. Monday is the earliest delivery date we can promise the customer.

Now suppose we'd been asked to keep the shipping dates in the two applications in sync. Had we simply copied the date from one to the other, we'd have promised the customer delivery on Friday, the very day the desk leaves the warehouse.

What looked like a missing integration turned out to be a business rule.

In Domain-Driven Design we develop a **ubiquitous language** with domain experts. The terms we use when we talk about the work should carry through to the model and the code.

When the warehouse says it can *dispatch on Friday*, we'd like to see `dispatchOn(Friday)` in the code. When Customer Support says it can *promise delivery by Monday*, we'd expect `promiseDeliveryBy(Monday)`. Calling both dates `shippingDate` makes it harder to tell which one we mean and hides the rules that connect them.

## Are we automating the right thing?

We could give the manager an approval button and have the software do the bookkeeping. Before we do, let's find out why the threshold is €20. When did we last change it? How often does a manager decline? What does it cost us to miss a delivery while we wait?

Suppose we go through last month's requests and find that managers approved almost every expense below €50. Let's start with the few they declined. Was there something about those orders that the amount alone doesn't tell us? It turns out the manager had found a cheaper warehouse that could meet the same deadline. Why wait for a manager to compare the alternatives?

We started with a requirement to automate an approval. We might have discovered that what we actually need is a better way of comparing shipping options.

Let's sit down with the representatives, managers, product team and engineers and try a different approach. Given the same orders, what would have happened if we'd shown the representative the cheapest option that met the delivery promise *before* she put anything on hold? How many customers would have received their orders on time?

Understanding how a process works is only part of the exercise. Questioning why it works that way and trying out better ways of working are part of **product design**. Taking every request at face value is how we end up building [Homer Simpson's car](https://en.wikipedia.org/wiki/Oh_Brother,_Where_Art_Thou%3F) — faithfully delivering everything that was asked for and nothing anyone actually needed.

If we simply move the approval column from Excel to a web application and Emma still misses her delivery waiting for a decision nobody needed to make, what have we gained?

## Making the process explicit

Let's keep the €20 allowance for now and try comparing the options up front. We draw the process as it happens today, including the chat and the handover, and then sketch how we'd like it to work. The first time around we give the manager 30 minutes to decide. Someone from the warehouse asks when the last truck leaves.

Let's put Tuesday's events on a timeline:

| Time | What happened to Emma's order |
|---|---|
| 16:40 | The warehouse agreed to hold the desk until 17:10. |
| 16:50 | The warehouse stopped accepting shipments for the last truck. |
| 17:00 | The truck left. |
| 17:05 | The manager approved the extra €45. |

Was the hold still valid at 17:05? Yes. Could we still get the desk to Emma on Wednesday? No. We've been asking Inventory how long we have to make a shipping decision. Inventory could only tell us how long it would keep the desk for us.

We agree with Fulfillment that a *shipping offer* expires at the earlier of the hold's expiry and the warehouse's cutoff for accepting the shipment. For Emma's order we had **ten minutes** to decide and get the shipment accepted. That's a rule we can now test.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/approval.svg" alt="A viable offer above €20 needs a manager's decision. A timeout releases the hold and restarts the search. A rejection releases it and refers the order to Support. If no offer remains, Support takes over." />
<p class="text-center"><small>Figure 2: Changing warehouses, from Fulfillment's point of view.</small></p>

In [Business Process Model and Notation (BPMN)](https://www.omg.org/spec/BPMN/) the diamonds in Fig. 2 represent choices. The little clock attached to the manager's task is an *interrupting boundary timer*. If the offer expires while we're waiting, we withdraw the request, release the hold and look for another viable offer. If no warehouse can meet the deadline, we refer the order to Customer Support.

The last step of booking the shipment is a subprocess we'll look at shortly. A new representative can already see why a manager's approval at 17:05 won't help. Until we spoke to the warehouse staff, we didn't know that either.

Let's keep these models in a shared, searchable repository. The team that owns a process keeps its model up to date; anyone following the work across teams can find it. Record the reasons for the rules alongside the diagram. Why does the offer expire at 16:50 when the warehouse will hold the desk until 17:10? Keeping the answer with the model preserves knowledge that might otherwise get lost in a chat thread or when someone leaves.

## Who decides what happens next?

Let's go back to [Fig. 1](#fig1). Once the warehouse dispatches the order, Fulfillment publishes `OrderDispatched` and Ordering updates the order.

If we want to notify the customer when the order ships, we can introduce another consumer of `OrderDispatched`. Nobody preparing the shipment needs to know about it. When participants coordinate by reacting independently to events, we call it **choreography**.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/choreography.svg" alt="Fulfillment publishes OrderDispatched. Ordering and Notifications react independently." />
<p class="text-center"><small>Figure 3: Choreography — reacting independently to a business event.</small></p>

The outbox and inbox from the previous article help us deliver and process each message reliably. Every message could arrive exactly as intended and we'd still need to decide what to do about a late approval. Keep in mind though that **delivery is not coordination.**

### Give the process an owner

A [Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) remembers how far a particular process has progressed and uses that information to decide what to do next. When a participant directs the work this way, we call it **orchestration**.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/orchestration.svg" alt="The Fulfillment process manager asks Inventory to confirm a stock hold and waits for confirmation before asking the warehouse to prepare the shipment." />
<p class="text-center"><small>Figure 4: Orchestration — Fulfillment coordinates the preparation of a shipment.</small></p>

We can use both. Fulfillment can orchestrate a warehouse change and later publish `OrderDispatched` without knowing who reacts to it.

In our example, Fulfillment is responsible for getting the goods to the customer. It's a natural home for the process of finding an alternative warehouse. Inventory still decides whether it can hold a desk and whether a particular hold is valid. Fulfillment decides what to do with the answer.

When Fulfillment learns that Emma's reserved desk is damaged, it starts a `WarehouseChange` process. The process has its own identifier so we can find it again when someone replies. Shortly after we get the hold at 16:40, it might look like this:

```text
Process:       WC-42
Order:         ORD-8472
State:         AwaitingApproval

Current offer: OFF-17
Warehouse:     Warehouse B
Extra cost:    €45
Stock hold:    H-93
Hold expires:  17:10
Cutoff:        16:50
Offer expires: 16:50
```

How did we get there? The process manager picks the cheapest remaining quote that meets the delivery promise and asks Inventory to hold the desk.

```text
on ReservedItemDamaged(orderId):
    processId = startWarehouseChange(orderId)
    findAlternative()

findAlternative():
    quote = cheapestRemainingQuoteMeetingDeliveryPromise(orderId)
    if quote is missing:
        referToCustomerSupport()
        return

    currentAttempt = newAttempt(quote)
    state = AwaitingStockHold
    send HoldStock(processId, currentAttempt.id, orderId, quote.warehouseId)
        to Inventory
```

Fulfillment may be looking for alternative warehouses for hundreds of orders at the same time. When Inventory replies that it has set aside a desk, how do we know which warehouse change to resume?

We include the `processId` in the request and Inventory returns it in the reply. This is known as **message correlation**. The process ID serves as our [Correlation Identifier](https://www.enterpriseintegrationpatterns.com/patterns/messaging/CorrelationIdentifier.html).

But what if we've already given up on that warehouse and tried another one? Both attempts belong to the same process. That's why each request to hold stock gets a new `attemptId`. Inventory returns it too, so we can tell whether the reply belongs to the current attempt.

A stock hold is Inventory's agreement to set aside the desk until a given time. Inventory returns the hold ID, which we'll use to confirm or release it, and the time it expires. Fulfillment combines that information with its quote: the shipping offer expires at the earlier of the hold expiry and the warehouse cutoff. If Inventory can't hold the desk, we try the next option.

```text
on StockHeld(processId, attemptId, holdId, holdExpiresAt):
    require state == AwaitingStockHold
    require attemptId == currentAttempt.id
    currentOffer = shippingOffer(currentAttempt.quote, holdId, holdExpiresAt)

    if now >= currentOffer.expiresAt:
        releaseAndSearchAgain()
    else if currentOffer.extraCost <= allowance:
        requestConfirmation(currentOffer)
    else:
        requestApproval(currentOffer)

requestApproval(offer):
    state = AwaitingApproval
    schedule ApprovalTimedOut(processId, offer.id) at offer.expiresAt
    publish WarehouseApprovalRequested(processId, offer)
```

An application that listens for `WarehouseApprovalRequested` creates a work item and notifies the manager. The event tells it that a decision is needed. When the manager clicks *Approve*, the application sends a separate `ApproveWarehouseChange` command back to Fulfillment. The process ID identifies the warehouse change; the offer ID identifies the specific expense the manager has agreed to. An approval for a €45 offer shouldn't authorize a later €80 offer for the same order.

```text
on ApproveWarehouseChange(processId, offerId):
    require state == AwaitingApproval
    require offerId == currentOffer.id
    require manager can approve currentOffer.extraCost
    if now >= currentOffer.expiresAt:
        releaseAndSearchAgain()
    else:
        requestConfirmation(currentOffer)

requestConfirmation(offer):
    state = AwaitingConfirmation
    send ConfirmHold(processId, offer.id, offer.holdId) to Inventory

on HoldConfirmed(processId, offerId) for currentOffer while AwaitingConfirmation:
    state = AwaitingWarehouse
    send PrepareShipment(processId, currentAttempt.id, orderId,
                         currentOffer.shipmentSlot) to Warehouse

on ShipmentAccepted(processId, attemptId) for currentAttempt while AwaitingWarehouse:
    state = PreparingShipment
```

Notice the extra step between approval and preparing the shipment. A manager can authorize the expense, but only Inventory can tell us whether we still have the desk. Even checking the expiry time just before sending `ConfirmHold` would leave a gap in which the hold could expire. Inventory resolves confirmation and expiry against the same hold and replies with `HoldConfirmed` or `HoldConfirmationRejected`. Similarly, the warehouse decides whether it can still accept the shipment for that truck.

We can now read the coordination rules in one place. Let's look at a few ways an attempt can end:

```text
on ApprovalTimedOut(processId, offerId) for currentOffer while AwaitingApproval:
    releaseAndSearchAgain()

on DeclineWarehouseChange(processId, offerId) for currentOffer while AwaitingApproval:
    releaseAndReferToSupport()

on HoldConfirmationRejected(processId, offerId, reason: expired) for currentOffer
    while AwaitingConfirmation:
    findAlternative()

on ShipmentRejected(processId, attemptId, reason: cutoffPassed) for currentAttempt
    while AwaitingWarehouse:
    releaseAllocationAndSearchAgain()
```

The release operations close any outstanding approval request and wait for Inventory to acknowledge the release before we proceed. Once we've asked Inventory to confirm the hold, a delayed approval timer can no longer interrupt us. We wait for the outcome. Otherwise we might set aside a second desk while the first one is already on its way to the loading bay.

The manager may respond half an hour later. In the meantime, the application may have restarted. We persist the process state, including the current attempt, offer and any outstanding timers. When the decision arrives, we use the `processId` to retrieve the process and the `offerId` to check whether the decision concerns the current offer.

Each time we handle a message, we can persist the process state and outgoing messages in one local transaction using the outbox. The next message might arrive on another machine. There's no need to keep the original request open.

### What happens to work we've already done?

Suppose the manager declines. Inventory has already committed a local transaction setting the desk aside. Fulfillment can't roll that transaction back. It can ask Inventory to `ReleaseHold(holdId)` and wait for confirmation that the desk is no longer held.

Releasing the hold is a **compensating action**. Retrying a message asks a participant to carry out the same operation again. Compensation asks it to perform a new business operation that addresses the effects of an earlier one. If the hold has already expired, Inventory can tell us there's nothing left to release. If we confirmed the hold but missed the truck, we have an allocation to release instead. Once the desk has left the warehouse, we might have to arrange a return.

A sequence of local transactions with compensating actions for failure paths is known as a **saga**. Here we have an orchestrated saga, implemented using a process manager. A saga can also be choreographed, and a process manager can coordinate work that requires no compensation at all.

We can implement message-driven sagas using [NServiceBus](https://docs.particular.net/nservicebus/sagas/) or [MassTransit](https://masstransit.io/documentation/patterns/saga) in .NET and [Axon Framework](https://docs.axoniq.io/axon-framework-reference/4.12/sagas/) in Java. Another option is to write a durable workflow using [Azure Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview). The choice of what to compensate, when to give up looking for another warehouse and who should take over belongs to the business running the process.

## Bringing the work to the people

Suppose we've retired the spreadsheet. One down, 999 to go.

The manager now opens the Fulfillment application every few minutes to check for pending approvals. They do the same in Customer Support for exceptional refunds and in Sales for discounts.

Each application knows when it needs the manager's attention. Why is it the manager's job to keep asking? When Fulfillment requests approval, we can send an email or, with only ten minutes to act, a push notification to the manager's phone:

> **Warehouse change · ORD-8472**
>
> The reserved desk is damaged. Warehouse B is the cheapest option we've found that can still deliver on Wednesday. It costs an extra €45.
>
> **Decision required before 16:50.**<br>
> Review request

Who should receive it: a particular manager or whoever is on duty? If the shift changes while we're waiting, the incoming manager needs to see the request. If the offer expires, the request should disappear from their pending work. A notification gets someone's attention; a work item keeps track of what still needs a decision and who owns it. We've just rediscovered the handover the spreadsheet gave us.

## When we know the goal but not the steps

So far we could describe the process before a particular order entered it. What happens when we don't even know which questions we'll need to ask?

Let's get back to Emma. We missed Tuesday's truck and couldn't find another warehouse that could deliver on Wednesday. It's now Thursday and a representative from Customer Support calls her.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/monday.svg" alt="Emma points to Monday on the calendar and considers the same desk in two different finishes." />

> I'm opening my office on Monday. I need a desk by then. It doesn't have to be the oak one if that's what's holding things up.

We've just learned two things the fulfillment process didn't know. Monday is the deadline that matters to Emma, and she's willing to consider a different product. A failed attempt to deliver a particular desk by Wednesday has become a question about how to get her a suitable desk before Monday.

Perhaps there's a different finish available locally. Perhaps Emma can collect the original model from a nearby store. Perhaps the oak desk is part of a matching set, in which case we'd better ask what she'd be happy to substitute before we change anything.

We could add branches to the process model. If customers frequently ask to collect delayed orders, we probably should model that option. But consider the difference between two activities the representative performs:

- Copying a tracking number from one application to another because the systems don't share it.
- Finding out whether the delivery date, the finish or the ability to collect matters most to Emma.

The first is avoidable work which we delegate to a system. The second can change what a successful outcome means. If Emma can collect a desk on Friday, we might stop looking for a warehouse that can deliver it on Saturday. We couldn't have learned that by checking more warehouses.

### From processes to cases

**Adaptive Case Management** (ACM) gives us a useful way to think about this kind of work. Instead of starting with the next activity in a sequence, we start with a **case**: the situation we're trying to resolve, the information we've gathered, the people involved and the actions available to them.

```text
Case: Late delivery for order ORD-8472
Owner: Customer support
Goal: Agree on a desk Emma can receive before Monday
Known: Original unit damaged; a different finish may be acceptable
Open: Which alternatives can arrive in time? Which would Emma accept?
Commitment: Call Emma back by 16:00 on Friday
Possible actions: Arrange collection, substitute an item, cancel the order
```

[Case Management Model and Notation (CMMN)](https://www.omg.org/spec/CMMN/) lets us describe this kind of work, including activities that a case worker can select as circumstances change. A case can contain well-defined processes. Once Emma chooses a substitute, the procedure for replacing an order line may be fully deterministic.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/case.svg" alt="The case worker can plan a search for a substitute or arrange collection. Agreement with the customer is a milestone, while the promised callback is required." />
<p class="text-center"><small>Figure 5: Part of a case plan for a delayed delivery in CMMN.</small></p>

In Fig. 5 the exclamation mark indicates a required task. The dashed outlines indicate *discretionary tasks*. The representative can add them to the plan as she learns more. There's no arrow telling her to look for a substitute before arranging collection. The rounded capsule represents a *milestone*. We can agree on what constitutes a resolution without prescribing how to arrive at one.

Where should we record Emma's willingness to consider a different finish? Updating the order would be premature. She hasn't chosen one yet. Adding it to her customer profile would suggest a general preference. She might only be willing to compromise because she's opening an office on Monday. It belongs to this case.

The distinction matters at shift change. The next representative needs to know what Emma agreed to, what we've promised her and which actions are outstanding. Even if we haven't found a desk by Friday afternoon, we still owe her a call.

## Processes, cases and business capabilities

How much of the path to an outcome can we specify before the work begins?

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/spectrum.svg" alt="From releasing a hold through rerouting an order to resolving a complaint, discretion increases. Process and case modeling overlap." />
<p class="text-center"><small>Figure 6: How much of the work can we prescribe in advance?</small></p>

Moving to the right, the representative has more discretion over which activity to undertake next. BPMN is useful for describing a sequence of activities and the conditions under which they take place. CMMN lets us describe the choices available as a case evolves. Even at the far right, we might know exactly when to open a case, who's responsible for it and when to escalate it.

### Moving work to the left

Where we place an activity on this spectrum depends in part on how well we understand it. Ask three experienced representatives how they find a substitute and they might all tell us it depends on the order. Sit down with them and go through a few cases, and we might find they all start by looking for the same model in another finish, checking nearby stores and comparing collection dates.

What looked like a judgment call contains a repeatable search that's become part of the team's tribal knowledge. We can automate that search and show the results, leaving the representative free to find out what Emma would accept. We've moved some of the work to the left.

We should also pay attention when people work around a process we've implemented. If representatives keep a separate spreadsheet or go back to chat, what can they do there that our software doesn't let them do? That's a reason to revisit the model with the people doing the work. Domain discovery is part of ongoing product design: as we learn more, we can simplify the process and give people tools that preserve the decisions they need to make.

Another way to look at the problem is to ask what the business needs to be able to do. One of our **business capabilities** is resolving delivery exceptions. To support it, we can give the representative operations for finding equivalent products, comparing delivery options, arranging collection and requesting a replacement. We can model each operation without prescribing the order in which she'll use them.

How much freedom she has to negotiate a resolution tells us very little about the guarantees we need once she acts. A replacement she's promised Emma deserves the same care as an order placed through checkout.

## Where does the workflow belong?

While we're looking through the training material for new representatives, we come across the following instructions for customers who'd rather cancel:

```text
1. Cancel the order.
2. Release the inventory reservation.
3. Consider awarding 100 goodwill points for the inconvenience.
```

The representative gets interrupted after step one. Who releases the stock? Now cancel the same order through the website. Who even knows there's a second step?

If cancelling an order always requires releasing its reservation, model that obligation once. Ordering might publish `OrderCancelled` and Inventory release the corresponding reservation idempotently. If the business considers cancellation incomplete until the release is confirmed, a process manager can track the intervening state. Either arrangement works regardless of how cancellation was initiated.

The goodwill award is different *if* it's an independent gesture at the representative's discretion. A failed award doesn't imply that we should reinstate the order. If we change our terms to guarantee 100 points for every qualifying cancellation, the award becomes another obligation the business must track.

> If the conversation ended now, what would the business still owe the customer?

For each obligation we need to know who's responsible and where we record the outstanding work. For Emma's callback we already have an answer: Customer Support and the case record. Where do we put the code that coordinates a warehouse change?

### Which owns the business decisions?

In our example the people in Fulfillment define a shipping offer, decide how to compare alternatives and set the allowance. We can implement `WarehouseChange` as a process manager in Fulfillment's application layer, persist its state alongside Fulfillment's outbox and let the domain model determine whether an offer requires approval.

Now suppose we have a department that handles delivery exceptions across several fulfillment networks. Its staff negotiate substitutions, make commitments to customers and apply their own compensation policies. To them an *offer* might include a different product and a voucher. To Fulfillment it's a way to ship the same product from another warehouse.

<img src="/images/posts/2026-12-14-ddd-modeling-the-work-between-systems/ownership.svg" alt="A warehouse change belongs to Fulfillment. In a business with a separate Delivery Resolution context, that context coordinates customer offers and delegates shipping to Fulfillment." />
<p class="text-center"><small>Figure 7: Two possible homes for coordinating the work.</small></p>

We've found a change in language and a group of people responsible for a different set of decisions. In DDD those are good reasons to explore a separate **bounded context**, say *Delivery Resolution*. Its process manager might ask Fulfillment for a shipping option and Ordering to replace an order line. Fulfillment would still handle the warehouse change.

Fulfillment and Delivery Resolution can use the same workflow engine. Fulfillment owns the workflow for changing warehouses; Delivery Resolution owns the workflow for negotiating a replacement with the customer. When deciding where a workflow belongs, ask **which bounded context owns the business decisions it implements**.

## Back to the business

We started with a missing desk. Following the work took us to a spreadsheet, an approval policy, a warehouse cutoff and a handover between shifts. We questioned a business rule, modeled a process and saw when it was time to talk to the customer about what she needed.

Whether we're product managers, business analysts or software engineers, we should all take part in that discovery. Some of the most useful things we learned came from sitting with the people doing the work and asking them to show us how they do it.

On Friday morning the next representative reads the notes from Thursday's call. There's a white desk of the same model at a nearby store. She calls Emma well before 16:00 and Emma agrees to collect it that afternoon. By the time her office opens on Monday, Emma has somewhere to put her laptop.

Remember the approval button we were about to build? Had we shown Emma the white desk on Tuesday, she might have chosen it before we'd even asked a manager to spend another €45. We can try this with the next few customers over the phone before we build anything.

How do we help a representative explore the available options across several systems? And when a business process needs a decision from someone, how do we bring the work to them? In the next article we'll explore an architecture that supports both and see where an AI agent can help.

## Further reading

- [EventStorming](https://www.eventstorming.com/) by Alberto Brandolini
- [Business Process Model and Notation (BPMN)](https://www.omg.org/spec/BPMN/) by the Object Management Group
- [Enterprise Integration Patterns: Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) by Gregor Hohpe and Bobby Woolf
- [Saga](https://microservices.io/patterns/data/saga.html) by Chris Richardson
- [*Mastering the Unpredictable*](https://social-biz.org/books/) by Keith D. Swenson et al.
- [Case Management Model and Notation (CMMN)](https://www.omg.org/spec/CMMN/) by the Object Management Group
- [*Practical Process Automation*](https://processautomationbook.com/) by Bernd Ruecker
