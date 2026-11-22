# Test results

Part of [crm/](README.md). Tested in HubSpot in Week 3 (recorded 2026-11-22). Company names only: no personal data.

| # | Test record (company) | Input | Expected | Result |
|---|---|---|---|---|
| 1 | Formplus | Country GB, 8 staff, software | Doesn't meet criteria; Lead status = Unqualified | PASS |
| 2 | The Science Academy | US, education, no staff count | Needs review; no action | PASS |
| 3 | Detroit Cristo Rey High School | US school, 74 staff | Meets criteria; MQL, owner rotated, Call task, internal email | PASS |
| 4 | Boston University Academy | US school, 61 staff | Meets criteria; MQL, owner rotated, Call task, internal email | PASS |
| 5 | Records 3 and 4, set to SQL | 74 and 61 staff (Mid band) | $540 deal at Discovery held; contact to Opportunity | PASS, after a fix |

**Fix in test 5:** the first deal wasn't linked to its contact and had to be associated by hand. Adding a "Create associations" step (deal to contact) to Workflow 2 fixed it.

**Not tested yet:** Workflow 2's Small, Large and Size unknown branches; Workflow 1's timeout branch; Closed won to Customer.

## Reports

Dashboard **"Formplus · Week 3"**:
- Signups by ICP fit
- Contacts by lifecycle stage
- Deals by stage
