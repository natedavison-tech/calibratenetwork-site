# The Calibrate Operating Model

Web page: https://calibratenetwork.com/operations-lab/operating-model/

Illustrative operating model — not live customer data. It is an educational framework: questions to ask and controls to consider. It contains no performance data.

## Stages

### Inbound

Stock arrives, is checked against what was expected, and becomes sellable. Everything downstream inherits the accuracy of this step.

**Always worth asking**

- Does the warehouse know what is arriving, and when, before the truck does?
- How quickly does received stock become available to sell, and who is told when a receipt does not match the paperwork?

### Inventory

Where stock lives, how often it is counted, and which channel is allowed to promise it. This is where trust in the numbers is won or lost.

**Always worth asking**

- How often is stock counted, and what happens when the count and the system disagree?
- Can you see on-hand, available and committed quantities separately?

### Fulfillment

Orders are picked, checked and packed to the standard each channel expects. Most customer-facing errors are created or caught here.

**Always worth asking**

- Where is an order checked before the box is sealed?
- Are pack-out standards written down with photos, or carried in the heads of experienced staff?

### Dispatch

Carrier and service are chosen, paperwork is completed and the order leaves the building inside the promised window.

**Always worth asking**

- What are the daily cut-offs, and what happens to an order that misses one?
- Who decides the carrier and service level: a rule, a person, or the customer?

### Returns

Product comes back, is inspected and is either returned to stock, reworked or written off. Handled well, it protects margin and tells you why customers send things back.

**Always worth asking**

- How long does a returned unit sit before someone decides what to do with it?
- Are return reasons recorded in a way your product and customer teams can use?

### Visibility & exception management

Reporting tells you what happened. Exception management decides what happens next: who notices a problem, who is told, and who owns the fix. It only works if it spans every stage.

**Always worth asking**

- When something goes wrong at 4pm on a Friday, who finds out first: you or your customer?
- For each recurring report, who reads it and what decision does it drive?

## What each kind of complexity adds

### Multiple channels

- **Inventory.** Question: Does every channel sell from one shared pool, or do some need protected stock? Control: Allocation rules and safety buffers per channel, agreed in writing, so a marketplace surge cannot strand a retail purchase order.
- **Fulfillment.** Question: Which channels carry their own packaging, labeling or insert rules? Control: Pack instructions attached to the order type, so the standard travels with the order instead of living in someone’s memory.
- **Dispatch.** Question: Do your channels have different cut-offs, carriers or delivery promises? Control: One daily schedule that sequences work by the strictest promise first.
- **Visibility & exception management.** Question: If the storefront, the marketplace and the warehouse disagree about stock, which one is right? Control: A single agreed source of truth for orders and inventory, so a discrepancy surfaces as one issue rather than three conflicting reports.

**Tradeoff:** A shared pool maximizes availability; reserved stock protects commitments. Most operations need a deliberate mix, plus a rule for who decides when the two collide.

### SKU complexity

- **Inbound.** Question: How are variants, kits and new items identified on arrival: barcode, carton label, or tribal knowledge? Control: Item set-up and barcode verification before the first receipt, not after the first mis-pick.
- **Inventory.** Question: Which items look alike, expire, or need to be tracked by lot? Control: Slotting that separates look-alike variants, and cycle counts weighted toward the items that move fastest and the ones that hurt most when wrong.
- **Fulfillment.** Question: Where do mis-picks come from today: similar variants, bundles, or substitutions? Control: Scan verification at pick or pack for high-risk items, with bundle and kit definitions documented.
- **Visibility & exception management.** Question: Could one troubled product family be hiding inside a healthy overall accuracy figure? Control: Accuracy reviewed by SKU family as well as in total, so the average cannot mask the exception.

**Tradeoff:** More checks cost seconds per order; fewer checks cost reships and trust. Put the checks where an error is expensive, not everywhere.

### Demand spikes

