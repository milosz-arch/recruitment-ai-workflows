# 01 — One intake, one shared candidate profile

> Fictional walkthrough. Every organisation, role, note and candidate in this example is invented. This is not a real Granola transcript or a production agent result.

## Input: illustrative hiring-manager briefing

Harbour Example Co (`harbour.example.invalid`) is building an internal data platform for warehouse operations. The team wants a mid-to-senior data platform engineer.

**Hiring manager:** "We need someone who can make unreliable data pipelines reliable. Python, SQL, orchestration, monitoring. Kafka would be great — I originally thought it should be mandatory."

**Recruiter:** "Is Kafka a requirement for the work in the first few months, or a signal that somebody has operated production data systems?"

**Hiring manager:** "The first project is batch ingestion. We might need streaming later. Let's start with Kafka on the initial brief and see what the market looks like."

## Output: ICP v1 (initial working profile)

| Criterion | Initial status | Reason |
|---|---|---|
| Python | Required | Build and maintain ingestion code |
| SQL | Required | Transform and investigate data |
| Production pipeline ownership | Required | Independently diagnose and recover failures |
| Kafka experience | Required in initial search, flagged for review | Initial preferred experience; first project is batch |
| Orchestration and monitoring | Preferred evidence | Understand how to operate the system, regardless of vendor |
| Location | Agreed with hiring manager | Hybrid in a fictional office; no real vacancy |

This is a fictional example of a shared current profile. A job advert, outreach draft, sourcing run and interview scorecard should all refer to this profile rather than make independent assumptions.

The historical workflow used Granola for intake, Claude for the candidate profile and drafts, and Google Drive for working documents. The example uses Markdown instead so it is inspectable without any accounts.

Next: [market feedback](02-market-feedback.md).
