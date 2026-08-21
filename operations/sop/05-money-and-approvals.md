# Money and Approvals

---

## The approval ladder

| Amount / situation | Who approves | Note |
|---|---|---|
| Routine work under $500 | **You** | Your judgement |
| **$500 or more** | **The owner** — quote first | ⚠ Recorded as PROPOSAL in the rules table, as settled POLICY by Troy 13 Aug. Treat $500 as the line |
| Anything driving a property deep negative | **Nick** | Slack him the property and the balance, then **hold** |
| Leasing fees, new-lease charges, unfamiliar owner names | **Nick** — not yours | Leave them alone |
| After-hours dispatch | ⚠ **Unresolved rate** — $250/hr (plumbers) or $500/hr (loose evening/weekend figure). Neither is a rate card | Confirm before committing |

**Framing for owners:** protect the asset and its resale value. Never "spending your money."
See [`../scripts-templates/owner.md`](../scripts-templates/owner.md).

⛔ **You cannot execute the $500 rule until you have an owner contact directory.** There isn't one. Ask Nick.

---

## Before the money is spent — the gap nobody has closed

The only cost control that exists is applied at **payment** time, after the work is done and the debt exists. **Nobody checks a property's available balance before authorising work.**

Two properties are simultaneously deep negative:
- **5402 Ramsey: −$9,387.50** after an $8,945 furnace and AC
- **Savage: roughly −$13,000** as of 20 Aug, with a $10,000 owner contribution requested

**Add a balance check to your own pre-assignment routine on anything material.** It is not in the documented process and it should be.

---

## Reviewing the auto-created bill

**This is the job now.** Work Done + an attached invoice **auto-creates and auto-approves** the bill. You are no longer entering bills — you are reviewing them before release. Troy: *"you gotta kinda double check these, check the prices."*

Benchmarks: [`../reference/price-benchmarks.md`](../reference/price-benchmarks.md).

⛔ **Can you actually approve?** AppFolio requires a US-based approver and the sign-up failed on location for a Philippines-based approver. Raised with support 11 Aug, unresolved. **Do not work around the identity check** — get a decision from Nick. This blocks the single largest flag category (41 unbilled invoices on 17 Aug, up from 30 on 13 Aug).

---

## Discounts vs rebates — they are not the same

| Type | Vendors | How it works |
|---|---|---|
| **Automatic AppFolio discount** | Most discounted vendors — 10%, 15% or 20% depending on the vendor | Applies automatically to labour and materials. The **owner sees the full invoice**; the payable is discounted |
| **Quarterly rebate** | **Abra Kadabra, Dynasty Electric, Total HVAC** | Invoices come in ~10% high; the 10% is **paid back to us every three months**. AppFolio will **not** net it off. Invoices arrive by email, manually |

**The discount is not one number** — 10, 15 and 20 percent all appear across different vendors. Check that vendor's own row before assuming.

> **Nobody owns the rebate reconciliation.** Total HVAC spend alone is **$68,682**, implying ~$6.9k/yr of rebate. There is no schedule, no receivable, and no evidence a single quarterly rebate has ever actually arrived. **Ask Nick who tracks this.**

---

## The payment run

⚠ **Twice weekly** (Nick's instruction) vs **Fridays only** (Troy's habit). Pick one and tell Nick which.

1. Open payables.
2. Review each unpaid work-order invoice — is it reasonable and correct?
3. Check against the price benchmarks.
4. If it drives the property deep negative → Slack Nick and hold.
5. Pay.
6. **Write the property address in the check memo.**

**The memo gap:** the automation stopped filling the check memo and vendors now ring asking what they were paid for. Fix it manually: Reports → **Vendor Ledger** custom report → filter by vendor and about a month of dates → match on bill date → write the address in. Troy emailed Nick on 18 Aug asking whether this can be automated; no answer is recorded.

**Guardrail:** don't spend the whole month's intake — leave reserve.

---

## Supply receipts — recorded, not paid

Lowe's and Home Depot purchases are **already paid by the company card**. You are recording them so the owner gets billed back.

1. AppFolio → Accounts Payable → **Smart Bill Entry**
2. Property and unit from the **PO number printed on the invoice** — PO `3950 101` = property 3950, unit 101
3. Description: **turn supplies**
4. Mark as **already paid by credit card**

Troy flagged his own three-week backlog on these as *"probably not good"* — the money is out of the company account the whole time it sits.

---

## Splitting invoices

- **Multi-property invoice:** one line per address, **never one lump**.
- ⛔ **Do not pick the association ledger by mistake.**
- **Every turn produces two invoices** — see [`06-turnovers.md`](06-turnovers.md).

---

## Vendor payment holds and lien exposure

The rule is "hold the bill until Nick transfers funds." Against that: $8,945 held at Ramsey and ~$13k of unfunded work at Savage, with vendors doing $4–5k and $9–10k jobs.

In Minnesota an unpaid contractor can place a lien on the **owner's** property. Nothing in the source material mentions liens, lien waivers, pre-lien notices, or a maximum hold period.

**Practical guidance:** when a hold passes ~30 days, escalate it to Nick in writing as a lien-risk item, not just an unpaid bill. Listed in [`../reference/risk-register.md`](../reference/risk-register.md).

---

## Turn economics

| | |
|---|---|
| Cost per turn | **$8,000–10,000** ($9–10k at Savage) |
| Concurrency limit | **Two turns at a time, no more** — POLICY |
| Management fee | **$125 per unit per month** |
| ⚠ Portfolio intake | "~$30,000/month" is cited as the guardrail, but two turns alone would consume $20k of it. **Treat as unverified** — see [`../reference/data-quality-issues.md`](../reference/data-quality-issues.md) |

**Cost is the retention risk.** The number one reason owners fire a property manager is that maintenance is too expensive.
