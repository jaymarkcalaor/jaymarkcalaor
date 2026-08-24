# Risk Register

Risks the knowledge base does not currently manage. Ranked by consequence.

**None of this is a criticism of the handover** — the KB is unusually strong on *who to send
where* and *how the work flows*. It is thin on compliance, physical-asset safety, money
controls and continuity, which is exactly where a maintenance coordinator's mistakes are
unrecoverable. These are the items to raise, not to silently absorb.

Severity: 🔴 can hurt someone or end the business · 🟠 structural · 🟡 real but cheaper to fix

---

## 🔴 R1 — There is no written emergency protocol
Nothing anywhere says what to do in the first five minutes of a reported gas smell. No instruction to evacuate and call the gas utility's 24/7 line, no 911 threshold, no shutoff locations, no CO protocol, and **no tenant-displacement rule** — who authorises a hotel, and whose money.

**Failure scenario:** a tenant reports gas, the coordinator opens a work order, and nobody tells them to leave the building.

**Close it:** a one-page emergency decision tree — gas, no heat, active water, sewage, fire, lockout, CO — with utility emergency numbers and per-property shutoff locations. An interim version is in [`../sop/03-triage-and-emergencies.md`](../sop/03-triage-and-emergencies.md); it is written from general safety practice, not from the KB, and needs Nick's and counsel's sign-off.

## 🔴 R2 — Master code 1983 is static, portfolio-wide, and printed on vendor work orders
It opens locked maintenance rooms. It is known to every vendor who ever received a work order — **including Michael Gaffney (ghosted), the handyman who stole a coin jar from a tenant's house, and the heavy drug user Nick references.** Codes are changed *at turnover only*, so occupied units carry a code known to ex-vendors indefinitely. And the KB admits: *"Which code a vendor actually reads is never stated, so check."*

**Also absent: notice-to-enter.** Vendors get codes and are told to schedule directly with tenants. Minnesota requires reasonable notice before entry. A vendor letting himself in with 1983 and no notice is a statutory violation and a review disaster.

**Close it:** rotate the master code off every departed vendor; define a notice-to-enter standard; confirm which code prints on the vendor-facing work order.

## 🔴 R3 — A 33-unit renovation programme in pre-1978 buildings, with no compliance tracking
The evidence is everywhere: Savage buildings on **bus fuses** being converted, 202 Lincoln *"really old,"* Lake Breeze *"older buildings,"* and Kurt's method of *"prime it real heavy… sand that down… repaint"* over wallpaper.

Nothing in any source mentions:
- **EPA RRP certification** for disturbing paint in pre-1978 housing — sanding is the trigger, and penalties run per day
- **Asbestos** in old sheet vinyl, tile and mastic — Kjellberg is pulling flooring out of 33 units
- **Permits and inspections** for Dynasty's panel replacements, water heaters, furnace/AC, radon mitigation
- **Trade licensing** — Jamey installs water heaters and softeners; Sherman does breaker replacements. Both are typically licensed trades in Minnesota. **Licensure is verified for exactly 2 of 110 vendors**
- **Rental licensing** — Brooklyn Park, Brooklyn Center, Crystal, Fridley, Savage and others run licensing regimes with revocation power. No register, no renewal calendar, no findings log

**And a live example is being erased:** WO 1126-2 — *"City of Ramsey property maintenance inspection 08/14/2026. Corrections required"* — sits in the CLEAN band, and the follow-up plan instructs **"CLOSE IT (+0.11 only)… set Canceled in AppFolio."** A municipal correction order is being cancelled to tidy an audit score, with the corrections themselves written down nowhere.

**Close it:** do not cancel WO 1126-2 — extract the corrections first. Then build a license and permit register.

## 🔴 R4 — The 21-day deposit clock is not tracked, and there are no move-in condition reports
The two-invoice turn design depends on a tenant-damage invoice arriving fast enough to itemise lawfully. Against that: *"give a vendor about a week before chasing,"* Josh at 2–3 weeks and email-only, Kurt at a **43-day median**, Krystina at 20 hrs/week gating every turn, and **two move-outs on 31 August**.

**There is no deposit-clock field anywhere in 98 tracked tasks.** And there is **no mention of a move-in condition report or photos** — without which a damage deduction cannot be sustained at all.

**Close it:** add a deposit countdown to every turn; confirm where move-in condition reports live.

