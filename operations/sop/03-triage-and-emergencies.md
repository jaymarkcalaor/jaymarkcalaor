# Triage and Emergencies

---

## The Minnesota 24-hour categories

Tagged **STATE LAW** in the knowledge base — described as what Minnesota requires, not something this company wrote:

- Non-working **furnace / heat**
- Non-working **AC**
- Non-working **refrigerator**
- Non-working **water heater**
- Plus a **lockout where there is only one door** to the property or unit (Nick-acknowledged)

A tenant left waiting can **put rent into escrow with the court**.

> ⚠ **This claim is unsourced.** Its only origin is Nick and Troy saying so on a call, and the KB itself hedges. Nick then concedes the water heater one *"is just not gonna happen."* An "AC not working" 24-hour statutory emergency is doubtful on its face. **This drives the emergency posture, the after-hours spend, and the spare-appliance plan — it deserves a one-page answer from the company's attorney, not a transcript.** Listed in [`../reference/risk-register.md`](../reference/risk-register.md).

**Reality checks from the handover**
- **Water heaters:** vendors are booked a week or two out. A couple of days is achievable if you make calls.
- **Refrigerators:** Lowe's stock is 1–2 weeks out, so the answer is a **spare unit, not an order** — send Jamey to buy one off the shelf at Home Depot. Use judgement on what is actually broken: *a poor seal is not spoiling food*. Nick wants a garage stall stocked with one or two of every major appliance; it is not in place.
- **Genuine emergencies are rare** — about five in Troy's fourteen months. Almost everything called ASAP is not.

---

## Triage decision tree

```
Is anyone in immediate danger, or is there gas, smoke, fire, or an active flood?
│
├─ YES → EMERGENCY PATH (below). Phone. Do not just assign a work order.
│
└─ NO
   │
   ├─ Is it one of the 24-hour categories (heat / AC / fridge / water heater / single-door lockout)?
   │   └─ YES → Same-day dispatch. Phone the vendor. Tell the tenant a time.
   │
   ├─ Can a capable tenant fix it safely themselves?
   │   └─ YES → Send the troubleshoot script. Amazon them the part.
   │            ⛔ NOT if it is a hazard. ⛔ NOT if the tenant pushes back.
   │
   ├─ Has the automation already texted the tenant troubleshooting steps?
   │   └─ Chase the tenant for an answer BEFORE dispatching. Fixes ~5 in 10.
   │
   ├─ Is it a clog?
   │   └─ Send the chargeback warning to the tenant FIRST, then dispatch Viking,
   │      and make the vendor state the cause in writing.
   │
   └─ Otherwise → normal routing. By Property → Who To Send → Do Not Use.
      Handyman looks first unless the symptom is obvious.
      Over $500 → quote + owner approval before releasing.
```

---

## ⛔ The emergency path is not written down anywhere

**This is the most serious gap in the knowledge base.** Nothing in any source says what to do in the first five minutes of a reported gas smell. There is no instruction to tell the tenant to leave and call the gas utility's 24/7 emergency line, no 911 threshold, no shutoff-valve location data, and no tenant-displacement rule — who authorises a hotel, and whose money.

**Until Nick and the company's counsel confirm a real protocol, use this as the interim standard.** It is written from general safety practice, not from the knowledge base, and it is marked as such deliberately.

### Gas smell
1. **Tenant leaves the building immediately.** Do not use light switches, the elevator, or a phone inside.
2. From outside: **911**, then the gas utility's 24-hour emergency line. Utility response is free and immediate.
3. Only then: a work order, and a phone call to the licensed plumber.
4. **Do not** send a handyman. No handyman on the roster does gas work — stated twice.
5. Get written confirmation that the appliance was made safe. Do not close on a verbal.

### Carbon monoxide alarm sounding
Evacuate, 911, then the gas utility. Treat as gas until proven otherwise. There are furnaces, boilers and gas stoves throughout the portfolio and **only two CO work orders in 1,126** — the absence is not evidence of safety.

