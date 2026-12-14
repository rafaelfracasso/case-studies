# Case-law AI at the TJMT: natural-language search, knowledge graph and divergence radar

A proof of concept (POC), running in a test environment, that lets people search the case law of the Court of Justice of Mato Grosso (TJMT), Brazil, in plain language, links appellate judgments by legal thesis, statute and precedent, and flags possible divergences between chambers for human review. I designed and led the POC; the court's case-law unit already uses it in its divergence review sessions.

> Personal case study by the author. The code is institutional and private; this page has text and diagrams only.

## At a glance

- **Role:** designed and led the POC (architecture, ingestion, graph modeling, search, divergence radar, review tool). The retrieval engine is LightRAG, an open-source project by third parties. The legal opinions are written by the court's case-law unit, not by me or by the tool.
- **Period:** since Dec 2025 (first RAG version); knowledge graph and divergence radar built from Jun to Dec 2026
- **Stack:** LightRAG (third-party, open source), Neo4j, PostgreSQL with pgvector, Azure OpenAI, FastAPI, Angular, Airflow, Docker, Python
- **Status:** proof of concept in a test environment, in use by the case-law unit for divergence review and evolving toward a product. **It is not in production.**

## Context and problem

Three gaps motivated the work:

- **Finding precedents depended on guessing keywords.**
- **Judgments were connected only by text.** Two rulings on the same thesis, citing the same statute or the same higher-court precedent, were not linked unless they happened to share wording.
- **There was no mechanism to detect divergence between chambers.** When two chambers decide the same legal question in opposite ways, the court needs to know.

Recent appellate judgments follow a structured summary format set by Brazil's National Council of Justice (CNJ), with explicit sections for the question under discussion and the reasons for deciding. The archive has **~154 thousand** judgments in that format. The POC covers **a few thousand** of them.

## What I built

Three fronts on the same base of judgments.

```mermaid
flowchart LR
    SRC["Court's existing index of judgments<br/>(text + metadata: chamber, rapporteur,<br/>dates, case class)"] --> ING["Ingestion<br/>keeps only the structured CNJ format,<br/>splits the summary into sections"]
    ING --> LR["LightRAG (third-party, open source)<br/>entity and relation extraction via LLM"]
    ING --> META["Metadata kept next to each chunk<br/>(for real filters)"]
    LR --> G[("Neo4j<br/>knowledge graph")]
    LR --> V[("PostgreSQL + pgvector<br/>vectors")]
    PREC["Official precedents<br/>(STF / STJ)"] --> G
    G --> S["1. Natural-language search<br/>vector + graph + reranking"]
    V --> S
    META --> S
    G --> F["2. Judgment card<br/>thesis, statutes, precedents, outcome"]
    V --> R["3. Divergence radar"]
    G --> R
    R --> M["Review tool<br/>(FastAPI + Angular)"]
    M --> H["Case-law unit:<br/>human review and final decision"]
```

### 1. Natural-language search

The user describes the case in plain language and gets an answer that cites the judgments it relies on. Results can be filtered by chamber, rapporteur, date and case class. Under the hood, LightRAG combines vector search, the knowledge graph and a reranking step before the LLM writes the answer.

LightRAG has no native metadata filter on vector search. Instead of editing the upstream code, I stored each judgment's metadata next to its text chunks during ingestion (with a backfill for chunks ingested earlier) and applied the filter outside the upstream core. That keeps the open-source engine upgradeable and makes the filters restrict the sources, not just decorate the answer.

### 2. Knowledge graph and judgment card

During ingestion, an LLM extracts legal theses, statutes and precedents from each judgment, and the structured sections (question under discussion, reasons for deciding, outcome, chamber) go into the graph directly. The graph is linked to the official precedents of the Federal Supreme Court (STF) and the Superior Court of Justice (STJ). From this, each judgment gets a card that summarizes its question, theses, statutes, precedents and outcome.

### 3. Divergence radar and review sessions

```mermaid
flowchart TD
    Q["Question under discussion<br/>of each judgment (vector)"] --> P["Candidate pairs<br/>by similarity above a calibrated threshold"]
    P --> D{"Superseded by a later act?<br/>(retraction, motion for clarification, appeal)"}
    D -- "yes" --> X["Discarded"]
    D -- "no" --> T["LLM triage<br/>tuned to avoid missing a divergence"]
    T --> FT["Check of the full text:<br/>do different facts explain the difference?"]
    FT --> Q2["Review queue"]
    Q2 --> N["Case-law unit reviews the pair<br/>and writes the opinion"]
    N --> OUT["Human decision:<br/>divergence, distinction or no conclusion"]
```

- **Candidate pairs** come from comparing the "question under discussion" section of each judgment.
- **Superseded pairs are discarded** when a later act (a retraction, a motion for clarification or an appeal) changed the outcome, so the unit does not spend time on a divergence that no longer exists.
- **The LLM triage is tuned for recall.** Letting a real divergence slip through costs more than showing the unit a pair that turns out to be a distinction.
- **Review and the final decision are human.** The case-law unit reviews each pair in the review tool and writes the opinion. The tool proposes; it does not decide.

