# Work Order Lifecycle

Fifteen stages, intake to review. At each: the tool, the timing rule, and the way it goes wrong.

```
INTAKE → TRIAGE → TENANT TROUBLESHOOT → VENDOR SELECT → QUOTE → OWNER APPROVAL
   → ASSIGN → SCHEDULE → CHASE → WORK DONE → INVOICE→BILL → PAY → CLOSE
   → SURVEY → GOOGLE REVIEW
```

**The two hard clocks:** assign within **2 days**, complete within **10 days**.
Both are **GOAL, not SLA** — *"there is no real SLA, these are goals."* Ten days is the
minimum bar, not the target. Non-urgent items are genuinely fine at 4–6 weeks.

---

## 1. Intake
**Tool:** AppFolio tenant portal → lands as **New** unless flagged emergency.
**Timing:** the automation checks new work orders every **15 minutes**.

The automation texts the tenant for clarifying details, sends troubleshooting steps, and may pre-select a vendor by capacity, performance and capability.

**Failure modes**
- The automation **stops when Nick's tokens run out** — a silent intake gap. Nobody can enumerate which tenant requests were dropped, and those tenants believe they reported the problem.
- The vendor field **auto-populates with the management company** until someone is entered.
- Description quality is inconsistent. The standard is **who, what, where, when, why**.

## 2. Triage
**Tool:** AppFolio + the knowledge base, in order: Handling Rules → By Property → Who To Send → Do Not Use.
**Timing:** same day or next business day. Hard clock: assign within 2 days.

**This is not round-robin.** Read the request, work out what is actually wrong, then pick on location, skill and speed.

**Failure modes**
- Sending a $95/hr handyman to diagnose something that then needs a plumber — you pay twice.
- Sending a big vendor first: Diversified charges **$145 just to look**.

## 3. Tenant troubleshoot
**Tool:** AppFolio SMS (automation), then you by text.
**Timing:** before any dispatch. Resolves about **5 in 10**.

Scripts are in [`../scripts-templates/tenant.md`](../scripts-templates/tenant.md). Chase the tenant for an answer before assigning anybody — **a silent tenant is not a reason to dispatch**.

**Carve-outs**
- Never push a task that could create a hazard.
- Don't push if the tenant pushes back.
- ⛔ **Never tell a tenant at 4200 or 4204 Lake Breeze, or 6541, to check the breaker.** The panel is in a locked maintenance room. The automation issues that instruction anyway — it is wrong at those three buildings.

## 4. Vendor selection
**Tool order:** By Property → Who To Send → **Do Not Use (overrides both)**.
Full tables: [`04-vendor-routing.md`](04-vendor-routing.md).

**Never assign cold.** Ask availability first. If you assign to Jamey and he declines, you start over and lose the days.

| Rule | Detail |
|---|---|
| Handyman looks before a big vendor | *"We don't want to send big vendors until we get our handyman to look at it."* Big vendors always charge a trip charge; handymen mostly do not. |
| Send the specialist when the symptom is obvious | Don't pay a handyman to diagnose a clog. |
| Josh gets 2–3 orders, **one item each** | A 5–6 item work order and he gets lost and does it wrong. |
| New handymen get 1–2 jobs max | Then assess. |
| Spread load off Jamey | He is on ~31% of all work orders. |
| Vendor must exist in AppFolio | And be on **all three sheets** — discount agreement, vendor directory, and vendor capacity if a handy person — or the automation cannot see them. |

## 5. Quote
**Who:** you — explicitly the new part of the role.
**Rule:** two to three quotes on anything sizeable.

**Failure mode:** ballparking without seeing the job. On the window job, Jamey quoted ~$1,000, the glass alone came to $1,200, and he handed the job back. J & A came in at ~$1,600 — while the owner had already been told $1,200. Get a **measured** quote for glass, not a photo ballpark.

## 6. Owner approval
**Threshold: $500.**
⚠ Recorded as **PROPOSAL** in the main rules table (*"I think we need to start doing it. Like maybe on just things that are five hundred dollars or more"*) but as settled **POLICY** by Troy on 13 Aug (*"we always have to get the owner's approval before we do anything over five hundred dollars"*). **Treat $500 as the line.**

**Framing:** protect the asset and its resale value — never "spending their money."
⛔ **Blocked on day one:** there is no owner contact directory. See [`00-START-HERE.md`](../00-START-HERE.md).

## 7. Assign
**Tool:** AppFolio. Maintenance notes print on the vendor-facing work order and carry the access code — **vendors get a code, never a key**.

⚠ The staff master code is **1983**; tenants get a separate user code. Which code a vendor actually reads is **never stated in the source — check**. Codes are changed at turnover only. See the risk register.

**Prerequisite for turns:** Krystina's inspection notes must be in first.