## 🔴 R5 — Negative owner ledgers and undisclosed maintenance margin
**5402 Ramsey at −$9,387.50** and **Savage at ~−$13,000**, simultaneously. If owner funds sit in a pooled trust account, a negative owner ledger means one owner's money is paying another owner's bills. Minnesota licence law treats trust-account handling as a licensing matter. **Commingling is not named once in the source.**

Layered on top, tagged POLICY: *"currently our owners don't know that we make money on maintenance. I'm gonna keep it that way."* The owner is shown the full invoice while the payable is 10–20% lower, plus quarterly rebates on work the owner paid for.

**Close it:** raise both with Nick in writing and ask for counsel's confirmation that the management agreement permits it. This is above the maintenance coordinator's authority and should not be carried as a working assumption.

## 🔴 R6 — The legal basis of the whole operating tempo is unsourced
See [D12](open-decisions.md). "Minnesota requires a solution within 24 hours" for furnace, AC, fridge and water heater drives the emergency posture, the after-hours spend and the spare-appliance plan. **Its only source is a transcript**, and Nick concedes the water heater one is unachievable. If the rule is wrong, money is burning. If it is right and being missed, escrow is coming.

---

## 🟠 R7 — The company's phone number is a departing employee's personal line
The 218 Google Voice number is Troy's. Every vendor, owner, prospect and new tenant reaches the company on it. **No port plan, no shared inbox, no archive, no recorded departure date.** When he leaves, the number 110 vendors recognise goes dark and every historical communication becomes unretrievable — which matters the day someone claims *"nobody ever contacted me."*

**Related:** Troy's Brenly sheet, Nick's paint doc, the softener tracker, both vendor lists and the flooring card are all personal-account artifacts. **The previous Preferred Vendor List was already lost on 2026-08-10 when the account that owned it was deleted.** The KB flags the lesson; nothing confirms the fix was applied to the new files.

## 🟠 R8 — No proof the contractual HVAC service was ever performed
Total HVAC holds **72 recurring annual orders**, refuses to touch the scheduling field, and **45 of 91** of their work orders sit in Assigned. The service is contractual and **owners are billed for it**. There is no completion record for any of it — a revenue-integrity problem and, with winter coming and a boiler open 138 days, a safety one.

**Close it:** ask for **one seasonal completion report** — address, date serviced, technician, findings.

## 🟠 R9 — Payment holds create lien exposure against owners
"Hold the bill until Nick transfers funds," against $8,945 held at Ramsey and ~$13k unfunded at Savage, with vendors doing $4–5k and $9–10k jobs. In Minnesota an unpaid contractor can lien the **owner's** property. Nothing mentions liens, lien waivers, pre-lien notices, or a maximum hold period.

**The deeper gap: nobody checks a property's available balance before authorising work.** Commitment control does not exist; only payment control does.

## 🟠 R10 — The audit measures things the coordinator cannot control, and rewards closing over fixing
- **90% of vendors never touch the scheduling field.** Troy: *"it's very hard to control the grading."*
- **TouchScore is 40% of the grade and cannot be reproduced** — touch data is not in the report API.
- **Closing scores points** (+0.11), and the plan repeatedly recommends it.

**The distortion is already visible:** between the 17 and 18 Aug pulls, **15 of 54 flagged work orders "closed themselves out" in a single day** — including **WO 1034-1, an urgent leak, which was CANCELED, not completed.** Nobody asked whether the leak was fixed. Add the Ramsey inspection cancellation (R3) and the pattern is clear: **score pressure is deleting real problems.**

Two further holes: ~28 graded work orders are invisible, and the saved report excludes Waiting and Ready to Bill on a rolling 90-day window — structurally hiding the oldest items.

## 🟠 R11 — The vendor file is not maintained
No tracking of insurance uploads, expiry dates, coverage type, or additional-insured status. **Jamey Block is on ~31% of all work orders — a lapsed policy there would be invisible until a claim.** Also absent: W-9s (mentioned for two vendors), **1099-NEC obligations across ~110 paid contractors**, signed scopes, and lien waivers.

**Background checks are explicitly "HIS HABIT… a personal practice, not a documented gate"** — after a documented theft from a tenant's home.

## 🟠 R12 — Concentration risk is described but not managed
Jamey 31% of all work orders · Josh the only trade two hours south · Al Luce in his seventies · Gaffney's exit left **24 properties** without their historical vendor · snow effectively unstaffed.

*"We should just have an ad out there all the time"* is a GOAL with no owner and no target — while the KB simultaneously says *"all of these guys are overcapacity."*

