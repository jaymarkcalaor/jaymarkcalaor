# Freedom Rental Property Management — Maintenance Operations

The operating system for the maintenance coordinator role at Freedom Realty /
Freedom Rental Property Management (Twin Cities metro + Mankato, Minnesota).

**Owner:** Jay Mark Calaor, Maintenance Coordinator
**Built:** 21 August 2026
**Sources:** the Preferred Vendor List knowledge base (110 vendors, 1,128 work orders,
Jan 2025 – Aug 2026), the Work Orders Needing Attention audit and follow-up sheet,
and the Troy/Nick handover calls of 6–20 August 2026.

---

## Read this first

| If you are… | Go to |
|---|---|
| New to the role, or it is Monday morning | [`00-START-HERE.md`](00-START-HERE.md) |
| Working the daily queue | [`checklists/daily.md`](checklists/daily.md) |
| Deciding who to send | [`sop/04-vendor-routing.md`](sop/04-vendor-routing.md) |
| Handling something urgent | [`sop/03-triage-and-emergencies.md`](sop/03-triage-and-emergencies.md) |
| Trying to move the audit grade | [`sop/07-audit-scoring-playbook.md`](sop/07-audit-scoring-playbook.md) |
| Writing to a tenant, vendor or owner | [`scripts-templates/`](scripts-templates/) |
| Blocked on a decision | [`reference/open-decisions.md`](reference/open-decisions.md) |

---

## Contents

### SOPs — how the work is done
| File | Covers |
|---|---|
| [`sop/01-role-and-scope.md`](sop/01-role-and-scope.md) | What is yours, what is not, who to ask |
| [`sop/02-work-order-lifecycle.md`](sop/02-work-order-lifecycle.md) | Intake → close, 15 stages, tool and timing at each |
| [`sop/03-triage-and-emergencies.md`](sop/03-triage-and-emergencies.md) | Emergency categories, decision tree, tenant-troubleshoots-first |
| [`sop/04-vendor-routing.md`](sop/04-vendor-routing.md) | Precedence, trade table, issue table, property overrides |
| [`sop/05-money-and-approvals.md`](sop/05-money-and-approvals.md) | $500 gate, bills, payment runs, rebates, supply receipts |
| [`sop/06-turnovers.md`](sop/06-turnovers.md) | The turn cycle and the two-invoice rule |
| [`sop/07-audit-scoring-playbook.md`](sop/07-audit-scoring-playbook.md) | How the grade works and the shortest path up |
| [`sop/08-communications.md`](sop/08-communications.md) | Which channel, which tone, which number |
| [`sop/09-recurring-and-seasonal.md`](sop/09-recurring-and-seasonal.md) | Recurring PM, HVAC season, irrigation, winter |

### Checklists — the rhythm
[`daily`](checklists/daily.md) · [`weekly`](checklists/weekly.md) · [`monthly-and-seasonal`](checklists/monthly-and-seasonal.md)

### Reference — look it up
[`vendor-quick-reference`](reference/vendor-quick-reference.md) ·
[`price-benchmarks`](reference/price-benchmarks.md) ·
[`do-not-use`](reference/do-not-use.md) ·
[`open-decisions`](reference/open-decisions.md) ·
[`risk-register`](reference/risk-register.md) ·
[`data-quality-issues`](reference/data-quality-issues.md)

### Scripts and templates
[`tenant`](scripts-templates/tenant.md) · [`vendor`](scripts-templates/vendor.md) · [`owner`](scripts-templates/owner.md)

---

## The systems this role runs on

| System | Used for | Note |
|---|---|---|
| **AppFolio** | Work orders, vendors, bills, payments, tenant portal, surveys, bulk property text | freedomrealtyllc.appfolio.com |
| **Google Voice** | Vendor and tenant calls and SMS — the channel that actually gets answered | The 218 number vendors know is **Troy's personal line**. See risk register. |
| **Slack** | Team comms, automation rebalance posts, escalation to Nick | |
| **Google Sheets** | Vendor knowledge base, follow-up/audit queue | |
| **Obsidian** | Local knowledge base copy | Not accessible from this repo |
| **Claude automation** | Runs every 15 min: tenant texts, vendor rebalance, bill creation, WO closure, vendor grading | Stops when tokens run out — expect silent intake gaps |

---

## Conventions used in these documents

| Tag | Meaning |
|---|---|
| **POLICY** | Settled. Follow it. |
| **GOAL** | Aspirational. There is no real SLA behind it. |
| **PROPOSAL** | Floated, not adopted. |
| **UNRESOLVED** | Two people said different things. Ask before you act. |
| **HIS HABIT** | One person's practice, not a rule. |
| **REALITY** | How it actually works, as distinct from how it is supposed to. |
| ⛔ | Blocker — you cannot complete this without a decision from someone else. |
| ⚠ | The sources disagree. The resolution is given inline. |

Every rule in these documents is traceable to the knowledge base or a handover call.
Where a rule is inferred rather than stated, it says so.