## 8. Schedule
**Timing:** vendor should hit Schedule within 2 days of assignment; complete within 10 days.

**REALITY: ~90% of vendors never touch the scheduling field.** A work order sitting in Assigned past its date usually means **nobody updated the record**, not that nobody went.

A passed appointment date is an audit HIGH flag. The fix is a call to confirm, then re-date or move to Work Done.

## 9. Chase
**Tool: Google Voice text.** Not AppFolio — the 218 number reads as spam. Not a call — *"texting works nine out of ten times. Calling works one out of ten times."*

Reserve calls for what the audit specifically wants called: passed appointment dates, anything 60+ days, and every safety item.

| | |
|---|---|
| Weekly | A note or action on **every** open work order |
| Invoice grace | ~1 week before chasing. *"That's what they're used to."* The new pace is new to all of them. |
| Automated chaser | Twice a week, per-vendor toggle. **Currently off for Jamey Block** — he gets cranky. |
| Etiquette | Ask Troy before chasing anything he started. |

**Failure mode:** a dated note clears the URGENT flag but **not** the aging flag. Aging only clears when the work order *leaves* Assigned/Scheduled.

## 10. Work Done
**Tool:** AppFolio — vendor hits Work Done and uploads the invoice, ideally from the driveway before leaving.

**REALITY:** only ~10% do it. Andrew Crown does the work and leaves the order untouched. **Josh will not use AppFolio at all** — he emails invoices and you record them back in manually.

## 11. Invoice → Bill
**New reality:** Work Done + an attached invoice now **auto-creates and auto-approves** the bill. Your job flipped from entry to **review**. Troy: *"you gotta kinda double check these, check the prices."* Benchmarks: [`../reference/price-benchmarks.md`](../reference/price-benchmarks.md).

| Case | Handling |
|---|---|
| **Supply receipts** (Lowe's, Home Depot) | **Recorded, not paid** — the company card already paid. Smart Bill Entry → property/unit from the PO number on the invoice (PO "3950 101" = property 3950, unit 101) → description "turn supplies" → mark already paid by credit card. This is how the owner gets billed back. |
| **Multi-property invoice** | One line per address, never one lump. **Do not pick the association ledger by mistake.** |
| **Discounts** | 10/15/20% applies automatically in AppFolio to labour and materials. **Except Abra Kadabra, Dynasty and Total HVAC** — those are quarterly rebates AppFolio will not net off. |
| **Not yours** | Leasing fees, new-lease charges, unfamiliar owner names → Nick. |

⛔ **Bill approval is blocked for a Philippines-based approver.** AppFolio requires a US-based approver; raised with support 11 Aug, unresolved. **Do not work around the identity check.** This is the largest flag category — get a decision.

## 12. Pay
**Timing:** ⚠ **twice weekly** (Nick's instruction) vs **Fridays only** (Troy's inherited habit). These are not the same rhythm — pick one and tell Nick which.

Skim every bill for reasonableness before releasing. The owner gets a copy of every vendor invoice.

**Money hold:** if a payment drives a property deep negative, **Slack Nick the property and the balance and hold**. 5402 Ramsey hit **−$9,387.50** after an $8,945 furnace and AC.

**Check memo:** the automation stopped filling it and vendors now ring asking what they were paid for. Fix: Reports → Vendor Ledger custom report → filter by vendor and ~a month of dates → match on bill date → write the property address in.

## 13. Close
| Action | Composite gain |
|---|---|
| Make one work order flag-free | **+0.61** |
| Post a dated note | +0.29 |
| Close / cancel | +0.11 only |

⚠ The follow-up sheet's tier headers say **+0.90** per full clear while its methodology header says **+0.61**. Unreconciled — ask Nick which is operative.

**Partial clears score ZERO.** Finish one work order completely before starting the next.
**Strategy:** fix the flags, then close it anyway — a closed work order cannot re-flag next week.

**⛔ Do not close a work order whose underlying problem is unresolved.**
Worked example — **WO 1347-1**: the fridge did not fit the stall and is sitting on the counter; Josh wants it open until the cabinet is replaced. That needs a decision on the cabinet, not a status move. Post a dated note instead.

This matters beyond one work order. Between the 17 and 18 Aug pulls, **15 of 54 flagged work orders "closed themselves out" in a single day** — including WO 1034-1, an urgent leak, which was **CANCELED, not completed**. Nobody asked whether the leak was fixed. Closing to tidy a score deletes real problems.

## 14. Survey
Fires automatically on completion. Responses under Reporting → Surveys.
**Failure mode:** a survey after a badly handled job invites an answer you then cannot convert.

## 15. Google review
**Survey first, then invite only the positive responders** to leave a public Google review. Never point an unhappy tenant at the business page.