## Key decisions and trade-offs

**Build on an open-source engine, customize outside its core.** LightRAG provides extraction, graph and retrieval. My changes (extraction profile, metadata filters, graph enrichment, radar) live outside the upstream code, so upgrades stay possible.

**Ingest only the structured format.** The graph and the radar depend on the CNJ summary sections. Older judgments without them are left out on purpose: better a smaller corpus with reliable sections than a larger one with guessed ones.

**Recall over precision in triage, with a human at the end.** Since the case-law unit reviews every pair anyway, the automated steps are built to surface candidates, not to make the call.

**Measure cost per call.** Each search records the usage the model API reports and prices it at billed rates, so the search costs below come from real calls.

## Results

| Metric | Value | Source and date |
| --- | --- | --- |
| Judgments in the knowledge graph | 4,522 | POC delivery, 2026-12-02 |
| Graph nodes | 32,413 | POC delivery, 2026-12-02 |
| Vectors in pgvector | 19,245 | POC delivery, 2026-12-02 |
| Official precedents (STF/STJ) linked | 5,354 | POC database, 2026-12-09 |
| Graph extraction cost | US$ 7.90 per 1,000 judgments | Reingestion measurement, 2026-09-10 |
| Pairs in the review tool | 71 in total, 60 in the queue (11 discarded by a later act) | POC database, 2026-12-09 |
| Pairs reviewed by the case-law unit | 29 | POC database, 2026-12-09 |
| Divergences confirmed by human opinion | 22 | POC database, 2026-12-09 |

For context: the archive holds ~154 thousand judgments in the structured format (2026-12-02). The POC covers a few thousand of them.

The 22 confirmed divergences are decisions of the case-law unit, not an accuracy score of the tool. This page does not report a precision figure for the radar.

## What didn't work, and what I learned

**The first threshold found nothing.** The radar started with a similarity cutoff above the 99.9th percentile and found no divergences at all. Recalibrating it to **0.84** surfaced the first real ones. Half of the divergences the unit later confirmed sat below 0.86. A very high cutoff mostly finds near-duplicates, not opposing rulings.

**The model was not the bottleneck.** Four different model configurations made the same five false positives. Swapping models changed nothing; rewriting how the task was framed did. When every model fails the same way, look at the question you are asking.

**A regex was collapsing 35% of the judgments.** A regular expression that split the summary into sections was failing on 35% of the judgments and turning them into junk nodes in the graph. I fixed it, measured the effect and rebuilt the graph. In the same reingestion, I turned off LightRAG's second extraction pass: most judgments fit in a single chunk, and the second pass was rephrasing the same thesis instead of finding new entities. That cut the cost per document in half, to **US$ 7.90 per 1,000 judgments**. At the measured rate of 253 judgments per hour (2,337 judgments for US$ 18.47, 2026-09-10), extracting the graph for the whole structured archive is estimated at about US$ 1.2 thousand and 25 days.

**Search is slow and its cost varies.** Measured on 2026-09-17 with a real question from the case-law unit, in LightRAG's mix mode (graph plus text chunks): **27 to 60 seconds and R$ 0.86 to R$ 2.63 per query**. Short test questions cost R$ 0.26 in naive mode (text chunks only) and R$ 0.64 in mix mode. The same question varied more than twofold between runs, because keyword extraction is not deterministic and changes how much context is assembled. Reranking cuts the context in half and lowers cost, but adds about 15 seconds. **There is no p95 latency figure and no load test yet**, so these numbers describe single queries, not a service under load.

**Limitations.**

- **Coverage.** Search covers a few thousand judgments, not the archive.
- **Pair growth.** Candidate pairs grow roughly with the square of the corpus, so scanning the whole archive at once does not scale in LLM cost; restricting the scan (for example, by chamber) does.

**Next steps.** Extending search to the full archive is already designed: a semantic index built on the court's existing Elasticsearch, with one embedding per judgment summary, at an estimated cost of about R$ 130 in embeddings. A pilot test, comparing recall and response time with the current setup, is still pending.

## Stack

- **Retrieval and graph:** LightRAG (third-party, open source), Neo4j, PostgreSQL with pgvector, reranking
- **AI / LLM:** Azure OpenAI models for extraction, triage and answers; embeddings for search and pair candidates
- **Review tool:** FastAPI, Angular
- **Orchestration and delivery:** Airflow, Docker
- **Language:** Python

## Note

The code is institutional and private, and this repository does not contain any of it. LightRAG is an open-source project by third parties, used here as a component. The legal opinions belong to the court's case-law unit. This is a personal account by the author, Rafael Fracasso, and not an official TJMT document. Numbers are from the proof of concept as reported on the dates above.