### Active water / flood
1. Shut off at the unit valve, then the building main.
2. **Photograph everything before cleanup starts.**
3. Check the units directly below.
4. Phone Majestic (Tim Dehn) — do not just assign.

### No heat, winter
24-hour category. Phone Total HVAC. If they cannot make it, escalate to Nick the same day — this is where escrow exposure lives.

### Fire / smoke
911 first. Everything else after.

**Missing and needed:** per-property shutoff and panel locations, a tenant emergency number, an on-call rota, and a written displacement/hotel authority rule. All are open items in the risk register.

---

## Gas routing — ⚠ the sources disagree

| Source | Says |
|---|---|
| **Vendor Directory** (tagged POLICY) | *"Gas leaks / gas stove work go to Majestic Plumbing (Tim Dehn)."* Majestic is described as the licensed plumber called for real emergencies: burst pipe, **gas leak at the stove**, no hot water. |
| **Who To Send** | Gas routing *"was deferred and never picked back up."* Total HVAC exists but was never named as the gas route. |
| **Both agree** | 🚫 **No handyman on the roster does gas work.** Stated twice. |

**Operational answer until Nick rules:** phone **Majestic Plumbing (Tim Dehn)** — it is the only gas route carrying a POLICY tag — and confirm the standing route with Nick this week. Do not let the disagreement become a reason to send nobody.

> Note on the record: the one live gas work order, **WO 1031-1** (3950 126th St W Unit 102), reads as 74 days open but its own note says *"Work was done and pending invoice."* It was assigned to Tim Dehn, the licensed plumber. **That is an AppFolio status-hygiene failure, not an unattended leak** — but confirm it in writing before closing.

---

## The tenant-troubleshoots-first rule

**POLICY.** The automation texts the steps before anyone is dispatched. Troy: *"that'll fix the problem about five out of ten times."*

| Issue | Script |
|---|---|
| Dishwasher | Clean the filter in the bottom — it unscrews |
| Window AC | Reset the breaker, then clean the air filter behind the front panel |
| Toilet running / flapper | Amazon them the part |
| Smoke detector | Amazon a unit — **ask battery or hardwired first** (unscrew and look for wires into the ceiling) |

Full wording: [`../scripts-templates/tenant.md`](../scripts-templates/tenant.md).

**Push trivial fixes back to capable tenants** — POLICY. A toilet flapper is the named example. **Not** when it is a hazard, and **not** when the tenant pushes back.

> ⚠ Amazon-ing a tenant a smoke detector *"works about half the time"* — meaning half the time nobody knows whether a life-safety device was installed. Minnesota puts smoke-alarm maintenance on the landlord and the repair covenant cannot be waived by practice. **Verify installation, or send someone.**

---

## The clog rule

**POLICY, and one of the very few things charged back to the tenant.**

1. **Tell the tenant before the vendor goes out** that they may be paying. *"They need to know that in advance rather than when the bill lands."*
2. **Make the vendor state the cause** — in writing, on the work order. The cause decides who pays.
3. Hair, food, wipes, grease → the resident's responsibility. Building or plumbing fault → the owner.

Script: [`../scripts-templates/tenant.md`](../scripts-templates/tenant.md).

---

## Mice — do not default to an exterminator

**POLICY.** An exterminator is **$200+ a trip** and would need **3–5 return visits**. Not cost effective, and owners get angry. Use traps and your judgement; a company card for supplies is coming.

---

## Timing rules

| Rule | Status |
|---|---|
| Schedule within 2 days, complete within 10 | **GOAL** — no real SLA. Ten days is the minimum bar, not the target. ⚠ An alternate version says *respond* within two days, not *schedule*. |
| A note or action on every work order once a week | **POLICY** — so it is visibly not sitting stale |
| Weekends are not worked unless it is an emergency | **POLICY** |
| If you have not heard back by noon, move to the next person | **HIS HABIT** — said about one job, hedged with "maybe". Not a rule. |
| After-hours dispatch: $250/hr or $500/hr | ⚠ **UNRESOLVED.** Both came up in the same session. $250 is specific to plumbers; $500 is a loose evening/weekend characterisation. Neither is a rate card — confirm before committing spend. |
