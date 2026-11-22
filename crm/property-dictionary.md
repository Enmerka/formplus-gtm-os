# Property dictionary

Part of [crm/](README.md). Every property the schools motion reads or writes in HubSpot.

## Custom properties

| Object | Property | Type | Values | Written by |
|---|---|---|---|---|
| Contact | ICP fit | Dropdown | Meets criteria / Doesn't meet criteria / Needs review | Clay, via HubSpot Update Contact |
| Contact | ICP reason | Text | Why the rule gave that value | Clay, via HubSpot Update Contact |
| Contact | School staff count | Number | Staff count of the contact's school | Clay, via HubSpot Update Contact |

## Standard properties used

| Object | Property | How the motion uses it | Written by |
|---|---|---|---|
| Company | Number of employees | The school's staff count, kept on the company | Clay, via HubSpot Update Company |
| Contact | Lifecycle stage | Lead, MQL, SQL, Opportunity, Customer ([lifecycle-and-pipeline.md](lifecycle-and-pipeline.md)) | HubSpot, Workflow 1, the owner, Workflow 2 |
| Contact | Lead status | Unqualified when ICP fit = Doesn't meet criteria | Workflow 1 |
| Contact | Contact owner | Rotated on MQL | Workflow 1 |
| Contact | Record ID (`hs_object_id`), Email | Sent to Clay in the webhook | Read by Workflow 1 |
| Deal | Deal name, Pipeline, Deal stage, Amount, Deal owner | "Formplus school deal", "Formplus Schools", Discovery held, amount by size band, the account owner | Workflow 2 |

## The ICP rule

The Clay table **"Formplus Signup: ICP Fit Check"** writes ICP fit:

| ICP fit | When |
|---|---|
| Meets criteria | Country = US, AND industry contains education, K-12 or school, AND 11 to 500 staff, AND not a district or government body |
| Needs review | Personal email, OR no staff count found |
| Doesn't meet criteria | Everything else |

This matches the W1 outbound ICP: US K-12 schools in the `11-50`, `51-200` and `201-500` bands ([workflow-spec.md](../output/campaigns/google-forms-documents-payments/workflow-spec.md)).

## Open questions (no rule yet)

- **Rule order:** which value wins when a school meets every criterion but signed up with a personal email. Not stated.
- **Missing staff count** (known gap): Clay's Enrich company sometimes returns no staff count, so real schools go to Needs review.
