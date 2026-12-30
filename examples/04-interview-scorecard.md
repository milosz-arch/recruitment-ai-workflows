# 04 — Interview evidence against the current brief

> Fictional transcript excerpt, scorecard and reviewer notes. No real candidate transcript, Asana data or production agent output.

After the recruiter approves Candidate A, an agent transfers their profile to LinkedIn Recruiter. The recruiter reaches out, the candidate books via the Calendly link and the recruiter conducts the interview. The scorecard draft uses the current ICP (v2), original intake and interview transcript together.

## Illustrative interview notes

- **Interviewer:** "Tell me about a pipeline failure you handled."
- **Candidate:** "A scheduled ingestion job was repeatedly failing after the upstream schema changed. I isolated the failing stage, added a schema check and introduced alerts and a controlled backfill."
- **Interviewer:** "What did you use to implement the fix?"
- **Candidate:** "Python for validation and SQL for checking the output. Airflow managed the scheduled runs."
- **Interviewer:** "Any hands-on streaming experience?"
- **Candidate:** "Not in production."

## Draft scorecard

| ICP v2 criterion | Evidence from the interview | Draft observation |
|---|---|---|
| Python | Describes validation implemented in Python | Relevant example; implementation depth unverified |
| SQL | Describes checking ingested output with SQL | Relevant example; complexity not established |
| Production pipeline ownership | Describes diagnosing failure, adding a guard and backfilling | Positive evidence of operating a pipeline |
| Orchestration/monitoring | Airflow runs and alerting | Relevant |
| Kafka | Explicitly reports no production streaming work | Preferred, not a blocking criterion |

**Recruiter review:** The candidate gave a concrete failure-recovery example. Next technical interview should verify how they wrote the validation and handled backfill correctness. Lack of Kafka is not a reason to block progress under ICP v2. Human reviewers decide whether to move forward.

The draft is evidence preparation, not a hiring decision. In the actual workflow Claude drafted scorecards in Asana, and the recruiter added their judgment. Here the example is an inspectable Markdown document.

[Back to the workflow overview](../README.md).