- **Inbound.** Question: How far ahead do you know about a launch or promotion, and does the warehouse hear at the same time as marketing? Control: A shared calendar of launches, promotions and inbound purchase orders, reviewed on a set rhythm.
- **Inventory.** Question: Is the stock for the event physically pick-ready, or still sitting in reserve storage? Control: Pre-positioning and replenishment triggers for the forecast top sellers before the event starts.
- **Fulfillment.** Question: What is the labor and pack-station plan for a day that runs at several times normal volume? Control: Pre-kitting, simplified pack-outs and an agreed staffing plan, plus a rule for what gets priority if volume beats the plan.
- **Dispatch.** Question: Do carrier pickups and cut-offs flex with volume, or stay fixed? Control: Additional pickups arranged in advance, and a customer-facing shipping promise that matches what the dock can do.
- **Visibility & exception management.** Question: During the event, who is watching the backlog and who has authority to make the call? Control: A during-event rhythm: what has shipped, what is behind, and one named owner for decisions.

**Tradeoff:** Holding capacity for a spike that never comes costs money; not holding it can cost the launch. Sharing forecasts early, even rough ones, is the cheapest insurance available.

### Returns

- **Inbound.** Question: Do returns and new receipts compete for the same dock space and the same people? Control: A separate flow or scheduled windows, so a returns backlog cannot stall receiving in peak.
- **Inventory.** Question: When does a returned unit become sellable again, and in which channel? Control: Returned stock held in a distinct status until inspected, so it cannot be promised to a customer early.
- **Returns.** Question: What are the disposition rules (restock, rework, quarantine, dispose) and who decides the edge cases? Control: Written grading standards with examples, and a target time from receipt to decision.
- **Visibility & exception management.** Question: Who outside the warehouse sees why product is coming back? Control: Return reasons fed back to product and customer teams. Returns data is often the most useful report a warehouse produces.

**Tradeoff:** Fast refunds please customers; careful inspection protects margin and stock accuracy. Decide which returns earn which treatment.

### Retailer requirements

- **Inbound.** Question: Does product arrive case-packed and labeled to retailer specification, or is that work done in the warehouse? Control: A deliberate decision about where retail prep happens, with the time and cost of each option stated plainly.
- **Inventory.** Question: Is stock for open purchase orders protected from direct-to-consumer demand? Control: Inventory reserved against confirmed purchase orders until they ship.
- **Fulfillment.** Question: Which retailers do you ship to, and which routing-guide, label and carton rules apply to each? Control: Each trading partner’s requirements translated into pack and label instructions, checked before cartons are closed.
- **Dispatch.** Question: Who books the appointment or routing request, and what are the ship windows? Control: Ship windows tracked per purchase order, with shipping documents prepared and checked before hand-off.
- **Visibility & exception management.** Question: When a chargeback arrives, does anyone trace it to its cause? Control: Compliance issues logged against root cause and reviewed, so the same deduction is not paid twice.

**Tradeoff:** Retail orders are fewer but far less forgiving. Capacity reserved for compliance work is capacity not spent on consumer orders, so the week has to be planned with both in view.

### Custom handling

- **Inbound.** Question: Do packaging, inserts and gift components arrive on time, and are they counted as inventory? Control: Packaging and inserts treated as tracked items with reorder points, not as supplies that run out mid-run.
- **Fulfillment.** Question: What exactly is “custom” here: kitting, a branded unboxing, inserts, subscription builds? Control: Work instructions with photos and a first-piece check before each run, and every build timed so it can be scheduled and priced realistically.
- **Dispatch.** Question: Does the custom pack-out change the dimensions or weight of the parcel? Control: Packed dimensions and weights confirmed before launch, so carrier cost and service level are known in advance.
- **Visibility & exception management.** Question: For a special project, who signs off the sample and the quantity? Control: Each project scoped with quantity, deadline and a named approver before work begins.

**Tradeoff:** Every special touch adds labor and a new way to be wrong. The best custom programs are specific, documented and few.
