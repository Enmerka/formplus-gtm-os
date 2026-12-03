# CLAUDE.md

## Company

Formplus (https://www.formpl.us): self-serve online and offline (beta) form builder for surveys, registrations, applications, payments and orders. Its pitch: "Let forms do the work" (https://www.formpl.us, accessed 2026-11-13). Freemium, $0 to $85 a month plus Enterprise (https://www.formpl.us/pricing, accessed 2026-11-13). Started in Lagos, Nigeria, at CcHub (https://9jagistland.blogspot.com/2018/11/the-formplus-story-from-cchub-to.html, accessed 2026-11-13). Legal entity Formplus Inc, Delaware (https://www.formpl.us/terms-and-privacy, accessed 2026-11-13). Main buyers in its case studies: schools, nonprofits, small service businesses and field reporting teams (https://www.formpl.us/case-studies, accessed 2026-11-13).

Key files (everything written for Formplus so far; starter-kit files are covered by the folder guide below):

- `context/docs/research/company.md`: products, pricing, entity, origin, funding, team, reviews.
- `context/docs/research/customers.md`: named customers, case studies, testimonials with quotes.
- `context/docs/research/competitors.md`: competitor positioning and pricing.
- `context/docs/research/market.md`: regulation (NDPA, GDPR), admissions cycles, donor reporting, paper forms.
- `context/docs/research/signals.md`: public evidence of buying triggers.
- `context/docs/research/voice.md`: how Formplus describes itself, verbatim.
- `context/icp/icp.md`: ICP in five layers, six segments, NGO test cell, not-a-fit list.
- `context/icp/personas.md`: champion, economic buyer and influencer personas.
- `context/icp/signal-matrix.md`: segment x persona angles, scored buying signals, build order and workflow tracker (v1, work in progress).
- `context/docs/gtm-system.md`: outbound GTM system design, step by step with decisions (v1, outbound not built), plus the inbound HubSpot and Clay path.
- `crm/`: HubSpot CRM design for the schools motion (Week 3, built and tested): [README](crm/README.md), [lifecycle and pipeline](crm/lifecycle-and-pipeline.md), [property dictionary](crm/property-dictionary.md), [workflows](crm/workflows.md), [test results](crm/test-results.md).
- `context/docs/case-studies.md`: every customer story: size, industry, problem, result, quote, source.
- `context/positioning/value-proposition.md`: job, pain, gain and proof per persona.
- `context/positioning/positioning.md`: category, target, alternatives, unique value, positioning statement.
- `context/positioning/competitors.md`: competitor table, where Formplus wins and loses, how to respond.
- `context/messaging/messaging.md`: core message, four pillars with proof, persona angles, words to use and avoid.
- `context/messaging/facts.md`: authorized copy facts (sender placeholders, value prop, claims, 5 named customers, bans). APPROVED 2026-11-13.
- `context/brand-kit/brand.md`: tone of voice and key phrases from Formplus's own copy.
- `output/campaigns/campaign-strategy.md`: 19 ranked campaign ideas with mother intent, tier, volume and difficulty.
- `output/campaigns/workflow-candidates.md`: three candidate workflows; W1 recommended.
- `output/campaigns/google-forms-documents-payments/workflow-spec.md`: W1 spec and copy (3 emails, 2 LinkedIn DMs), COPY-APPROVED 2026-11-13.
- `weekly-priorities/` and `work-log/`: one file per ISO week (latest: `work-log/2026-W49.md`).

Not created yet: brand visuals (logo, colours, fonts), anything in `knowledge-base/learnings/` and `meetings/`.

## How this folder works

- `.claude/skills/`: reusable Claude skills for this repo. Read when a task matches a skill.
- `context/icp/`: ideal customer profiles and personas. Read before any targeting, list building or copy.
- `context/positioning/`: positioning, category and competitor notes. Read before writing messaging or comparisons.
- `context/messaging/`: approved value props, proof points and message house. Read before writing any copy.
- `context/brand-kit/`: voice, tone, visual and naming rules. Read before producing anything customer-facing.
- `context/docs/research/`: raw public-source research with links. Read when you need a fact and its source.
- `knowledge-base/playbooks/`: repeatable GTM processes. Read before running a workflow.
- `knowledge-base/learnings/`: what worked, what failed, and why. Read before planning a new campaign.
- `meetings/`: meeting notes, one file per meeting. Read for decisions and open actions.
- `output/campaigns/`: finished campaign assets and drafts. Read to reuse or update past work.
- `crm/`: HubSpot lifecycle, pipeline, properties and workflows. Read before changing HubSpot or anything that writes to it.
- `n8n/`: n8n workflows. Read n8n/CLAUDE.md before building or changing a workflow.
- `tools/`: scripts and tool configs. Read before calling or building a tool.
- `weekly-priorities/`: one file per ISO week (YYYY-Www.md). Read at the start of every session.
- `work-log/`: one file per ISO week, timestamped entries. Read for recent changes; write after every change.

## Rules

- Cite a public source (URL and access date) for every company fact.
- Never invent numbers. If a figure is unknown, write "unknown" and flag it.
- No em dashes in any copy.
- Ask before sending or publishing anything.
- Log every change in this week's work log (`work-log/YYYY-Www.md`).

## Skills

From the GTM starter kit (`.claude/skills/`). Method docs they read are in `knowledge-base/playbooks/`.

- Research to copy, in order: `campaign-strategy`, `signal-matrix`, `build-workflow-spec`, `campaign-copy`. Visual map: `miro-gtm-flowchart`.
- Clay builds: `build-clay`, `prompt-builder`, `campaign-contract`, `design-clay-table-json`, `import-clay-table`, `save-clay-schema`.
- Clay build guides: `clay-build-plan` turns an approved workflow spec into a step-by-step Clay build guide (Markdown) plus a swimlane flow diagram (PNG). Writes instructions only; it never touches Clay (that is `build-clay`). Its renderer needs Chrome and `pip install selenium`.
- Clay costs and data: `calculate-costs`, `workspace-cost-audit`, `export-tables`. Pre-launch checks: `campaign-qa`.
- Research and deliverability: `crawl4ai`, `agent-browser`, `inbox-placement-test`.
- n8n builds (from czlonkowski/n8n-skills, MIT; see THIRD-PARTY.md): start with `using-n8n-mcp-skills`, which routes to the `n8n-*` specialist skills. They work with the `n8n-mcp` server in `.mcp.json` (docs-only: node search, templates, validation; no access to the n8n instance).

## Tools

GTM stack:

- Clay: account and contact enrichment, signal tables, AI research columns.
- Apollo: prospect and contact data, list building.
- n8n: workflow automation that connects the stack. Live: Clay People table to the Google Sheet lead router (see `n8n/`).
- HubSpot: CRM, the system of record for contacts, companies and deals. Sends signups to Clay by webhook; Clay writes the ICP results back (see `crm/`).
- Instantly: cold email sending and sequencing.
- Notion: read-only mirror of the Context OS, "Formplus GTM OS" (https://app.notion.com/p/418c521cbeb18193854cd6d7faebe3fa). One page per file in `context/` and `output/`, raw research excluded. GitHub is the source of truth: edit the repo files, then re-sync Notion. Connected through the project's Notion MCP (`.mcp.json`).

In this repo (`tools/`):

- `rex/`: unofficial Python SDK for Clay, driven by your browser session. Start with `tools/rex/GETTING_STARTED.md`.
- `crawl4ai/`, `agent-browser/`: install guides for site crawling and browser automation.
