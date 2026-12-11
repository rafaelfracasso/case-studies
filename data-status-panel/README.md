# Data status panel: freshness and lineage for the Grupo Locks lakehouse

A web page that shows, for each source system, whether its data arrived, where it stopped and how old the data that reached BI is, following the path from bronze to silver to gold. Lineage and system list are generated from the Airflow DAGs, so nothing is registered by hand. I built it as the data engineer (consultant) at Grupo Locks.

> Personal case study by the author. The code belongs to the company and is private; this page has text and diagrams only.

## At a glance

- **Role:** data engineer (consultant). Author of the panel: data collection, rules and front end
- **Period:** Grupo Locks, since Aug 2025. The panel was built from Nov to Dec 2026
- **Stack:** React, TypeScript, Python, Amazon Athena, Apache Airflow 3 REST API
- **Status:** in use at the company

Key numbers (details and dates in [Results](#results)):

- More than **900** tables monitored
- **93%** of tables up to date in the snapshot of 2026-12-07, with no wait above 2 hours
- Alert thresholds: amber above **2 h**, red above **6 h**

## Context and problem

The [Grupo Locks data platform](../locks-data-platform/) moves data from 19 source systems through bronze, silver and gold layers in Apache Iceberg. When a BI report showed an old number, nobody could tell where the problem was. The load from the source could have failed. The silver step could be behind. The gold model could be waiting for something else. Answering meant opening Airflow, checking DAG runs one by one and querying table metadata by hand.

What was missing was one view of pipeline health that answers three questions per source system:

1. Did the data arrive?
2. If it stopped, at which layer?
3. How long has the data at the end of the path been waiting?

And it had to stay correct as systems were added, without a list someone has to keep up to date.

## What I built

### Where the data comes from

```mermaid
flowchart LR
    subgraph Airflow["Apache Airflow 3"]
        DAGS["DAG definitions<br/>names, tags, assets"]
        RUNS["Run state<br/>(REST API)"]
    end

    subgraph Lakehouse["Lakehouse"]
        OPS[("Operations table:<br/>freshness per table,<br/>from Iceberg snapshot commits")]
    end

    DAGS --> LIN["Lineage builder<br/>bronze to silver to gold to destinations"]
    RUNS --> STATE["Run state per DAG"]
    OPS --> FR["Freshness per table<br/>(via Athena)"]

    LIN --> JSON["Generated panel data"]
    STATE --> JSON
    FR --> JSON
    JSON --> UI["Panel<br/>(React, TypeScript)"]
```

The panel joins three sources:

- **Lineage from the DAGs.** The data platform enforces naming, tag and asset conventions on every DAG in CI. The panel reads those definitions and builds the path for each source system: bronze, silver, gold and the destinations that read from gold. A new source system appears in the panel as soon as its DAGs exist.
- **Freshness from the lakehouse.** An operations table inside the lakehouse stores freshness per table. It is based on the commit time of Iceberg snapshots, not on file modification times, because a load can reuse existing data files and their timestamps say nothing about when the last load happened. The panel reads it through Amazon Athena.
- **Run state from Airflow 3.** The Airflow REST API gives the state of the latest runs, so the panel can tell "waiting for the next cycle" apart from "the DAG failed".

### What a person sees

For each source system the panel shows the trail, the age of the data at each step and a color.

```mermaid
flowchart LR
    SRC["Source system"] --> B["Bronze"]
    B --> S["Silver"]
    S --> G["Gold"]
    G --> D["Destinations<br/>(BI, automations)"]

    W{"Wait since the oldest<br/>unprocessed change<br/>in the previous layer"}
    W -- "up to 2 h" --> OK["Green"]
    W -- "2 h to 6 h" --> AM["Amber"]
    W -- "above 6 h" --> RD["Red"]
    F["DAG failure"] --> CUT["Trail cut:<br/>failure propagates downstream"]
```

- **Waits, not ages.** Each step is colored by how long the oldest change from the previous layer has been waiting to be processed: amber above 2 hours, red above 6 hours.
- **Failure propagation.** A failed DAG cuts the trail at that step and marks everything downstream as affected, so a stale gold table points back to the step that actually broke.
- **Discovery.** Systems, tables and paths are discovered from the DAGs and the lakehouse, with no manual registry.

## Key decisions and trade-offs

**Generate lineage from the DAGs instead of maintaining it.** A hand-kept lineage map goes stale the first time someone adds a source in a hurry. Generating it from DAG definitions only works because the platform checks DAG conventions in CI. The trade-off is coupling: the panel depends on those conventions, and a DAG outside them would be invisible. CI enforcement is what keeps that risk small.

**Snapshot commit time as the load time.** File modification time was easy to read and wrong. The Iceberg snapshot commit is the moment data actually landed in the table, so it is what freshness is measured from.

**Measure the wait, not the age of the table.** See "the false delay" below. This was the decision that made the panel trustworthy.

## The false delay

The first version had a "late" flag per table. It fired all the time: during normal load cycles (a table waiting for its next scheduled run looked late), and after compaction, because maintenance writes new Iceberg snapshots that changed what the rule was comparing. A panel that is always partly red teaches people to ignore red.

The fix was to change the question. Instead of "how old is this table?", the rule now asks "how long has the oldest change in the previous layer been waiting to be processed here?". A table that is between scheduled runs, with nothing new upstream, is not waiting for anything, so it is not late. Thresholds of 2 hours (amber) and 6 hours (red) apply to that wait. Only a DAG failure cuts the trail.

The same lesson carried into how the platform reports itself: freshness in the data platform case study is reported as the wait since the oldest unprocessed change, not with the old flag, which was never a service level.

## Results

| Metric | Value | Source and date |
| --- | --- | --- |
| Tables monitored | More than 900 | Panel, Dec 2026 |
| Tables up to date | 93% | Panel snapshot, 2026-12-07 |
| Longest wait | No wait above 2 hours | Panel snapshot, 2026-12-07 |
| Alert thresholds | Amber above 2 h, red above 6 h | Panel rules |
| Freshness source | Operations table with 2,489 rows | Engineering answer, 2026-11-27 |
| Development | 34 commits | Panel repository, 2026-11-13 to 2026-12-10 |

Beyond the numbers, the result is one place to answer "is this data current, and if not, where did it stop?", with new source systems showing up without anyone registering them.

## What didn't work, limitations and next steps

**The first freshness rule was wrong.** As described above, the original "late" flag measured the wrong thing and fired on normal cycles and on compaction. It took a rewrite of the rule, not a threshold tweak, to fix it.

**A snapshot, not a history.** The 93% figure is one snapshot (2026-12-07). The panel shows current state; it does not yet keep a long history of freshness, so I cannot report a trend or an availability figure over months.

**Depends on the conventions.** Discovery only sees DAGs that follow the platform's naming, tag and asset patterns. CI enforces them for the platform's DAGs, but anything loaded outside Airflow would not appear.

**Next steps.** Keep a history of the panel data, so freshness and run success can be reported over long windows instead of as a single snapshot.

## Stack

- **Front end:** React, TypeScript
- **Data collection:** Python
- **Sources:** Apache Airflow 3 REST API (run state), DAG definitions (lineage), Amazon Athena over an Iceberg operations table (freshness)
- **Table format:** Apache Iceberg (snapshot commit times)

## Note

The panel code belongs to Grupo Locks and is private; this repository does not contain any of it. This is a personal account by the author, Rafael Fracasso, and not an official Grupo Locks document. Numbers are as measured on the dates above.
