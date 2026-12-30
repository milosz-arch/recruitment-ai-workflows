# 01 — One intake, one shared candidate profile

> Fictional walkthrough. Every organisation, role, note and candidate in this example is invented. This is not a real Granola transcript or a production agent result.

## Input: illustrative hiring-manager briefing

Harbour Example Co (`harbour.example.invalid`) is building an internal data platform for warehouse operations. The team wants a mid-to-senior data platform engineer.

**Hiring manager:** "We need someone who can make unreliable data pipelines reliable. Python, SQL, orchestration, monitoring. Kafka would be great — I originally thought it should be mandatory."

**Recruiter:** "Is Kafka a requirement for the work in the first few months, or a signal that somebody has operated production data systems?"

**Hiring manager:** "The first project is batch ingestion. We might need streaming later, but it's not essential for the initial project."

## Output: ICP v1 (initial working profile)

| Criterion | Initial status | Reason |
|---|---|---|
| Python | Required | Build and maintain ingestion code |
| SQL | Required | Transform and investigate data |
| Production pipeline ownership | Required | Independently diagnose and recover failures |
| Kafka experience | Initial sourcing filter, flagged for review | Recruiter starts with a narrower search; streaming is not required for the first project |
| Orchestration and monitoring | Preferred evidence | Understand how to operate the system, regardless of vendor |
| Location | Agreed with hiring manager | Hybrid in a fictional office; no real vacancy |

This is a fictional example of the recruiter's internal working profile. The same intake transcript separately feeds the job advert and outreach drafts; those are parallel outputs, not generated from the ICP. The sourcing run uses the ICP, and the interview scorecard uses the current ICP alongside the intake and interview transcript.

The historical workflow used Granola for intake, Claude for the candidate profile and drafts, and Google Drive for working documents. The example uses Markdown instead so it is inspectable without any accounts.

Next: [market feedback](02-market-feedback.md).
