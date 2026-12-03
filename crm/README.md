# CRM: HubSpot design for the Formplus schools motion

**Status: Week 3 design, built and tested in HubSpot (recorded 2026-11-22).** Two known gaps and several open questions are listed in the files below. None of them has a rule yet.

HubSpot is the system of record ([gtm-system.md, step 10](../context/docs/gtm-system.md#step-10-crm)). Clay checks each signup against the ICP rule and writes the result back to HubSpot.

| File | What it holds |
|---|---|
| [lifecycle-and-pipeline.md](lifecycle-and-pipeline.md) | The motion, the lifecycle stages and who sets them, the "Formplus Schools" deal pipeline, deal amounts |
| [property-dictionary.md](property-dictionary.md) | Every property the motion reads or writes, with its type, values and writer; the ICP rule |
| [workflows.md](workflows.md) | Workflow 1 (Signup to MQL) and Workflow 2 (SQL to deal), step by step; known gaps; the n8n Clay to Sheet lead router (Week 4) |
| [test-results.md](test-results.md) | Test records, results, the fix made, and the dashboard reports |

## How it fits together

```
"Formplus Signup" form (HubSpot; stands in for the app signup)
        |  contact created, lifecycle = Lead
        v
Workflow 1 "Formplus · Signup → MQL"
        |  webhook (hs_object_id, email) ------------>  Clay table "Formplus Signup: ICP Fit Check"
        |                                                  enrich company, apply the ICP rule
        |  <-- HubSpot Update Contact: ICP fit, ICP reason, School staff count
        |  <-- HubSpot Update Company: Number of employees
        |  wait up to 10 min for ICP fit
        v
Branch on ICP fit:  Meets criteria  -> MQL, rotate owner, Call task, internal email
                    Doesn't meet    -> Lead status = Unqualified
                    Needs review    -> "Needs review" segment, no action
                    Timeout         -> no action
        |
Owner confirms paid intent, decision maker and next step -> lifecycle = SQL
        v
Workflow 2 "Formplus · SQL → deal"
        -> deal "Formplus school deal" at Discovery held, amount by School staff count
        -> associate deal with contact -> lifecycle = Opportunity
        |
Deal Closed won -> lifecycle = Customer
```

This folder holds no credentials, email addresses or personal names. Owners are named by role.
