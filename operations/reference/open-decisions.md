# Open Decisions Register

Everything that is genuinely undecided, contradictory, or blocked. Each has a proposed
question and a named person to ask. **Work this list — an unresolved decision here becomes
a mistake somewhere else.**

Status: `⛔ BLOCKER` = you cannot proceed without it · `⚠ CONFLICT` = two sources disagree · `❓ OPEN` = never settled

---

## Ask Nick

### D1 ⛔ The 3 September PM cliff vs "leave Total HVAC's orders alone"
**The conflict.** 41 recurring PM work orders lose their exemption on 3 Sep and flag HIGH on 10 Sep, dropping the composite to ~28. But the standing instruction is that Total HVAC holds ~72 recurring orders, refuses to touch the scheduling field, and those orders should be **left sitting in Assigned**.

**Both cannot be true.** Either the orders get closed before 3 Sep, or the grade takes a hit nothing else can offset.

> **Ask:** "The 41 PM work orders lose exemption on 3 Sep and flag HIGH on 10 Sep — that puts the composite at ~28 no matter what else I clear. But I've also been told to leave Total HVAC's recurring orders sitting in Assigned. Which one do you want? My proposal: I ask Total HVAC for a single seasonal completion report — address, date serviced, tech, findings — and close all 41 against it. That satisfies the audit, the owner billing, and the winter-safety question at once."

### D2 ⛔ Can I actually approve bills?
AppFolio requires a US-based approver; the sign-up failed on location for a Philippines-based approver. Raised with support 11 Aug, **no answer recorded**.

This blocks the largest and fastest-growing flag category — **41 unbilled invoices on 17 Aug, up from 30 on 13 Aug** — which is described as "pure desk work, no vendor needed." If I am the blocked approver, roughly 40% of the flag debt is structurally unclearable by the person being graded on it.

> **Ask:** "Did AppFolio come back on the approver location issue? If I can't approve bills, the 41-invoice flag can't be cleared by me — who does it, and should the remediation plan be reassigned?" **Do not work around the identity check.**

### D3 ⛔ Who are the owners, and how do I reach them?
"Get owner approval over $500" is a core rule, and there is **no owner directory** — no contact details, no approval authority, no per-owner spend tolerance, no summary of what each management agreement obligates.

> **Ask:** "I need the owner contact list with who approves what. I can't execute the $500 rule without it."

### D4 ⛔ Who covers after hours?
No on-call rota, no tenant emergency number, no answer to *"who picks up the furnace call at 6pm Central in January."* Combine a Philippines-based coordinator, "Central business hours," "weekends aren't worked unless it's an emergency," and a claimed 24-hour emergency standard.

> **Ask:** "What's the after-hours path for a genuine emergency, and what number does the tenant call?"

### D5 ⚠ Gas routing
The **Vendor Directory** routes gas to **Majestic Plumbing (Tim Dehn)** and tags it POLICY. The **Who To Send** tab says gas routing *"was deferred and never picked back up."* Both agree no handyman touches gas.

> **Ask:** "Is Majestic the standing gas route? Two tabs disagree and I want one answer before the next gas call." *(Interim: phone Majestic — it is the only gas route carrying a POLICY tag.)*

### D6 ⚠ Appliances — specialist or handyman?
- **Nick, 6 Aug:** send appliances to a specialist; general handymen fail more than half the time.
- **Troy, 10 Aug:** send Josh to look, then **replace rather than repair** — 8 times out of 10 a repair costs as much as a new unit.

Nobody raised the conflict, and it is being used operationally anyway.

### D7 ⚠ Scoring: is a full clear +0.61 or +0.90?
The follow-up sheet's methodology header says **+0.61**; every tier header and row says **+0.90**. The hypothesis is that 0.90 = 0.61 (flag clear) + 0.29 (the note), but nobody has confirmed it. It changes how the whole plan is prioritised.

### D8 ⚠ Payment run: twice weekly or Fridays?
Nick instructed twice weekly. Troy's actual habit was Fridays only. Not the same rhythm — pick one and tell him.

### D9 ⚠ After-hours dispatch rate: $250 or $500/hr?
Both came up in the same session. $250 is specific to plumbers; $500 is a loose evening/weekend characterisation. **Neither is a rate card.** Confirm before committing spend.

