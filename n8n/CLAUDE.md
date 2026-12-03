# n8n workflow builder: Formplus · Clay to Sheet lead router

## What this folder is for
Build, test and fix n8n workflows for Formplus, the online form builder, sold to US K-12 private, charter and independent schools (11–500 staff) for admissions, enrolment and fee-payment forms. Claude writes importable workflow JSON into this folder. I paste it into n8n myself.

## Environment
* n8n: n8n Cloud, cheapest paid plan, version 2.49.8
* Data comes from: the Clay Week 2 People table: an HTTP API column POSTs one school contact per row to the n8n webhook (path clay-leads). fit_score is the table's "Fit Score" formula column (0-100)
* Results go to: Google Sheet "Formplus · n8n Leads", tab "Leads" (personal Google account)
* Context files: ../CLAUDE.md (root map and rules), ../context/icp/icp.md, and the workflow spec in ../output/campaigns/

## Tools
* n8n MCP server (docs-only mode, no access to my n8n instance): use it to search nodes, check settings and validate workflows. Never guess a node name or a parameter.
* n8n Skills: expression syntax, workflow patterns, validation, node configuration, JavaScript and Python code nodes.

## How to build
1. Read wireframe.md. If the trigger, a failure path or "Done means" is missing, ask me before building.
2. Search the n8n templates and nodes with the MCP.
3. Write the workflow as importable JSON in this folder.
4. Validate it with the MCP before showing it to me.
5. Explain each node in one line, and list what I must do by hand (credentials, picking the sheet).
6. Check the result against "Done means" in wireframe.md.
7. Log the change in this week's work log, as the root CLAUDE.md rules say.

## Conventions
* Every workflow has an error path. For now, errors show in n8n Executions and I check them there. Later (stretch): an email to me through an Error Trigger workflow.
* Run log: later (stretch): one row per run in a Runs tab. Not part of the current workflow.
* Name nodes for what they do ("Score vs ICP", not "Code1").
* Use the exact field names in wireframe.md.

## Rules
* Never put credentials, API keys, sheet IDs or webhook URLs in a file.
* Never activate a workflow. I do that myself.
* For any AI node, use the exact model I name. If I have not named one, ask.
* Missing data goes to review. Never score or route on a guess.
* Confirm, never assume. If a requirement is unclear, ask.

## Lessons (Week 4)
* Clay's HTTP API body has a per-column toggle that blocks the row when the column is empty ("Some inputs missing"). Turn it off for optional fields like email, so n8n receives the row and routes it to review.
* Sheet headers must match the field names exactly. A stray space in a header made n8n append a duplicate "reasons" column.