**The cheapest available mitigation is already built and stalled:** two recruitment sheets hold 30+ vetted handyman candidates and **every row reads "Not contacted."**

## 🟠 R13 — The automation has no monitoring and now auto-approves bills
It runs every 15 minutes, texts tenants, **creates and auto-approves bills**, closes work orders and grades vendors — and *"stops when the tokens run out."* Nobody can enumerate which tenant requests were dropped during a gap, and those tenants believe they reported the problem. There is no log of what it told tenants (it already gives **wrong** breaker instructions at three Lake Breeze buildings), no alert when it stops, and no reconciliation.

**Auto-approval removed the last human control on bills** at the same moment one person gained create-vendor, assign and pay authority. Meanwhile vendors are graded and cut on data everyone agrees is wrong — and Nick is quick to cut.

---

## 🟡 R14 — Spanish-language operations do not exist
3904 / 3926 / 3950 are *"almost entirely Spanish-speaking (Colombian)"* — 33 units. The plan is Troy with Google Translate, and the outage notice went out in English with *"expect calls anyway where tenants do not speak English."* No translated notices, no Spanish-capable vendor flag, no translated emergency instructions. **Service quality that varies by language is a fair-housing shape, not just an inconvenience.**

## 🟡 R15 — Retaliation exposure at 202 Lincoln
The tenant filed 14 work orders in four months and *"has been given her options for breaking the lease."* Minnesota presumes retaliation for landlord action shortly after a good-faith maintenance complaint. The only guidance on record is *"keep replies warm."* **Route lease-termination conversations with a frequent complainer to Nick, and note the date.**

## 🟡 R16 — Life-safety devices handed to tenants without verification
Amazon-ing a tenant a smoke detector *"works about half the time"* — meaning half the time nobody knows whether it was installed. Minnesota puts smoke-alarm maintenance on the landlord and the repair covenant cannot be waived by practice. **There is also no CO alarm programme at all** — two CO work orders in 1,126, against furnaces, boilers and gas stoves throughout.

## 🟡 R17 — No preventive inventory beyond HVAC and irrigation
No water heater ages, roof ages, sump pumps, **dryer-vent cleaning** (one work order ever — and dryer vents cause fires), backflow, or **vacant-unit winterisation** for the ~12 vacant units heading into a Minnesota winter mid-turn.

## 🟡 R18 — No damage/claims log and no insurance process
Neighbour's tree, a lawncare rock through a window, mower sidewalk damage, a destroyed flag, carpet-installer wall damage, and **a storm on 8/7 that generated multiple work orders across properties which nobody aggregated into a single claim.** No deductible, no adjuster contact, no "this is a claim" threshold, no vendor-caused-damage recovery process beyond the ad hoc Kjellberg 50/50.

## 🟡 R19 — Warranty is never checked before replacement
Alejandro bought a batch of appliances ~2 years ago and they are failing together — four ACs and a third fridge. No serials, no install dates, no warranty check. *"Nick never wants the extra warranty"* is recorded; **the free one that already exists is not.**

## 🟡 R20 — Nobody measures what actually keeps owners
The KB states the #1 reason owners fire a property manager is maintenance cost — then measures nothing but work-order hygiene. **No turn cycle time, no days-vacant, no lost-rent figure, no cost-per-unit trend, no owner-level spend report.** 15561 Yakima is *"vacant and unlisted, so it earns nothing"* — an admission with no metric behind it.

## 🟡 R21 — No lease reference anywhere
Every chargeback decision — clogs, tenant damage, the $25/month softener — depends on lease language that appears nowhere. The softener charge in particular is being added to a tenant's ledger with no mention of a signed addendum.

## 🟡 R22 — Minnesota sales/use tax
Building cleaning, lawn care and pest control are taxable service categories in Minnesota. Nothing addresses whether vendors are charging it, whether it is passed to owners correctly, or how the rebate arrangement affects the taxable amount.

## 🟡 R23 — Fair housing / reasonable accommodation
Accommodation requests arrive as maintenance tickets — grab bars, ramps, AC for a medical condition. **No process, no mention anywhere.**

---

## The one-sentence version

The knowledge base documents an operation optimised for **dispatch speed and audit score**,
while the risks that actually end property management companies — deposit statutes, trust
accounting, undisclosed markup, rental licensing, lead and asbestos on a 33-unit renovation,
a shared master door code, and a departing employee who owns the phone number — are either
absent, or recorded as anecdotes with no owner, no date and no metric.
