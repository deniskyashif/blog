---
title: "Modeling the Work Between Systems"
date: 2026-12-12T14:00:00+03:00
draft: false
summary: "An exercise in domain discovery: what a spreadsheet, a shipping quote and a missing desk can teach us about the work between bounded contexts."
tags: ["domain-driven-design", "software-architecture", "business-processes", "enterprise-integration", "product-development"]
---

In [Modeling Facts and Reactions with Domain Events](/2026/07/25/modeling-facts-and-reactions-with-domain-events/), we saw how a model records a business fact and lets each interested party decide how to react. In [Crossing Boundaries with Integration Events](/2026/08/29/crossing-boundaries-with-integration-events/), we followed one such fact from Ordering to Fulfillment and looked at what it takes to deliver it reliably.

In both articles we looked at the system **from the inside out**. We started with a domain model, explored how different parts of it interact and gradually expanded our view to include other bounded contexts.

This time, let's work **from the outside in**. We'll use a single customer's order as an exercise in **domain discovery**. What is the business trying to accomplish? How do people and software work together to get there? How much of that work would we recognize in our domain model?

Let's extend the example from the previous article a little. Ordering takes the customer's order and Fulfillment arranges for the goods to be shipped. Fulfillment asks Inventory to reserve the items and, once they're reserved, instructs the warehouse staff through their warehouse management system.

<img id="fig1" src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/dispatch.svg" alt="Ordering hands the order to Fulfillment, which reserves stock with Inventory, requests shipment and reports dispatch to Ordering." />
<p class="text-center"><small>Figure 1: From taking an order to dispatching it.</small></p>

It's Tuesday. We've promised to deliver an oak desk to Emma on Wednesday. She's just received a message saying there's a problem with her order and calls to find out what's happened. We can tell her that Fulfillment received the order, Inventory reserved a desk and the warehouse reported that the last one on the shelf was damaged.

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/emma.svg" alt="Emma calls from her empty office with a laptop balanced on her knees." />

She has a reasonable follow-up question:

> So who's getting me another desk?

We can account for every message we've exchanged so far and still have trouble answering Emma's question. **A business process exists whether we've modeled it in software or not.** If our systems don't coordinate the work, the people using them will often find a way to do it themselves.

## How does the business actually work?

Let's ask someone from Customer Support what happens when a reserved item turns out to be damaged.

> We find another warehouse that can ship it.

That sounds straightforward enough. We ask the representative to show us how she'd do it for Emma's order. She looks up the date we promised Emma, finds another warehouse with a desk in stock and checks when the next truck leaves. She can get the desk there on time, but it'll cost us an extra €45.

She asks the warehouse to set the desk aside, copies the order number and shipping quote into an Excel spreadsheet and posts a link in a group chat. We ask what she's waiting for.

> Anything over €20 needs an approval from a manager.

Why does she keep refreshing the warehouse application?

> They'll only hold it for 30 minutes. Sometimes I get the thumbs-up and the desk is already gone.

And the spreadsheet? Couldn't she just post the quote in the chat?

> My shift ends in ten minutes. How would the next person know which orders we're still waiting on?

Let's get the warehouse staff, representatives and managers together and walk through a few orders, including one where the approval came too late. In a large organization it's quite common for each department to know its part of a process without anyone having the complete picture. Some of the rules are in the training material. Others are part of the company's *tribal knowledge*.