### D10 ❓ Who owns the quarterly rebate reconciliation?
Abra Kadabra, Dynasty and Total HVAC rebate ~10% quarterly. Total HVAC spend alone is **$68,682** → ~$6.9k/yr. **There is no schedule, no receivable, and no evidence a single rebate has ever arrived.**

### D11 ❓ The owner-disclosure policy
Recorded as POLICY (Nick's stated intent): *"currently our owners don't know that we make money on maintenance. I'm gonna keep it that way."* The owner receives the full invoice while the payable is 10–20% lower, plus quarterly rebates on work the owner paid for.

> **Ask, in writing:** "Does the management agreement permit the vendor discount and rebate margin to be retained without disclosure? I'd like this confirmed by counsel rather than carried as a working assumption." This is not a maintenance decision.

### D12 ❓ Is the Minnesota 24-hour rule real?
The whole emergency posture, the after-hours spend and the spare-appliance plan rest on "Minnesota requires a solution within 24 hours" for furnace, AC, fridge and water heater. The only source is Nick and Troy on a call; the KB hedges; Nick concedes the water heater one *"is just not gonna happen."*

> **Ask:** "Can we get a one-page answer from the attorney on what Minnesota actually requires and in what timeframe? If the rule is wrong we're burning money; if it's right and we're missing it, escrow is coming."

---

## Ask Troy — before he goes

### D13 ⛔ What is your last day, and what happens to the 218 number?
**Not recorded anywhere.** The number every vendor, owner and prospect knows is his personal Google Voice line. No port plan, no shared inbox, no archive.

### D14 ⛔ Which five orders are you keeping?
So chasing stops overlapping. *"I don't want you to be going to these people and be like, how come you're not doing this, when we're already taking care of it."*

### D15 ⛔ Which code does a vendor actually read off the work order?
The KB says outright: *"Which code a vendor actually reads is never stated, so check."* The staff master code is 1983; tenants get a separate user code.

### D16 ❓ The standard clog chargeback statement, word for word
Referenced repeatedly as "there is a standard statement for this" and **never reproduced anywhere**. A reconstruction is in [`../scripts-templates/tenant.md`](../scripts-templates/tenant.md) — replace it with the real one.

### D17 ❓ Per-property shutoffs, panels and sump pumps
Water and gas shutoff locations, electrical panels, sump pumps. Not documented for any property.

### D18 ❓ Which properties need a city rental license?
Brooklyn Park, Brooklyn Center, Crystal, Fridley and Savage all run rental licensing regimes with periodic inspections and revocation power. **There is no license register, no renewal calendar, no inspection-findings log.**

### D19 ❓ Which vendors have current insurance and a W-9?
"Vendors must carry insurance, collected by inviting them to AppFolio" is a collection method, not a control. Nothing tracks who actually uploaded, expiry dates, or coverage type. **Jamey Block is on ~31% of all work orders.**

### D20 ⛔ The Brentley Meadows irrigation vendor's name
**Lost in the recording.** Needed before September. Read it off the vendor sheet.

---

## Ask Krystina

### D21 ⛔ 31 August — two move-outs, one inspector
Elm Street and a Brenly unit both move out 31 Aug. Krystina is 20 hrs/week and gates every turn. Troy has already told Nick that is not enough. **No capacity plan exists.**

### D22 ❓ Where do move-in condition reports and photos live?
**No mention anywhere in the source.** Without documented move-in condition you cannot sustain a damage deduction — which invalidates the tenant-damage invoice concept the whole turn design rests on.

---

## Ask an owner

### D23 ⛔ Weston Lewis has not been told
His property (15561 Yakima St NW, Ramsey) has **no handyman on it** — Gaffney walked off. It is vacant and unlisted, so it earns nothing. Open action from 12 Aug with no owner.

### D24 ⛔ 6551 60th Ave window — the owner was told the wrong number
Owner was quoted ~$1,200. Jamey handed the job back when glass alone hit $1,200. J & A ballparked $1,600. **Needs re-approval with a measured quote.** ⚠ See [data quality issues](data-quality-issues.md) — this job appears at two different addresses in the source.

---

## Ask AppFolio support

### D25 ❓ Can the check memo be auto-filled?
The automation stopped filling it and vendors now ring asking what they were paid for. Troy emailed Nick 18 Aug asking whether it can be automated; **no answer recorded.**

### D26 ❓ Recurring work order find-and-replace
There is no template, so a description change has to be made on each of ~111 separately — but support can reportedly run a find-and-replace.
