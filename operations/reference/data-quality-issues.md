# Data Quality Issues

Contradictions and record errors in the source data that will cause a concrete mistake
if you act on them without checking. Fix these at the source when you can.

---

## Will cause a wrong call to a wrong person

### The same window job appears at two addresses
- **Vendor Directory / Who To Send:** "6551 60th Ave"
- **Follow-up plan:** **WO 1272-1 at 15860 60th Ave N, Plymouth**

Identical story on both: Jamey ballparked ~$1,000, glass alone came to $1,200, J & A came in at ~$1,600, the owner was told ~$1,200. Meanwhile the live queue lists WO 1272-1's issue as *"Standard turnover items."*

**Somebody is about to call the wrong owner about the wrong property.** Resolve before the re-approval conversation.

### "Resident: Luce, Al" at 5400 5th St NE Unit 3
**Al Luce is a GO-TO vendor** with 5 work orders at that same address. Either he lives there, or the resident field is corrupt on **WO 808-1 — the oldest and most dangerous work order in the queue** (boiler leaking, 138 days, resident refilling by the gallon daily).

Verify who the actual occupant is before calling.

---

## Numbers that do not hold up

### The $30,000/month portfolio figure
Used to justify "two turns at a time" — but two turns at $8–10k each consume **$20k of that $30k**, across a portfolio of ~89 active to ~165 properties. The figure is almost certainly not portfolio-wide, and **every spending rule built on it inherits the error.**

### No annual maintenance spend is derivable
The Rates & Discounts tab totals roughly **$450k across a 2.6-year window** (Jan 2024 – 12 Aug 2026). It excludes owner draws, management fees, insurance, utilities and every Do-Not-Use/Avoid vendor. **Do not quote an annual figure** from it.

### Vendor work-order counts differ by tab
The same vendor gets three different counts depending on which tab you read:

| Vendor | Vendor Directory | Pick by City | By Property |
|---|---|---|---|
| Block, Jamey | 345 | 118 | 240 |
| J & S Handyman | 104 | 20 | 116 |
| Total HVAC | 91 | 35 | 94 |
| Freedom Realty LLC | 110 | 19 | 103 |
| Keesling, Brad | 99 | 35 | 85 |
| Curry, Sherman | 21 | 22 | 26 |

**Say which tab you mean.** "Josh is second-highest volume" is true in By Property and false in the Vendor Directory.

### GO-TO tier count
Stated as 13 vendors; **14 are actually listed.**

### The $52.23 softener line
Flagged in the source as an **unverified transcription** — and still queued as a DO NOW payment entry. Verify before paying.

---

## Duplicate and garbled vendor records that will misroute

| Problem | Detail |
|---|---|
| **Kelberg vs Kjellberg** | Same vendor, two spellings |
| **"Jamie Black" vs "Block, Jamey"** | Same person. **The softener billing instruction says vendor "Jamie Black"** — check which record AppFolio actually holds |
| **Two Appliance Hero entries** | "of Champlin" and "in Coon Rapids (Beth)" share the number (651) 983-9469; Roy is 651-755-9755 in both |
| **Andrew Crown appears twice** | — |
| **"Electric, Rogers"** | Name order garbled |
| **Cardinal Exteriors** | Filed under **Pest Control** |
| **Teng Vang** | Placed in Coon Rapids in one session, Blaine in another. His property is 11144 Washington St NE, Blaine |

---

## Location conflicts

### Prairie Meadows Association
- The curated routing gives **3378 156th Ave NW, Andover**
- The live queue says **"Prairie Meadows common area, Big Lake, MN 55309"** (WO 1358-1), WO 920-1 is at 20189 Prairie Dr, **Big Lake**, and six Grove association work orders sit on **Walnut Cir, Big Lake**

The weight of evidence says **Big Lake**. Confirm before dispatching.

### The landscaping ladder
The curated ladder is **Weber → JK Property Service or Lazer Lawncare**. Grove appears only as the **irrigation** backup, not the landscaping one. Some derived tables show Grove as the landscaping backup — that is a silent alteration, not the source.

---

## Status conflicts to know about

| Item | Conflict |
|---|---|
| **Michael Gaffney** | On Do Not Use, but **still present in the Rates & Discounts table** (30 bills, $17,989, "How solid: Strong") even though that tab's methodology excludes Do-Not-Use vendors. Either he was never flagged in AppFolio (**may still be assignable**) or the filter did not run (**other Avoid vendors may be included too**) |
| **TJ Radon** | One source says *"still not set up in AppFolio"*; the live queue shows them assigned on **WO 1133-1 with a scheduled date of 08/20**. Verify before repeating the blocker |
| **WO 1031-1 "gas leaking from stove"** | Reads as 74 days open and URGENT-no-response, but its own note says *"Work was done and pending invoice."* It went to **Tim Dehn, the licensed plumber**. This is a **status-hygiene failure, not an unattended leak** — but confirm in writing before closing |
| **WO 1347-1** | Do **not** close. The fridge did not fit the stall and sits on the counter; Josh wants it open until the cabinet is replaced. Needs a cabinet decision, not a status move |
| **Grove Company** | Six open work orders, **five** with passed appointment dates (1241-1, 1346-1, 1375-1, 1386-1, 1387-1). WO 1392-1 has no flags and no scheduled date |
| **Grove and damage attribution** | WO 1241-1 says *"**mowing company** ran over the corner of the sidewalk"*; WO 1392-1 says *"**landscaping crew** ran over and destroyed the small American flag."* **The source never names Grove as the cause.** Grove is the *assigned* vendor. Do not treat attribution as established in a chargeback conversation |
| **22055 Brenly Way** | WO 1395-1 says *"House being sold August 20th"* — a stated intent, **not a confirmed closing** |
| **Elm Street move-out** | The source says only *"Elm Street and Brenly both move out 31 Aug."* The unit number is inferred. Elm St Unit 4 already has three live work orders (1223-1, 1408-1, 1408-2) which may or may not be the same unit |
| **Water softener at turn** | One source: *"free to the tenant."* Another: *"at no cost to the tenant, **with the next tenant picking up the charge**."* If the incoming tenant inherits $25/month it must be disclosed in the lease. **Do not promise either version until confirmed** |
| **Weber Lawn: 5 work orders vs 0** | Not a contradiction — the source explains it. A vendor with bills but 0 work orders is **on contract or recurring billing**, not dispatched work ($20,926 across 6 bills). The real open question is that the contract terms were never negotiated |
| **Rod Baldwin and Teng Vang** | Both are **owners with vendor records** who do their own work. Neither appears in the spend table at all — there is **no evidence they invoice or are paid**. The mis-assignment risk is real; a payment/1099 exposure is not supported by the data |

---

## Scope gaps in the tracking itself

| Gap | Detail |
|---|---|
| **~28 graded work orders are invisible** | The audit grades **98**; the follow-up sheet tracks **70**. Pull the remainder from AppFolio |
| **The saved AppFolio report is narrow by default** | It **excludes Waiting and Ready to Bill** and runs a **rolling 90-day window** — structurally hiding the oldest items, which is exactly the 808-1 / 859-1 / 920-1 class. Both were widened for the 18 Aug pull; **check they are still widened on any re-pull** |
| **Touch data is not in the report API** | It needs the per-work-order activity log. The flags on the sheet are only those computable from report fields |
| **Recurring work orders are excluded entirely** from the follow-up sheet | The audit reports them separately — which is exactly why the 41 PM orders are easy to forget before 3 September |
| **Half of all work orders have a blank Issue field** | Where Issue was blank, the vendor's own trade was substituted in the By Property analysis |
