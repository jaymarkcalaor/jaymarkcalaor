# Recurring and Seasonal Work

---

## Recurring work orders

- Created by **"System"** — that is how you identify them. Around **111** of them.
- They generate **on the 1st of the month**, 30–40 at a time in HVAC season.
- They clog the open list and **AppFolio has no native filter to exclude them**.
- **There is no template** — a description change has to be made on each one separately, though AppFolio support can run a find-and-replace.

### The exemption that shapes the audit
System-created furnace / AC / humidifier work orders are **exempt from the 7-day aging rule**, get a **40-day deadline**, and are **exempt from the weekly touch rule until day 40**.

### 🔴 The 3 September cliff
The **41 PM work orders created 1 Aug**:
- **3 Sep** — exemption lapses
- **10 Sep** — they begin flagging HIGH
- If they flag, **the composite falls to ~28 regardless of everything else**

⛔ This directly contradicts the standing instruction to leave Total HVAC's ~72 recurring orders sitting in Assigned. **Both cannot be true. This is a Nick decision, not a task** — see [`../reference/open-decisions.md`](../reference/open-decisions.md).

---

## The annual HVAC service

**POLICY — contractual.** It is in the owner agreement, auto-created at owner onboarding, and **the owner pays for it**.

- Runs **May through August** — 72 recurring orders held by Total HVAC
- Total HVAC **refuses to touch the scheduling field** and batch-keys through their office manager into their own software, so there is a structural lag
- **Apartment buildings run boiler heat and work differently** — they are excluded
- Anything still open past **three weeks** is worth chasing

> ⚠ **There is no completion record for any of it.** Owners are being billed for a contractual service with no evidence it was performed, and **45 of 91** Total HVAC work orders sit in Assigned. Combined with a boiler open 138 days, this is both a revenue-integrity problem and a winter-safety one.
>
> **The single ask that fixes it:** one seasonal completion report from Total HVAC listing address, date serviced, technician and findings. That satisfies the audit, the owner billing, and the safety question at once.

---

## 🔴 The September irrigation blowout

**The one seasonal item that can cost real money.**

| | |
|---|---|
| **When** | Work orders are *believed* to auto-create around **1 September** (hedged in the source — confirm) |
| **Hard stop** | **Late October.** Miss it and buried irrigation pipes freeze and crack |
| **Cost of missing it** | **~$10,000** — and the owner will look to us or the vendor to pay it |
| **Who** | **Cullinan Irrigation** — Chaska, Rogers, Maple Grove, Excelsior. **Grove Company** — Andover / Prairie Meadows |
| ⛔ **Blocker** | The **Brentley Meadows irrigation vendor's name was lost in the recording**. Read it off the vendor sheet before September |

**Own this deadline personally.** It is the highest dollar-value single date in the calendar.

---

## The seasonal calendar

| Window | Event | Risk |
|---|---|---|
| **Spring** | Irrigation turn-on (Cullinan, Grove) | — |
| **May–Aug** | Furnace/AC tuning recurring orders fire; Total HVAC holds 72 | Aging flags on orders nobody should touch |
| **Summer / autumn** | Annual contractual HVAC PM so units are winter-ready | No completion evidence |
| **~1 September** | Irrigation blowout orders auto-create | **HIGH** |
| **3 September** | 41 PM work orders lose exemption | **Grade cliff** |
| **10 September** | Those orders flag HIGH → composite ~28 | **Grade cliff** |
| **Late October** | Freeze deadline for irrigation | **~$10,000** |
| **Winter** | No heat = 24-hour statutory emergency | Legal + habitability |
| **Winter** | Snow: only 10 work orders on record, mostly unassigned | **Capacity gap — effectively unstaffed outside the two associations** |
| **Seasonal, book far ahead** | Seal coating — one job took **269 days** creation to completion | — |

---

## Other recurring beats

| Cadence | What |
|---|---|
| **Every 15 min** | The automation: tenant texts, vendor rebalance → Slack, bill creation, WO closure, vendor grading. **Stops when tokens run out** |
| **Twice monthly** | Brad + Wanda clean 202 Lincoln — **time work orders to land on those visits** |
| **Every ~3 weeks** | Review anything still open with Total HVAC |
| **Quarterly** | Rebate reconciliation and manual invoicing: Abra Kadabra, Dynasty, Total HVAC |
| **Monthly** | Abra Kadabra's Savage pest programme |
| **Recurring** | 11144 Washington St NE, Blaine — tree-root intrusion. Consider converting to a recurring work order rather than 7 separate incidents |

---

## ⚠ What has no preventive schedule at all

The knowledge base has a strong rule for irrigation and a contractual one for HVAC. **Nothing else is on a preventive cycle:**

- Water heater ages — not recorded anywhere
- Roof ages
- Sump pumps
- **Dryer vent cleaning** — one such work order in 1,126, and dryer vents cause fires
- Backflow testing
- **Vacant-unit winterisation** — ~12 vacant units heading into a Minnesota winter mid-turn
- **CO alarms** — two CO work orders in 1,126, against furnaces, boilers and gas stoves throughout

**Warranty is never checked before replacement.** Alejandro bought a batch of appliances ~2 years ago and they are failing together — four ACs and a third fridge. No serials, no install dates, no warranty check. *"Nick never wants the extra warranty"* is recorded; the free one that already exists is not.

All listed in [`../reference/risk-register.md`](../reference/risk-register.md).
