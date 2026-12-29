# 02 — Feed the market back into the ICP

> Fictional sourcing observations, not live Metaview output.

Imagine the initial Metaview search returns these three profile types. The recruiter examines the underlying evidence, rather than treating an AI-generated rating as a decision.

| Candidate alias | Evidence in the fictional profile | Question |
|---|---|---|
| A | Python and SQL; owned scheduled pipelines, on-call recovery; Airflow | No stated Kafka experience |
| B | Kafka and Python in a project description | Production ownership and SQL unclear |
| C | Analysed data with SQL; no evidence of pipeline ownership | Core requirement missing |

The interesting issue is Candidate A. Their experience is close to the problem the business actually needs to solve. The initial Kafka filter would exclude them.

## Human calibration decision

The recruiter brings this observation back to the hiring manager. In this example, the hiring manager confirms that streaming experience isn't required for the first project. The team agrees to move Kafka from required to preferred.

## Version change

| Criterion | ICP v1 | ICP v2 | Who decided |
|---|---|---|---|
| Python | Required | Required | Hiring manager and recruiter |
| SQL | Required | Required | Hiring manager and recruiter |
| Production pipeline ownership | Required | Required | Hiring manager and recruiter |
| Kafka | Required, flagged for review | Preferred | Hiring manager and recruiter |
| Orchestration/monitoring | Preferred evidence | Preferred evidence | Unchanged |

The source, reason and version change are saved with the current profile. The next sourcing pass starts from ICP v2; it does not quietly remove criteria or assume changing the brief is within the agent's authority.

Candidate B still needs clarification. An unknown is not a confirmed match or a rejection.

Next: [updated search and handover](03-search-handover.md).
