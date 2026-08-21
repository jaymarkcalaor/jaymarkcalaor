# Audit Scoring Playbook

How the Work Orders Audit grades you, and the shortest path from F to a passing grade.

Source: "Work Orders Needing Attention" sheet, *How the Work Orders Audit is scored* tab.
Baseline snapshot: 17 Aug 2026. Live queue pulled 18 Aug 2026.

---

## 1. The formula

```
Composite = (0.6 x FlagScore) + (0.4 x TouchScore)
```

Nothing else feeds the grade.

| Component | Definition | Weight |
|---|---|---|
| **FlagScore** | Percent of **graded** open work orders carrying **no** high-severity flag | 60% |
| **TouchScore** | Percent of **all** open work orders touched by a person in the last 7 days | 40% |

**Graded population** = open work orders **minus** exempt recurring preventive maintenance.
On 17 Aug: 139 open − 41 exempt PM = **98 graded**.

### Where you stand

| Metric | 17 Aug 2026 |
|---|---|
| FlagScore | 17.3 |
| TouchScore | 51.8 |
| **Composite** | **31.1 — grade F** |

TouchScore is flattered. The 41 exempt PM work orders are removed from both sides of
FlagScore but still counted as *satisfied* inside TouchScore. Strip them out and only
**31 of 98** graded work orders were actually touched — a real touch rate of **31.6%**, not 51.8%.

---

## 2. Grade bands

| Grade | Composite |
|---|---|
| A+ | 100 |
| A | 97 – <100 |
| A− | 94 – <97 |
| B+ | 90 – <94 |
| B | 85 – <90 |
| B− | 80 – <85 |
| C+ | 73 – <80 |
| C | 66 – <73 |
| C− | 58 – <66 |
| D+ | 50 – <58 |
| D | 42 – <50 |
| D− | 34 – <42 |
| **F** | **below 34** |

---

## 3. The eight high flags and what actually clears each

Read the "clears when" column carefully. Several flags are immune to notes.

| Flag | What clears it | Count 17 Aug |
|---|---|---|
| Aging assigned or scheduled beyond 7 days | **Only** when the work order LEAVES Assigned/Scheduled. No note, reply or reschedule touches it. | 44 |
| Vendor invoice uploaded, no bill created | Creating the bill. Pure desk work — no vendor needed. | 41 (up from 30 on 13 Aug) |
| Vendor or system moved last, no staff reply 7+ days | A person replies. | 40 (up from 23 on 13 Aug) |
| Work Done over 7 days, invoice present, never billed | Subset of the billing flag. | 17 |
| Scheduled appointment date already passed | Re-dating, or moving to Work Done. | 14 |
| Urgent issue (leak, gas, no heat) with no human response | A human note or action. | 9 |
| Recurring PM past its 40-day deadline | Completing the PM. | 3 — WO 1005-1, 1151-1, 1149-1 |
| Status WAITING with no note explaining the wait | A note explaining the wait. | 1 — WO 1034-1 |

**Two flags are rising, not falling.** Billing went 30 → 41 and no-staff-reply went 23 → 40
between 13 and 17 Aug. Those are getting worse on their own while attention sits elsewhere.

**41 billing flags need no vendor at all.** That is the cheapest FlagScore on the board —
it is desk work you control entirely.

---

## 4. The 3 September cliff — the single biggest risk

System-created furnace / AC / humidifier work orders are exempt from the 7-day aging rule,
get a **40-day deadline**, and are exempt from the weekly touch rule until day 40.

The 41 PM work orders created **1 Aug**:

- **3 Sep 2026** — exemption lapses (13 days from 21 Aug)
- **10 Sep 2026** — they begin flagging HIGH (20 days from 21 Aug)

> If they flag, the composite falls to **about 28 regardless of everything else** —
> below the 31.1 baseline, and below the F line.

Every point earned on the live queue between now and then is wiped out by this if the PM
work orders are not closed first. **This outranks the live queue.**

There is also a scope gap: the audit graded 98 work orders; the follow-up sheet tracks only 70.
Roughly 28 graded work orders plus all 41 recurring PM are **not on the sheet at all**.
They have to be pulled from AppFolio or they stay invisible while still being graded.

---

## 5. The four rules that decide the plan

### 1. Partial clears score ZERO
FlagScore counts work orders with **no flag at all**. WO 1034-1 carried four at once.
Clear three of the four and the score does not move.

> Work one work order until it is completely clean. Never sweep one flag type across many.

### 2. The weekly-note habit caps at D+
Perfect notes on every untouched work order, and nothing else, = composite **50.4**.
That is the ceiling of diligence-without-resolution. Every point above D+ must come from FlagScore.

### 3. Closing scores less than fixing
| Action | Composite gain |
|---|---|
| Make one work order flag-free | **+0.61** |
| Close it out of the queue | +0.11 |

Closing shrinks the denominator while the clean count stays put. So: **fix the flags first,
then close it anyway** — a closed work order cannot re-flag next week.

### 4. A means 97, not 90
| Target | Graded WOs that must be flag-free (of 98) |
|---|---|
| Now | 17 |
| C+ (73) | 54 — **37 more** |
| A (97) | 94 — an empty backlog, held empty |

---

## 6. What this means you should actually do

In priority order:

1. **Close the 41 recurring PM work orders before 3 September.** Nothing else on this page
   matters if the cliff lands. Start now — 13 days.
2. **Pull the ~28 graded work orders missing from the follow-up sheet** out of AppFolio.
   You cannot work a queue you cannot see.
3. **Clear the 41 billing flags.** No vendor dependency, no scheduling, pure desk work.
   Create the bill against each uploaded invoice. Check the price before approving
   (see `05-money-and-approvals.md`).
4. **Then work whole work orders to zero flags**, hardest-flag-first, one at a time.
   The aging flag only clears by moving the work order out of Assigned/Scheduled, so a work
   order stuck in Assigned needs a real resolution, not a note.
5. **Use the weekly note habit as a floor, not a strategy.** It protects TouchScore and
   nothing more.

---

## 7. Known limitations of the source data

- **Touch data is not in the report API.** It needs the per-work-order activity log, so the
  flags on the follow-up sheet are only the ones computable from report fields.
- **The saved AppFolio report excludes Waiting and Ready to Bill** and runs a rolling 90-day
  window. Both were widened for the 18 Aug pull — check they are still widened on any re-pull.
- **The sheet excludes recurring work orders entirely** (per instruction); the audit reports
  them separately. This is exactly why the 41 PM work orders are easy to forget.
