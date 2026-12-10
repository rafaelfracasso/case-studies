# Data Hub: an MCP server for asking the lakehouse questions in plain language

An MCP (Model Context Protocol) server that answers business questions about Grupo Locks' lakehouse with human-validated queries first, and read-only SQL under each user's own permissions when no curated answer exists. I designed and built it as a data engineer (consultant) at Grupo Locks, an agribusiness group in Brazil.

> Personal case study by the author. The code belongs to the company and is private; this page has text and diagrams only.

## At a glance

- **Role:** designer and sole author of the server and the curation interface (commit authorship is mine)
- **Period:** server built from Aug to Nov 2026; curation interface from Sep to Nov 2026
- **Stack:** Python, MCP, Amazon Athena, Keycloak (OIDC), PostgreSQL, Docker, Azure DevOps
- **Status:** running on top of the lakehouse, with **119** active golden queries, **45** glossary terms and **29** usage warnings (2026-12-10)

## Context and problem

Grupo Locks has a lakehouse on AWS (Apache Iceberg on Amazon S3 Tables, queried through Amazon Athena) that brings together 19 source systems, from ERPs to field systems. Access is governed by AWS Lake Formation, with per-area roles federated from the corporate Active Directory through Keycloak.

Two problems remained:

- **Business people depended on IT for every question.** The data was there, but getting an answer meant asking someone who knew the tables and could write SQL.
- **Generic AI tools on top of the data would be a risk.** An assistant with broad access to the lake would ignore the permission model that had just been put in place, and a model writing SQL from scratch can return a confident, wrong number.

The goal was a way to ask the lakehouse questions in natural language that respects each person's access and prefers answers someone has already checked.

## What I built

The Data Hub is an MCP server. Any MCP-capable AI client can connect to it, log the user in, and call its tools. It has more than 20 tools, grouped roughly as:

- **Answering:** route a question to a golden query, run it, or fall back to read-only SQL
- **Discovery:** browse the data catalog, look up glossary terms, read usage warnings attached to tables and metrics
- **Output:** produce a PDF report of a result

A separate web service handles curation: that is where golden queries, glossary terms and warnings are written, reviewed and switched on or off.

### How a question is answered

```mermaid
flowchart TD
    U["User asks a question<br/>in an MCP client"] --> A["OIDC login (Keycloak)"]
    A --> R["Router: BM25 search<br/>over golden queries"]
    R --> L["Supporting LLM checks the match<br/>and extracts parameters"]
    L -- "high confidence,<br/>all parameters present" --> G["Run the golden query<br/>(human-validated SQL)"]
    L -- "high confidence,<br/>parameter missing" --> Q["Ask the user<br/>for the missing value"]
    Q --> L
    L -- "no confident match" --> S["Read-only SQL on Athena<br/>under the user's own AWS role"]
    G --> AN["Answer + glossary terms<br/>+ usage warnings"]
    S --> AN
    AN --> AU[("Audit log:<br/>who asked what, which path ran")]
```

- **Golden queries first.** A golden query is SQL written and validated by a person for a known business question, with named parameters (period, company, and so on). The router ranks candidates with BM25 over the curated question text, and a supporting LLM confirms the match and pulls parameter values out of the question. The query only runs when confidence is high.
- **Ask instead of guess.** If the question matches a golden query but a required parameter is missing, the server asks for it rather than picking a default.
- **Read-only fallback.** When there is no confident curated answer, the client can run read-only SQL on Athena. That SQL runs under the user's own AWS role, so Lake Formation permissions apply as they would for that person anywhere else: the server never sees more than the person asking.
- **Context with every answer.** Glossary terms and usage warnings travel with the result, so a number comes with its definition and its known caveats.
- **Audit.** Every question is logged with the user and the path it took (golden query, clarification or fallback).

### Components

```mermaid
flowchart LR
    C["MCP clients"] --> MCP["Data Hub MCP server<br/>(Python, 20+ tools)"]
    MCP --> KC["Keycloak<br/>(OIDC)"]
    MCP --> CUR[("Curated content:<br/>golden queries, glossary,<br/>warnings")]
    MCP --> AUD[("Audit log")]
    MCP --> ATH["Amazon Athena<br/>user's own AWS role"]
    ATH --> LH[("Lakehouse<br/>Iceberg on S3 Tables,<br/>Lake Formation")]
    MCP --> PDF["PDF rendering service"]
    WEB["Curation web interface<br/>(separate service)"] --> CUR
    WEB --> KC
```

