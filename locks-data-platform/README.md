# Grupo Locks data platform: a lakehouse on Airflow 3, dlt and Iceberg

A lakehouse that brings 19 source systems of an agribusiness group into Apache Iceberg tables on Amazon S3 Tables, in bronze, silver and gold layers, with ingestion in dlt and orchestration in Apache Airflow 3. I built it as the data engineer (consultant) at Grupo Locks.

> Personal case study by the author. The code belongs to the company and is private; this page has text and diagrams only.

## At a glance

- **Role:** data engineer (consultant). Design, ingestion, orchestration, data models and platform operation
- **Period:** Grupo Locks, since Aug 2025. The current Airflow 3 codebase was built from Oct to Dec 2026
- **Stack:** Python, SQL, dlt, Apache Airflow 3, Apache Iceberg on Amazon S3 Tables, Amazon Athena, Keycloak, Docker, Azure DevOps
- **Status:** in use at the company

Key numbers (details and dates in [Results](#results)):

- **19** source systems, **59** DAGs
- **832** tables in silver and **107** in gold, about **240 million** rows in silver
- Hourly loads, **99.4%** run success, no table waiting more than **2 h** at the last check

## Context and problem

Grupo Locks is an agribusiness group. Its data lived in ERPs and field systems: SAP Business One (for 10 companies of the group), SQL Server and Firebird databases, and third-party APIs. There was an older data lake, but it was hard to maintain and hard to govern.

Three problems drove the project:

- **Too many sources, no common path.** Each system had its own way in, so adding a source or fixing a load meant special-case work.
- **No answer to "is this number current?".** When a report looked wrong, nobody could say whether the load, the cleaning step or the business model had stopped.
- **Access was hard to control.** Who could read what was not visible in one place. (The access side is its own case study: [data access governance](../data-access-governance/).)

The goal: one platform with one set of conventions, where a new source follows the same path as the others and every table's state can be measured.

## What I built

### Layers and flow

```mermaid
flowchart LR
    subgraph Sources["19 source systems"]
        ERP["ERP<br/>(SAP Business One, 10 companies)"]
        DB["Relational databases<br/>(SQL Server, Firebird)"]
        API["Third-party APIs"]
    end

    subgraph Airflow["Apache Airflow 3 (SSO via Keycloak)"]
        ING["Ingestion DAGs<br/>(dlt)"]
        SIL["Silver DAGs"]
        GLD["Gold DAGs"]
        OPS["Operations DAGs"]
    end

    subgraph Lakehouse["Apache Iceberg on Amazon S3 Tables"]
        B[("Bronze<br/>raw copies")]
        S[("Silver<br/>cleaned, typed")]
        G[("Gold<br/>models by domain")]
    end

    ERP --> ING
    DB --> ING
    API --> ING
    ING --> B
    B --> SIL --> S
    S --> GLD --> G
    G --> Q["Amazon Athena"]
    Q --> BI["BI, automations,<br/>AI tools"]
    OPS -.->|"freshness, maintenance"| Lakehouse
```

- **Ingestion with dlt.** Ingestion DAGs use dlt (an open source Python library) to pull from each source and write bronze tables in Iceberg.
- **Silver and gold as declared models.** Silver cleans and types each source table. Gold builds business models by domain: HR, costs, purchasing, finance, inventory and sales. Both layers are described as YAML models that the DAGs read, instead of one hand-written task per table.
- **Orchestration in Airflow 3.** DAGs are split by role: ingestion, silver, gold and operations. Sign-in to Airflow goes through the company's Keycloak (SSO).
- **Consumption through Athena.** BI, automations and AI tools read through Amazon Athena.

### DAG conventions checked in CI

Names, tags and Airflow assets follow fixed patterns, and the CI pipeline rejects a DAG that breaks them.

```mermaid
flowchart TD
    DEV["New or changed DAG"] --> CI{"CI checks:<br/>name pattern, tags, assets"}
    CI -- "fails" --> FIX["Rejected before deploy"]
    CI -- "passes" --> DEP["Deployed to Airflow 3"]
    DEP --> META["Names, tags and assets<br/>describe source, layer and table"]
    META --> LIN["Lineage generated<br/>bronze to silver to gold"]
    META --> PANEL["Data status panel:<br/>new systems appear on their own"]
```

Because the metadata is reliable, lineage and the [data status panel](../data-status-panel/) are generated from the DAGs themselves. A new source system shows up in the panel without anyone registering it by hand.

### Operation

Two operational problems shaped how the platform measures itself and how it stays cheap to run.

**When did this table really load?** The obvious answer, the modification time of the data files, is wrong for Iceberg: a load can reuse existing files, so a file's timestamp does not tell you when the last load happened. The reliable time is the commit of the Iceberg snapshot. Freshness per table is computed from snapshot commits and stored in an operations table inside the lakehouse, which the status panel reads.

**The cost of small files.** Continuous ingestion produces many snapshots and small files. One single table had piled up thousands of snapshots and was generating about 40 million S3 GET requests per day. I built scheduled maintenance: Amazon EventBridge starts an AWS Step Functions workflow that discovers the tables in the Glue catalog on each run and has AWS Lambda functions run Athena's native `OPTIMIZE` (bin-pack) and `VACUUM` on about 550 Iceberg tables. It runs 8 tables in parallel, and a failure on one table does not stop the others. Using Athena's native commands avoided running a cluster only for maintenance.

## Key decisions and trade-offs

**dlt for ingestion instead of custom extractors.** dlt handles schema inference, incremental state and writing to the destination, so each new source is mostly configuration. The trade-off is depending on a third-party library's behavior for schema changes and incremental state, and working within what it supports.

**Iceberg on S3 Tables.** Iceberg gives snapshots, schema evolution and table maintenance commands, and S3 Tables keeps the storage managed by AWS. The trade-off is that Iceberg's small-file and snapshot growth has to be managed actively, which is why the maintenance workflow exists.

**Conventions enforced by CI, not by review.** Checking DAG names, tags and assets automatically is more rigid than a style guide, and it occasionally rejects a DAG for a naming detail. In return, lineage and monitoring can be generated with no manual registry, and that registry is the thing that usually goes stale.

**Declared models over hand-written tasks.** Silver and gold models are YAML files read by the DAGs. That keeps 800+ silver tables manageable without one hand-written task each. The cost is that anything the model format does not support needs a change to the framework, not just a new file.

**Measure freshness from snapshot commits.** File timestamps were simpler to read but gave wrong answers. Snapshot commit time is the one signal that matches "data from the source arrived here".

## Results

| Metric | Value | Source and date |
| --- | --- | --- |
| Source systems | 19 | Platform survey, 2026-12-10 |
| SAP Business One companies in the lakehouse | 10 | Platform survey, 2026-12-10 |
| Tables | 832 in silver (23 namespaces), 107 in gold (6 namespaces) | Lakehouse operations table, 2026-12-10 |
| Rows | ~240 million in silver, ~24 million in gold | Lakehouse operations table, 2026-12-10 |
| DAGs | 59 (35 ingestion, 17 silver, 4 gold, 3 operations) | Repository, 2026-12-07 |
| Declared models | 955 YAML models (848 silver, 107 gold) | Repository, 2026-12-10 |
| Load cadence | Hourly or more often | DAG schedules |
| Run success | 99.4% (501 of 504 runs) | Panel data, 2026-12-01 to 2026-12-07 |
| Pipeline freshness | 93% of tables up to date; no wait above 2 h | Panel snapshot, 2026-12-07 |
| Gold coverage | 107 of 107 gold tables loaded on the day measured | Lakehouse operations table, 2026-12-10 |
| Run duration | ~5 min median, ~25 min p90 | Panel data, 2026-12-07 |
| Iceberg maintenance | ~550 tables, 8 in parallel | Maintenance job configuration, Dec 2026 |
| Development pace | 214 commits in 7 weeks | Airflow 3 repository, 2026-10-22 to 2026-12-10 |

Loads run every hour or more often, and freshness is measured per table instead of assumed.

## What didn't work, limitations and next steps

**"Late" was the wrong signal at first.** An early freshness flag marked tables as late during normal load cycles and after compaction snapshots, which made it useless as an alert. Freshness is now measured as the wait since the oldest unprocessed change, not as the age of a table, and the results above use that measure. The details are in the [data status panel](../data-status-panel/) case study.

**No savings figure for maintenance.** The maintenance project was motivated by a measurement (about 40 million GETs per day on one table), but I did not measure the cost after it. I report the cause, not a saving.

**Not measured yet.** Several numbers people usually ask for are not measured, so they are not here:

- Bronze volume: the read role used for the survey does not see every bronze namespace, and counting rows would be expensive.
- Size in bytes: only a rough extrapolation exists.
- New rows per day: partition rewrites inflate the "added records" figure Iceberg reports.
- Query usage per day and per user, and run success over a long window.

**Next steps.** Close those gaps with sources that already exist: Athena query history, CloudTrail audit data and the Airflow 3 API.

## Stack

- **Language:** Python, SQL
- **Ingestion:** dlt (open source)
- **Orchestration:** Apache Airflow 3 with SSO via Keycloak
- **Storage and tables:** Apache Iceberg on Amazon S3 Tables, AWS Glue catalog
- **Query:** Amazon Athena
- **Operations:** Amazon EventBridge, AWS Step Functions, AWS Lambda (Iceberg `OPTIMIZE` and `VACUUM`)
- **Delivery:** Docker, CI/CD on Azure DevOps with DAG convention checks

## Note

The platform code belongs to Grupo Locks and is private; this repository does not contain any of it. This is a personal account by the author, Rafael Fracasso, and not an official Grupo Locks document. Numbers are as measured on the dates above.
