# Lifecycle and pipeline

Part of [crm/](README.md). Properties: [property-dictionary.md](property-dictionary.md). Automation: [workflows.md](workflows.md).

## The motion

- Formplus is self-serve, with no demo form. The qualifying event is a **free signup with a work email**.
- In HubSpot, a form called **"Formplus Signup"** stands in for the app signup. The real app doesn't send signups to HubSpot yet (see [gtm-system.md, open decisions](../context/docs/gtm-system.md#open-decisions-and-risks)).
- Pricing: Free, then Starter $25, Professional $45 and Platinum $85 a month, plus Enterprise on request (https://www.formpl.us/pricing, accessed 2026-11-13; details in [company.md](../context/docs/research/company.md)).

## Lifecycle stages

| Stage | Meaning | Set by |
|---|---|---|
| Lead | Signed up (filled out "Formplus Signup") | HubSpot, on form submission |
| MQL | Signed up and meets the ICP rule | Workflow 1, "Meets criteria" branch |
| SQL | Paid intent, decision maker and next step all confirmed (below) | The account owner, by hand |
| Opportunity | A deal exists for the contact | Workflow 2 |
| Customer | The deal is Closed won | Deal closed won |

**SQL criteria.** The owner confirms all three:
1. **Paid intent:** at least one of these. The school has hit a free-plan limit, needs to collect payments, or has asked about pricing.
2. **Decision maker** identified.
3. **Next step** agreed.

Contacts that don't meet the ICP rule stay at Lead, with Lead status = Unqualified. Contacts that need review stay at Lead, unchanged ([workflows.md](workflows.md)).

## Pipeline: "Formplus Schools"

| Stage | Win probability | Note |
|---|---|---|
| Discovery held | 20% | Workflow 2 creates every deal here |
| Forms scoped | 40% | |
| Pilot form live | 60% | |
| Proposal and pricing | 80% | |
| Closed won | 100% | Contact becomes Customer |
| Closed lost | 0% | No reply after 3 follow-ups over 3 weeks |

## Deal amount

Workflow 2 sets the amount from the contact's School staff count: Formplus monthly list price x 12 (https://www.formpl.us/pricing, accessed 2026-11-13).

| Size band (School staff count) | Plan | List price | Deal amount |
|---|---|---|---|
| Small, 11 to 49 | Starter | $25/mo | $300 |
| Mid, 50 to 199 | Professional | $45/mo | $540 |
| Large, 200 to 500 | Platinum | $85/mo | $1,020 |
| Unknown | none | none | No amount, plus a task "Confirm deal amount" |

Deal amounts are list value (monthly price x 12), on purpose. The 20% annual-billing discount ($20, $36 and $68 a month, per [company.md](../context/docs/research/company.md)) is applied at Proposal and pricing, once the school picks a billing cycle.

## Open questions (no rule yet)

- **Stage exit criteria** for Forms scoped, Pilot form live and Proposal and pricing: not defined.
- **Closed lost reasons** other than no reply (for example, chose another tool or stayed on Free): not defined.
- **Outbound call path:** [gtm-system.md step 9](../context/docs/gtm-system.md#step-9-reply-handling) has a booked call create a deal at "Meeting booked", which isn't a stage in this pipeline.
