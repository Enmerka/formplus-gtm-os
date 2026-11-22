# Workflows

Part of [crm/](README.md). Properties: [property-dictionary.md](property-dictionary.md). Stages: [lifecycle-and-pipeline.md](lifecycle-and-pipeline.md).

## Workflow 1: "Formplus · Signup → MQL"

- **Object:** contact.
- **Trigger:** filled out the "Formplus Signup" form AND Lifecycle stage = Lead.
- **Re-enrollment:** off.

| Step | Action |
|---|---|
| 1 | Webhook to Clay with `hs_object_id` and `email`. The Clay table "Formplus Signup: ICP Fit Check" enriches the company, applies the [ICP rule](property-dictionary.md#the-icp-rule), and writes ICP fit, ICP reason and School staff count to the contact (HubSpot Update Contact) and Number of employees to the company (HubSpot Update Company) |
| 2 | Wait until ICP fit has a value, up to 10 minutes |
| 3 | Branch on ICP fit |

| Branch | Actions |
|---|---|
| Meets criteria | Lifecycle stage = MQL; rotate contact owner; Call task due in 1 business day; internal email "New Formplus MQL" with the ICP reason |
| Doesn't meet criteria | Lead status = Unqualified |
| Needs review | No action. The contact lands in the "Needs review" segment |
| Default (timeout) | No action |

## Workflow 2: "Formplus · SQL → deal"

- **Object:** contact.
- **Trigger:** Lifecycle stage = SQL (set by the owner; [SQL criteria](lifecycle-and-pipeline.md#lifecycle-stages)).
- **Re-enrollment:** off.

Branch on the contact property School staff count. Amounts are Formplus monthly list price x 12 (https://www.formpl.us/pricing, accessed 2026-11-13).

| Branch | School staff count | Deal amount |
|---|---|---|
| Small | 11 to 49 | $300 (Starter, $25/mo) |
| Mid | 50 to 199 | $540 (Professional, $45/mo) |
| Large | 200 to 500 | $1,020 (Platinum, $85/mo) |
| Size unknown | empty | No amount, plus a task "Confirm deal amount" |

Every branch then runs three steps:
1. Create deal "Formplus school deal" in pipeline "Formplus Schools" at Discovery held, deal owner = the account owner, with the branch's amount.
2. Create associations: deal to contact. This step was added after the first test deal needed a manual association ([test-results.md](test-results.md)).
3. Lifecycle stage = Opportunity.

## Known gaps (no rule yet)

1. **No staff count:** Enrich company sometimes returns none, so real schools go to Needs review in Workflow 1 and to Size unknown in Workflow 2.
2. **Second signup from an existing customer:** no rule yet.

## Open questions (no rule yet)

- **Needs review:** who works the segment, how often, and how a reviewed contact moves on to MQL or Unqualified.
- **Timeout:** a contact whose ICP fit never arrives stays at Lead, with no fit and no alert.
- **Staff count outside 11 to 500 at SQL:** Workflow 2 has no branch for a contact the owner sets to SQL with 1 to 10 or more than 500 staff. It would fall to the workflow's default branch.
- **Owner rotation:** who is in the rotation isn't recorded here.