We can use [EventStorming](https://www.eventstorming.com/) to put what happened on a timeline. Let's ask the manager to mark when they approved the expense and the representative to mark when she learned about it. We might find *Hold expired* right between the two.

## When people become the integration layer

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/integration.svg" alt="A support representative moves information between applications as the clock ticks." />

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

But suppose the date the representative reads is the warehouse's earliest dispatch date. The date she enters is the day we're promising delivery to the customer. How does she get from one to the other? Does the carrier deliver on Saturdays? Does it depend on the postcode?

Suppose we'd been given a requirement to synchronize the two dates. We could have implemented it perfectly and started making promises to customers that we couldn't keep.

In Domain-Driven Design we develop a **ubiquitous language** with the domain experts. One way to tell if we've succeeded is to look at the code. If the warehouse can `dispatchOn(Friday)`, what do we need to know before we can `promiseDeliveryBy(Saturday)`? Calling both dates `shippingDate` would hide the very distinction we've just discovered.

## Should we automate this process?

We could give the manager an approval button and have the software do the bookkeeping. Before we do, let's find out why the threshold is €20. When did we last change it? How often does a manager decline? What does it cost us to miss a delivery while we wait?

Suppose we go through last month's requests and find that managers approved almost every expense below €50. Let's start with the few they declined. Was there something about those orders that the amount alone doesn't tell us? It turns out the manager had found a cheaper warehouse that could meet the same deadline. Why wait for a manager to compare the alternatives?

Questioning the process is an essential part of domain modeling. Let's sit down with the representatives, managers, product team and engineers and try a different approach. Given the same orders, what would have happened if we'd shown the representative the cheapest option that met the delivery promise *before* she put anything on hold? How many customers would have received their orders on time?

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

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/approval.svg" alt="A viable offer above €20 needs a manager's decision. A timeout releases the hold and restarts the search. A rejection releases it and refers the order to Support. If no offer remains, Support takes over." />
<p class="text-center"><small>Figure 2: Changing warehouses, from Fulfillment's point of view.</small></p>

In [Business Process Model and Notation (BPMN)](https://www.omg.org/spec/BPMN/) the diamonds in Fig. 2 represent choices. The little clock attached to the manager's task is an *interrupting boundary timer*. If the offer expires while we're waiting, we withdraw the request, release the hold and look for another viable offer. If no warehouse can meet the deadline, we refer the order to Customer Support.

The last step of booking the shipment is a subprocess we'll look at shortly. A new representative can already see why a manager's approval at 17:05 won't help. Until we spoke to the warehouse staff, we didn't know that either.

We can execute a suitable BPMN model in a workflow engine or implement the process in code. Either way, we don't have to predict the manager's decision. We know **when** to ask, **whom** to ask and **what each answer means**.

## Who decides what happens next?

Let's go back to [Fig. 1](#fig1). Once the warehouse dispatches the order, Fulfillment publishes `OrderDispatched` and Ordering updates the order.

If we want to notify the customer when the order ships, we can introduce another consumer of `OrderDispatched`. Nobody preparing the shipment needs to know about it. When participants coordinate by reacting independently to events, we call it **choreography**.

We could distribute the rules for finding another warehouse among the participants too. Try answering a few questions about a particular order, though. Are we still looking for stock or waiting for a manager? Which offer did the manager approve? What happens if the approval reaches us after the hold expires?

The outbox and inbox from the previous article help us deliver and process each message reliably. Every message could arrive exactly as intended and we'd still need to decide what to do about a late approval.

**Delivery is not coordination.**

### Give the process an owner

A [Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) remembers how far a particular process has progressed and uses that information to decide what to do next. When a participant directs the work this way, we call it **orchestration**.

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/coordination.svg" alt="With choreography, Ordering and Notifications react independently to dispatch. With orchestration, Fulfillment waits for Inventory's confirmation before asking the warehouse to prepare the shipment." />
<p class="text-center"><small>Figure 3: Two ways of coordinating work within the same system.</small></p>

We can use both. Fulfillment can orchestrate a warehouse change and later publish `OrderDispatched` without knowing who reacts to it.

In our example, Fulfillment is responsible for getting the goods to the customer. It's a natural home for the process of finding an alternative warehouse. Inventory still decides whether it can hold a desk and whether a particular hold is valid. Fulfillment decides what to do with the answer.

Let's follow one attempt. `findAlternative()` compares shipping options, asks Inventory to hold the stock for the cheapest viable one and refers the order to Support if we run out of options. When Inventory responds, Fulfillment combines the hold with the shipping quote to produce an offer. Here's how we handle it:

```text
on ReservedItemDamaged(orderId):
    findAlternative()

on StockHeld(hold) for currentAttempt:
    offer = shippingOffer(currentAttempt.quote, hold)
    currentOffer = offer
    if now >= offer.expiresAt:
        releaseAndSearchAgain()
    else if offer.extraCost <= allowance:
        requestConfirmation(offer)
    else:
        state = AwaitingApproval
        schedule ApprovalTimedOut(offer.id) at offer.expiresAt
        publish WarehouseApprovalRequested(processId, offer)

on ApproveWarehouseChange(offerId):
    require state == AwaitingApproval
    require offerId == currentOffer.id
    require manager can approve currentOffer.extraCost
    if now >= currentOffer.expiresAt:
        releaseAndSearchAgain()
    else:
        requestConfirmation(currentOffer)

requestConfirmation(offer):
    state = AwaitingConfirmation
    send ConfirmHold(offer.holdId) to Inventory

on HoldConfirmed for currentOffer while AwaitingConfirmation:
    state = AwaitingWarehouse
    send PrepareShipment(orderId, currentOffer.shipmentSlot) to Warehouse

on ShipmentAccepted for currentAttempt while AwaitingWarehouse:
    state = PreparingShipment
```

Notice the extra step between approval and preparing the shipment. A manager can authorize the expense, but only Inventory can tell us whether we still have the desk. Even checking the expiry time just before sending `ConfirmHold` would leave a gap in which the hold could expire. Inventory resolves confirmation and expiry against the same hold and replies with `HoldConfirmed` or `HoldConfirmationRejected`. Similarly, the warehouse decides whether it can still accept the shipment for that truck.

We can now read the coordination rules in one place. Let's look at a few ways an attempt can end:

```text
on ApprovalTimedOut for currentOffer while AwaitingApproval:
    releaseAndSearchAgain()

on ApprovalDeclined for currentOffer while AwaitingApproval:
    releaseAndReferToSupport()

on HoldConfirmationRejected(reason: expired) for currentOffer
    while AwaitingConfirmation:
    findAlternative()

on ShipmentRejected(reason: cutoffPassed) for currentAttempt
    while AwaitingWarehouse:
    releaseAllocationAndSearchAgain()
```

The release operations close any outstanding approval request and wait for Inventory to acknowledge the release before we proceed. Once we've asked Inventory to confirm the hold, a delayed approval timer can no longer interrupt us. We wait for the outcome. Otherwise we might set aside a second desk while the first one is already on its way to the loading bay.

The manager may respond half an hour later, long after the application has restarted. We persist the process state, the current offer and any outstanding timers. A process identifier lets us find the right instance. We correlate each search result with the attempt that requested it and each approval with a particular offer. Yesterday's approval for €45 shouldn't authorize today's €80 offer for the same order.

Each time we handle a message, we can persist the process state and outgoing messages in one local transaction using the outbox. The next message might arrive on another machine half an hour later. There's no need to keep the original request open.

### What happens to work we've already done?

Suppose the manager declines. Inventory has already committed a local transaction setting the desk aside. Fulfillment can't roll that transaction back. It can ask Inventory to `ReleaseHold(holdId)` and wait for confirmation that the desk is no longer held.

Releasing the hold is a **compensating action**. Retrying a message asks a participant to carry out the same operation again. Compensation asks it to perform a new business operation that addresses the effects of an earlier one. If the hold has already expired, Inventory can tell us there's nothing left to release. If we confirmed the hold but missed the truck, we have an allocation to release instead. Once the desk has left the warehouse, we might have to arrange a return.

A sequence of local transactions with compensating actions for failure paths is known as a **saga**. Here we have an orchestrated saga, implemented using a process manager. A saga can also be choreographed, and a process manager can coordinate work that requires no compensation at all.

We can implement message-driven sagas using [NServiceBus](https://docs.particular.net/nservicebus/sagas/) or [MassTransit](https://masstransit.io/documentation/patterns/saga) in .NET and [Axon Framework](https://docs.axoniq.io/axon-framework-reference/4.12/sagas/) in Java. Another option is to write a durable workflow using [Azure Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview) or [Temporal's Java SDK](https://docs.temporal.io/develop/java). The choice of what to compensate, when to give up looking for another warehouse and who should take over belongs to the business running the process.

## Whose job is it to find the work?

Suppose we've managed to retire the spreadsheet. Interestingly enough, we've also made the manager's job a little more difficult.

The manager now opens the Fulfillment application every few minutes to check for pending approvals. We ask what else they do during the day. It turns out they visit Customer Support to review exceptional refunds and Sales to approve discounts, much for the same reason.

Each team has built a perfectly good screen for pending decisions. We've made the manager responsible for bringing the work back together.

Each application knows precisely when it needs the manager's attention. Why is it the manager's job to keep asking?

Let's reverse the interaction. **When a process needs someone's attention, bring the work to them.** What would a manager need to see to make a decision? The extra €45 alone tells them very little. Which delivery promise are we trying to keep? What alternatives did we consider? How long is the offer good for?

Then we ask who should receive the request. When the representative says *my manager*, does she mean a particular person or whoever is on duty? If the shift changes halfway through the 30 minutes, who can take over? If the hold expires, how will they know they can stop working on it?

We've just rediscovered the handover the spreadsheet gave us. This time we can make it an explicit part of the product.

## When we know the goal but not the steps

So far we could describe the process before a particular order entered it. What happens when we don't even know which questions we'll need to ask?

Let's get back to Emma. We missed Tuesday's truck and couldn't find another warehouse that could deliver on Wednesday. It's now Thursday and a representative from Customer Support calls her.

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/monday.svg" alt="Emma points to Monday on the calendar and considers the same desk in two different finishes." />

> I'm opening my office on Monday. I need a desk by then. It doesn't have to be the oak one if that's what's holding things up.

We've just learned two things the fulfillment process didn't know. Monday is the deadline that matters to Emma, and she's willing to consider a different product. A failed attempt to deliver a particular desk by Wednesday has become a question about how to get her a suitable desk before Monday.

Perhaps there's a different finish available locally. Perhaps Emma can collect the original model from a nearby store. Perhaps the oak desk is part of a matching set, in which case we'd better ask what she'd be happy to substitute before we change anything.

We could add branches to the process model. If customers frequently ask to collect delayed orders, we probably should model that option. But consider the difference between two activities the representative performs:

- Copying a tracking number from one application to another because the systems don't share it.
- Finding out whether the delivery date, the finish or the ability to collect matters most to Emma.

The first is avoidable work. The second can change what a successful outcome means. If Emma can collect a desk on Friday, we might stop looking for a warehouse that can deliver it on Saturday. We couldn't have learned that by checking more warehouses.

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

[Case Management Model and Notation (CMMN)](https://www.omg.org/spec/CMMN/) lets us describe this kind of work, including activities that a case worker can select as circumstances change. A case can contain well-defined processes. Once Emma chooses a substitute, the procedure for replacing an order line may be entirely predictable.

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/case.svg" alt="The case worker can plan a search for a substitute or arrange collection. Agreement with the customer is a milestone, while the promised callback is required." />
<p class="text-center"><small>Figure 4: Part of a case plan for a delayed delivery in CMMN.</small></p>

In Fig. 4 the exclamation mark indicates a required task. The dashed outlines indicate *discretionary tasks*. The representative can add them to the plan as she learns more. There's no arrow telling her to look for a substitute before arranging collection. The rounded capsule represents a *milestone*. We can agree on what constitutes a resolution without prescribing how to arrive at one.

Where should we record Emma's willingness to consider a different finish? Updating the order would be premature. She hasn't chosen one yet. Adding it to her customer profile would suggest a general preference. She might only be willing to compromise because she's opening an office on Monday. It belongs to this case.

The distinction matters at shift change. The next representative needs to know what Emma agreed to, what we've promised her and which actions are outstanding. Even if we haven't found a desk by Friday afternoon, we still owe her a call.

## Processes, cases and business capabilities

How much of the path to an outcome can we specify before the work begins?

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/spectrum.svg" alt="From releasing a hold through rerouting an order to resolving a complaint, discretion increases. Process and case modeling overlap." />
<p class="text-center"><small>Figure 5: How much of the work can we prescribe in advance?</small></p>

Moving to the right, the representative has more discretion over which activity to undertake next. BPMN is useful for describing a sequence of activities and the conditions under which they take place. CMMN lets us describe the choices available as a case evolves. Even at the far right, we might know exactly when to open a case, who's responsible for it and when to escalate it.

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

### Who owns the model?

In our example the people in Fulfillment define a shipping offer, decide how to compare alternatives and set the allowance. We can implement `WarehouseChange` as a process manager in Fulfillment's application layer, persist its state alongside Fulfillment's outbox and let the domain model determine whether an offer requires approval.

Now suppose we have a department that handles delivery exceptions across several fulfillment networks. Its staff negotiate substitutions, make commitments to customers and apply their own compensation policies. To them an *offer* might include a different product and a voucher. To Fulfillment it's a way to ship the same product from another warehouse.

<img src="/images/posts/2026-12-12-ddd-modeling-the-work-between-systems/ownership.svg" alt="A warehouse change belongs to Fulfillment. In a business with a separate Delivery Resolution context, that context coordinates customer offers and delegates shipping to Fulfillment." />
<p class="text-center"><small>Figure 6: Two possible homes for coordinating the work.</small></p>

We've found a change in language and a group of people responsible for a different set of decisions. In DDD those are good reasons to explore a separate **bounded context**, say *Delivery Resolution*. Its process manager might ask Fulfillment for a shipping option and Ordering to replace an order line. Fulfillment would still handle the warehouse change.

A process manager is a way of implementing the coordination. A bounded context tells us where a particular model applies. Both teams could run their processes on the same workflow engine and still own different models.

## Back to the business

On Friday morning the next representative reads the notes from Thursday's call. There's a white desk of the same model at a nearby store. She calls Emma well before 16:00 and Emma agrees to collect it that afternoon. We reserve the desk, replace the original order line and send her the collection details. By the time the office opens on Monday, Emma has somewhere to put her laptop.

Let's visit Customer Support again a few weeks later. We notice that representatives keep comparing the earliest delivery of the original product with the earliest collection of a substitute. They call the result a *replacement offer*. What makes an offer good enough to put in front of a customer? How long can we stand behind it?

Can we make several offers for the same order? If Emma accepts one, what happens to the reservations behind the others? A *replacement offer* might deserve a place in our model and a lifetime of its own. Let's take a few examples back to the representatives and find out.

Remember the approval button we were about to build? Had we shown Emma the white desk on Tuesday, she might have chosen it before we'd even asked a manager to spend another €45. We can try this with the next few customers over the phone before we build anything.

That's the value of treating process modeling as an exercise in **domain discovery**. A story about a single order gave us enough to question a policy, distinguish a stock hold from a shipping offer and discover a product feature with the people who'll use it.

We started by asking who was getting Emma another desk. Following the work took us to a spreadsheet, a shipping policy, a handover between shifts and a promise to call her back. Looking only at the messages exchanged between Ordering, Inventory and Fulfillment, we could easily have missed all four.

There's still a practical question. For the less common cases, how do we help a representative put those capabilities together as she discovers what matters to the customer? And when a process needs a decision from her, how do we bring that work to her? In the next article we'll explore an architecture that supports both directions of interaction and see where an AI agent can help.

## Further reading

- [EventStorming](https://www.eventstorming.com/) by Alberto Brandolini
- [Business Process Model and Notation (BPMN)](https://www.omg.org/spec/BPMN/) by the Object Management Group
- [Enterprise Integration Patterns: Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) by Gregor Hohpe and Bobby Woolf
- [Saga](https://microservices.io/patterns/data/saga.html) by Chris Richardson
- [*Mastering the Unpredictable*](https://social-biz.org/books/) by Keith D. Swenson et al.
- [Case Management Model and Notation (CMMN)](https://www.omg.org/spec/CMMN/) by the Object Management Group
- [*Practical Process Automation*](https://processautomationbook.com/) by Bernd Ruecker
