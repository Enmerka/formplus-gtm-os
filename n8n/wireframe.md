# Wireframe card: Formplus · Clay to Sheet lead router

| Field | Answer |
|---|---|
| Trigger | A Clay HTTP API column on the Week 2 People table POSTs one school contact to the n8n webhook, path clay-leads |
| Input | first_name, last_name, job_title, company, email, linkedin_url, fit_score (number 0-100). Clay leaves a field out entirely when its cell is empty |
| Steps | 1. Receive the row. 2. Check fit_score, email and company are present and not empty. 3. Convert fit_score to a number. 4. Set route and a short reasons text. 5. Append the row to the Sheet |
| Branches | Missing or empty fit_score, email or company, or a fit_score that is not a number: review. fit_score 70 or more: hot. Below 70: other |
| Output | Every row is appended to the Google Sheet "Formplus · n8n Leads", tab Leads, with route and reasons. Each route ends in its own node (hot, other, review) |
| If it fails | Empty or missing field: review, never a guessed score. Sheets append fails: the execution shows an error and I rerun that Clay row. Runs twice: the row is appended twice; I remove the duplicate by hand for now |
| Done means | 1. A row with fit_score 85 lands as hot. 2. A row with fit_score 40 lands as other. 3. A row with no email key lands as review with reasons "missing email". 4. A row with fit_score "85" as text still lands as hot. 5. Five real Clay rows reach the Sheet with at least one hot, one other and one review |
