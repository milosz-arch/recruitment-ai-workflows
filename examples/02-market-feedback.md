# 02 — Feed the market back into the ICP

> Fictional sourcing observations, not live Metaview output.

Imagine the initial Metaview search returns these three profile types. The recruiter examines the underlying evidence, rather than treating an AI-generated rating as a decision.

| Candidate alias | Evidence in the fictional profile | Question |
|---|---|---|
| A | Python and SQL; owned scheduled pipelines, on-call recovery; Airflow | No stated Kafka experience |
| B | Kafka and Python in a project description | Production ownership and SQL unclear |
| C | Analysed data with SQL; no evidence of pipeline ownership | Core requirement missing |

The interesting issue is Candidate A. Their experience is close to the problem the business actually needs to solve. The initial Kafka filter would exclude them.

## Refine the sourcing profile

The intake already established that streaming is not essential for the first project. Market feedback highlights the cost of making Kafka an initial sourcing filter. In this fictional example, the ICP is refined to treat Kafka as preferred, and Metaview runs the search again. The ICP is the recruiter's working document; the hiring team does not approve each iteration.

## Version change

| Criterion | ICP v1 | ICP v2 | Reason |
|---|---|---|---|
| Python | Required | Required | Core requirement unchanged |
| SQL | Required | Required | Core requirement unchanged |
| Production pipeline ownership | Required | Required | Core requirement unchanged |
| Kafka | Initial sourcing filter, flagged for review | Preferred | Market feedback; not essential for the initial project |
| Orchestration/monitoring | Preferred evidence | Preferred evidence | Unchanged |

The source, reason and version change are saved with the current profile. The next sourcing pass starts from ICP v2. The recruiter then reviews the resulting profiles and approves candidates for transfer to LinkedIn Recruiter.

Candidate B still needs clarification. An unknown is not a confirmed match or a rejection.

Next: [updated search and handover](03-search-handover.md).
