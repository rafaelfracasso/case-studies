# Extrajudicial lakehouse: making BI work on 1 billion+ rows at the TJMT

An open-source lakehouse (Apache Iceberg, Nessie, MinIO, PySpark, Airflow, Trino) for the extrajudicial services data of the Court of Justice of Mato Grosso (TJMT), Brazil. The data lived in SQL Server, and its volume made BI on top of it unworkable. I designed and built the pipeline: hourly incremental ingestion of 36 tables, layered storage, a star schema, and a reconciliation step that checks the data against the source.

> Personal case study by the author. The code is institutional and private; this page has text and diagrams only.

## At a glance

- **Role:** data engineer, main author (ingestion, layers, star schema, reconciliation, orchestration, deployment)
- **Period:** since May 2026, still in active development
- **Stack:** PySpark on OpenShift (Kubernetes), Apache Iceberg, Project Nessie, MinIO, Apache Airflow, Trino
- **Scale:** 36 source tables; 7 of them add up to ~1.1 billion rows, the largest with ~187 million
- **Model:** star schema with 5 fact tables and 8 dimensions
- **Status:** in use; the area's BI runs on the lakehouse, with numbers checked against the source

Sources and dates for each number are in [Results](#results).

## Context and problem

The extrajudicial branch of the court oversees notary and registry offices: the acts they perform, the fees they declare, the security seals they use and the money that flows to court funds. All of that sits in an operational SQL Server database.

The area needed BI on this data, and the database was not built for it:

- **Volume.** Several tables hold hundreds of millions of rows. Analytical queries on the operational database were too heavy to serve dashboards, and the previous approach could not deliver the BI.
- **Freshness.** Users wanted data updated during the day, not a nightly extract. A full copy of tables this size every hour was not an option.
- **Trust.** For financial and fee data, a dashboard that is "roughly right" is not good enough. The numbers had to match the source system, and there had to be a way to show that they did.

## What I built

### Data flow

```mermaid
flowchart LR
    SRC[("Operational SQL Server<br/>36 tables")] -->|"JDBC<br/>incremental via Change Tracking,<br/>full load where it is not available"| B["Raw layer<br/>append-only log of batches"]
    B -->|"apply new batches:<br/>MERGE by primary key,<br/>or rebuild from a snapshot batch"| S["Cleaned layer<br/>current state of each table"]
    S -->|"dimensions refreshed,<br/>facts recomputed by affected month"| G["Consumption layer<br/>star schema: 5 facts, 8 dimensions"]
    G --> T["Trino"]
    T --> BI["BI dashboards"]
    S -.->|"reconciliation<br/>by primary-key range"| SRC

    subgraph Lakehouse["Apache Iceberg tables on MinIO, catalogued in Project Nessie"]
        B
        S
        G
    end

    AF["Apache Airflow<br/>hourly DAG"] -.-> B
    AF -.-> S
    AF -.-> G
```

The pipeline runs as PySpark jobs on OpenShift, submitted and monitored by an hourly Airflow DAG: raw, cleaned, consumption, compaction, then reconciliation. A second source with reference data about people runs on a separate daily DAG.

- **Raw layer as a log of batches.** Each run reads the source's current change version, then pulls exactly the changes between the last watermark and that version. The batch is written as its own partition with an overwrite of that partition only, so rerunning the same batch replaces it instead of appending a copy. Initial loads, expired change history or schema changes in the source produce a full "snapshot" batch.
- **Cleaned layer as current state.** It keeps the last batch it applied and reads only newer ones. A pending snapshot batch rebuilds the table in a single commit; otherwise the batch is merged by primary key, with deduplication by change version before deletes are applied.
- **Consumption layer as a star schema.** Five fact tables (acts performed, fee declarations, financial movements, seal flow, transfers to funds) and eight dimensions (offices, dates, act types, accounts and others). Facts are partitioned by month.
- **Query.** Trino reads the Iceberg tables directly through the Nessie catalogs, and the BI connects to Trino.

### Reconciliation with the source

Counting rows on both sides is not enough when the source keeps changing during the check. The reconciliation step uses the source's own change log to know what the difference should be at that moment.

```mermaid
flowchart TD
    W["Watermark: change version<br/>the lakehouse has applied"] --> R
    R["Split the primary key space<br/>into fixed-size ranges"] --> A["Per range, in the source:<br/>row count and sum of keys now"]
    R --> C["Per range, in the cleaned layer:<br/>row count and sum of keys"]
    R --> D["Per range, from the change log since the watermark:<br/>inserts minus deletes"]
    A --> E{"source now − lakehouse<br/>= inserts − deletes?"}
    C --> E
    D --> E
    E -- "yes" --> OK["Range OK"]
    E -- "no" --> RR{"Did the change log move<br/>during the check?"}
    RR -- "yes" --> RE["Reread the range<br/>(limited retries)"]
    RE --> E
    RR -- "no" --> DIV["Range divergent:<br/>missing, extra or<br/>undeleted rows"]
    RE -.->|"still moving"| UNS["Table marked unstable"]
    OK --> RES[("Results table")]
    DIV --> RES
    UNS --> RES
    DIV --> FAIL["Airflow task fails"]
```

- **Exact, not approximate.** For tables with change tracking, the expected difference comes from the source itself, so the check holds even while users are writing to the database. A delete only counts if the row existed at the watermark; a row inserted and deleted after it was never in the lakehouse.
- **Localized.** A failure points to a key range, not just to "table X is off", which makes the fix a targeted reload instead of a full one.
- **Visible.** Results are stored in a table in the lakehouse, and a divergence fails the DAG run.

## Key decisions and trade-offs

**Incremental by the source's change log, not by timestamps.** The source database has native change tracking on the main tables. Using it gives inserts, updates and deletes, which a "last modified" column would miss for deletes. The cost is operational: when the change history expires before the pipeline reads it, the table needs a full snapshot. That path exists and is automatic, along with a manual tool to inspect and reset a watermark. Tables without change tracking are fully reloaded on each run.

**Reruns must not duplicate data.** Every layer is written so that running the same step twice gives the same result: the raw batch overwrites its own partition, the cleaned layer tracks the last applied batch, and facts are recomputed by whole month and replaced. On the orchestration side, a guard step checks for a job still running from a previous attempt before submitting a new one, and automatic retries of the submit step are off. An earlier retry had started a second concurrent driver and duplicated rows; idempotent writes plus the guard closed that gap.

**Recompute affected months, not the whole fact.** On each run, the pipeline finds which months were touched by new batches or by changes in fully reloaded tables, recomputes those months entirely and replaces them. A safety rule skips a month whose recomputation comes back with less than half of its current rows, and the watermark does not move. A large initial fact load is written on an isolated Nessie branch and merged into the main branch only after it succeeds, so the BI never sees a half-built table.

**One catalog per layer, with Nessie.** Each layer has its own Nessie catalog over MinIO. Branches gave safe initial loads, but they also changed how cleanup must work: Iceberg's own snapshot expiration and orphan-file removal are not aware of Nessie branches, so they are disabled. Compaction runs in the pipeline, and snapshot and file cleanup is left to Nessie's branch-aware garbage collector.

**File layout tuned for the BI, not for the writer.** Facts were first bucketed by office as well as by month. That produced many tiny files per month, and BI loads through Trino spent most of their time opening files. Facts now have one sorted file per month, which kept the pruning benefit without the small-file cost.

## Results

| Metric | Value | Source and date |
| --- | --- | --- |
| Source tables ingested | 36 | Project repository and documentation, Dec 2026 |
| Volume | 7 tables add up to ~1.1 billion rows; largest ~187 million | Project repository and documentation, Dec 2026 |
| Star schema | 5 fact tables, 8 dimensions | Project repository, Dec 2026 |
| Refresh | Hourly | Airflow DAG schedule, Dec 2026 |
| Authorship | 122 commits | Project repository, Dec 2026 |

**Business outcome.** The previous approach could not deliver the area's BI because of the data volume. With the lakehouse, the BI runs on the consumption layer through Trino, and its numbers are checked against the source system by the reconciliation step on every run.

## What didn't work, and limitations

**Cleanup and catalogs do not mix by default.** Early on, enabling Iceberg's automatic metadata cleanup alongside Nessie branches, and recreating a table at the path of a dropped one, left some consumption tables unreadable and they had to be rebuilt. The fixes were structural: every table gets a unique path, and only the branch-aware collector deletes files.

**Time zones.** Dates read from the source were shifted by a day in the consumption layer for values at midnight, because the Spark session and the JDBC driver disagreed on the time zone. The session now runs in UTC end to end, and a separate check compares the consumption layer against the cleaned layer.

**Reconciliation checks keys and volume, not content.** An update that changes a value but keeps the primary key is not caught. Tables without change tracking are only compared by total row count, and a difference there is a warning, not a failure. A content-level check (checksums per range over selected columns) is the natural next step.

## Stack

- **Processing:** PySpark on OpenShift (Kubernetes) via the Spark Operator
- **Table format and catalog:** Apache Iceberg (merge-on-read), Project Nessie, one catalog per layer
- **Storage:** MinIO (S3-compatible object storage)
- **Source:** SQL Server via JDBC, using its native Change Tracking
- **Orchestration:** Apache Airflow (hourly DAG)
- **Query and BI:** Trino
- **Delivery:** Docker images, Kustomize manifests, CI/CD on Azure DevOps

All components above are third-party or open-source products; the pipeline, data model and reconciliation logic are the author's work.

## Note

The lakehouse code is institutional and private, and this repository does not contain any of it. This is a personal account by the author, Rafael Fracasso, and not an official TJMT document. Numbers are as reported on the dates above.
