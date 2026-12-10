# Case studies

Write-ups of data and AI projects I built at Grupo Locks (agribusiness) and at the Court of Justice of Mato Grosso (TJMT), Brazil. Each one covers the problem, what I built, the main decisions, results with their sources, and what did not work.

> The code for these projects is private (company or institutional). These pages have text and diagrams only. They are my personal accounts, not official documents of either organization.

## Grupo Locks

| Case study | In one line |
|---|---|
| [Data platform](locks-data-platform/) | Lakehouse on Airflow 3, dlt and Apache Iceberg (S3 Tables): 19 source systems, 832 silver tables, ~240M rows. |
| [Data Hub (MCP)](data-hub-mcp/) | MCP server that answers business questions from human-validated queries, with read-only SQL under each user's own permissions. |
| [LIA, IT support agent](lia-support-agent/) | Co-developed support agent in Microsoft Teams: 935 conversations, 84% ended without an IT ticket. |
| [Data access governance](data-access-governance/) | AD + Keycloak SAML federation and AWS Lake Formation tags: 83 of 100+ data lake users sign in through SSO. |
| [Data status panel](data-status-panel/) | Freshness and bronze/silver/gold lineage per source system, generated from the DAGs themselves. |

## TJMT

| Case study | In one line |
|---|---|
| [IArrecadação](iarrecadacao/) | LLM-assisted court-fee triage: 191,590 cases in the 2026 pilot, status determined for ~88%, US$ 0.11 per case. |
| [Extrajudicial lakehouse](tjmt-extrajudicial-lakehouse/) | Incremental lakehouse on Iceberg, Spark and Airflow that made BI work on 1 billion+ rows, reconciled against the source. |
| [Case-law AI (POC)](case-law-ai/) | Proof of concept: natural-language case-law search, a knowledge graph of 4,522 rulings and a divergence radar with human review. |

## About me

Data engineer, nearly 20 years in software and the last 6 in data. [GitHub profile](https://github.com/rafaelfracasso) · [LinkedIn](https://www.linkedin.com/in/rafaelfracasso) · [Portfolio](https://dataengineer.help/hub/rafaelfracasso)