## Key decisions and trade-offs

**Curated answers before generated SQL.** Text-to-SQL on a lake with hundreds of tables is good at producing plausible queries and bad at telling you when they are wrong. Putting human-validated queries first means the most common questions get an answer someone has checked. The trade-off is curation effort: every golden query is work for a person, and coverage grows only as fast as the curation does.

**BM25 for retrieval, an LLM only to confirm.** The first pass is lexical search, which is cheap, predictable and easy to debug: when a question routes to the wrong query, you can see why. The LLM is used to confirm the match and extract parameters, not to choose freely among all queries, and a low-confidence result does not execute. This costs some recall (a question phrased very differently from the curated text may miss its golden query and fall back to SQL), in exchange for fewer wrong answers delivered with confidence.

**The user's permissions, not the server's.** The fallback SQL runs under the AWS role of the person asking. The alternative, a service account with broad read access, would have been simpler to build but would have bypassed the Lake Formation model. With this design, adding the Data Hub did not create a new path to data anyone was not already allowed to see.

**Read-only by construction.** The fallback path is restricted to read-only SQL. The server is a way to read the lakehouse, not to change it.

**Curation as a separate service.** The interface where people write and review golden queries runs apart from the MCP server. Curators need a web interface to write and review content; MCP clients need a small, stable tool surface. Keeping them apart let each change on its own schedule.

**Warnings as data.** Some tables have known traps: a column that means something different from what its name suggests, a metric that needs a filter to be correct. Instead of hoping people remember, those caveats are stored as usage warnings and returned with the data.

## Results

| Metric | Value | Source and date |
| --- | --- | --- |
| Active golden queries | 119, all on the lakehouse | Curation data, 2026-12-10 |
| Glossary terms | 45 | Curation data, 2026-12-10 |
| Usage warnings | 29 | Curation data, 2026-12-10 |
| Tools exposed | More than 20 | Server code |
| Server code size | ~9.9k lines of Python, 53 test files | Server repository |
| Commit history | 129 commits on the server (2026-08-26 to 2026-11-24); 138 on the curation interface (2026-09-02 to 2026-11-26) | Repositories |

The curation interface lists 140 golden queries in total; 119 of them are active, and that is the number used here.

## What didn't work, and what I learned

**An authorization error that was not an authorization problem.** At one point the MCP server returned an authorization error that looked like a permissions or token problem. The real cause was elsewhere: a WAF rule was blocking a server-to-server call from the MCP server to Keycloak, so the failure surfaced as authorization even though nothing was wrong with the user's access. The root cause and the logged reason for the token rejection were documented, so the next failure of this kind can be traced faster. The lesson: when an identity check fails, look at the network path between services before the permission model.

**Coverage is bounded by curation.** The golden-query path is only as good as the set of curated questions. Anything outside it falls back to generated SQL, which is permission-safe but not validated. Growing the curated set, and using the audit log to see which questions fall back most often, is the main lever.

**Usage is not measured yet.** The audit log records every question, but I have not yet turned it into usage metrics (questions per day, share answered by golden queries versus fallback). Without that, I can describe what the system does but not how much it is used, so this page reports no usage numbers.

**Next steps.** Measure the golden-query hit rate from the audit log and use the questions that fall back to SQL to decide what to curate next.

## Stack

- **Server:** Python, Model Context Protocol (MCP), 20+ tools, automated tests
- **Retrieval and AI:** BM25 over curated questions, a supporting LLM (Gemini)
- **Data:** Amazon Athena over Apache Iceberg (Amazon S3 Tables), AWS Lake Formation
- **Identity:** Keycloak (OIDC), per-user AWS roles federated from Active Directory
- **Storage:** PostgreSQL
- **Reports:** PDF rendering with Gotenberg (open source, third party)
- **Delivery:** Docker, CI/CD on Azure DevOps

## Note

The Data Hub code belongs to Grupo Locks and is private; this repository does not contain any of it. This is a personal account by the author, Rafael Fracasso, and not an official Grupo Locks document. Numbers are as reported on the dates above.
