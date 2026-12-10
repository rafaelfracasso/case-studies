# IArrecadação: LLM-assisted court-fee triage at the TJMT

An AI tool that reads court case documents and separates cases with a fee waiver from cases with court fees to collect, so the team only handles what the tool cannot resolve. I designed and built it end to end at the Court of Justice of Mato Grosso (TJMT), Brazil.

> Personal case study by the author. The code is institutional and private; this page has text and diagrams only.

## At a glance (2026 pilot)

- **191,590** cases analyzed, **~1.3M** documents read
- Status determined (fee waiver or fees due) for **~88%** of cases
- **~640** cases per business day, peak of **2,938** in one day
- **28.6 s** average per case (median 18.8 s), **US$ 0.11** per case analyzed

Sources and dates for each number are in [Results](#results-2026-pilot).

## Context and problem

Before a case is archived, someone has to answer a simple question: does anyone owe court fees? The court's fee collection and archiving unit answered it case by case, reading the records to tell a fee waiver apart from fees to collect.

Three things made this hard to sustain:

- **The queue kept growing.** Cases arrived faster than people could read them.
- **Fees could expire.** Part of the fees due ran the risk of the statute of limitations while the case waited in line.
- **Most of the effort went to cases with nothing to collect.** The majority of cases had a fee waiver, so most reading time ended in "no fees due". The pilot confirms this: about 63% of the analyzed cases were classified as fee waivers.

The goal was not to replace the analysts. It was to take the repetitive reading off their desk and leave them the cases that need judgment.

## What I built

I was the author end to end: architecture, the analysis pipeline, the API and CLI, the data model, observability, CI/CD and containers.

### How a case flows through the tool

The tool does not run OCR itself. Document text comes already extracted from the case-management data source, so the pipeline starts from text and spends its effort on reading, not on image processing.

```mermaid
flowchart TD
    A["Case documents<br/>(petitions, decisions, orders, judgments)"] --> B["Text already extracted by OCR<br/>in the case-management data source"]
    B --> C{"Rule checks:<br/>valid documents?<br/>legally exempt case class?"}
    C -- "no valid documents" --> H["No analysis:<br/>flagged for the team"]
    C -- "legally exempt class" --> R["Result: fee waiver"]
    C -- "ok" --> D["Select relevant passages<br/>(keyword-based chunking)"]
    D --> E["Two LLMs classify independently:<br/>fee waiver or fees due"]
    E -- "models agree" --> R2["Result: waiver or fees due<br/>+ supporting passages"]
    E -- "models disagree" --> F["Second round: each model<br/>sees both answers"]
    F -- "agree" --> R2
    F -- "still disagree" --> G["Tie-break call"]
    G -- "conclusive" --> R2
    G -- "inconclusive" --> H
    D --> V["LLM extracts the value of the claim"]
    V --> R2
    R --> S[("Results store")]
    R2 --> S
    H --> Q["Human review queue"]
    S --> DB["Dashboards"]
```

A few points about the flow:

- **Cheap checks first.** Cases without usable documents and case classes that are exempt by law are settled before any model call.
- **Decisions before petitions.** When there are judicial decisions, the models read them, because a decision that grants, denies or revokes a waiver is what counts. When there are none, the tool falls back to the initial petition and checks whether a waiver was requested.
- **Evidence with every answer.** Results store the passages the models relied on and, where found, the documents that granted, denied or revoked the waiver, so a reviewer can check the reasoning without rereading the whole case.
- **Value of the claim.** The same pipeline reads the case and extracts the value of the claim, including changes over the life of the case, so it can be compared with the value recorded in the case-management data.

### Architecture

The code follows a hexagonal (ports and adapters) layout. Business rules, including per-case-type flows (civil, criminal, tax enforcement, small claims, appeals and others), live in the domain layer and do not know which model, database or interface is in use.

```mermaid
flowchart LR
    subgraph Interfaces
        API["REST API<br/>(FastAPI)"]
        CLI["CLI"]
        W["Background worker"]
    end

    subgraph Core["Application and domain"]
        UC["Use cases"]
        DOM["Domain rules<br/>per case-type flows"]
        P(("Ports"))
    end

    subgraph Adapters
        L1["LLM adapter:<br/>Claude Sonnet via AWS Bedrock"]
        L2["LLM adapter:<br/>GPT via Azure OpenAI"]
        SRC["Case data source adapter<br/>(metadata + document text)"]
        PG["PostgreSQL adapter<br/>(results, queue, cache, history)"]
        OBS["Observability adapter"]
    end

    API --> UC
    CLI --> UC
    W --> UC
    UC --> DOM
    UC --> P
    P --> L1
    P --> L2
    P --> SRC
    P --> PG
    P --> OBS

    OBS --> LF["Langfuse<br/>LLM traces, prompts, cost"]
    OBS --> ES["Elasticsearch<br/>structured logs"]
    PG --> QS["Qlik Sense<br/>dashboards"]

    CI["CI/CD pipeline<br/>tests, code analysis, container images"] -.-> Interfaces
```

- **Three entry points, one core.** The CLI analyzes one or more cases on demand. The API receives batches and puts them in a queue in PostgreSQL. A background worker pulls from the queue and runs the analysis. All three call the same use cases.
- **Incremental work.** Results and synchronization state are cached, so a case is only reanalyzed when its documents change.
- **Delivery.** API and worker ship as container images built by a CI/CD pipeline with automated tests and static code analysis, with separate release-candidate and stable environments.

## Key decisions and trade-offs

**Two models from two providers, not one.** For the decision documents, Claude Sonnet (AWS Bedrock) and GPT (Azure OpenAI) classify the same text independently. Agreement is accepted. Disagreement triggers a second round where each model sees both answers, then a tie-break call, and only then does the case go to a person. The trade-off is cost: a case that reaches the models pays for at least two calls. In return, agreement between independent models is a usable confidence signal. The LLM adapters sit behind a port, so swapping or upgrading a model is a configuration and adapter change, not a rewrite; model versions did change during the project.

**Observability by model, from day one.** Every model call is traced in Langfuse with the model, the step in the cascade (first round, second round, tie-break, petition) and the outcome. That gives cost, latency and agreement per model and per step, which is how cost per case could be tracked and reported. Prompts are versioned in Langfuse, with a local copy as fallback. Application logs go to Elasticsearch as structured records. Business results (how many waivers, how many with fees, how many without analysis) go to Qlik Sense dashboards that the business unit reads directly.

**Human in the loop by design.** The tool is built to say "I don't know". A case without valid documents, or where the models never converge, is not forced into a class: it goes to the team. Sealed cases also stay with the team. The result is that analysts now work only on what the tool does not resolve, and they get the supporting passages when they do.

**Use the OCR that already exists.** The case-management data source already holds extracted document text. Reusing it kept the pipeline simple and fast, and kept OCR quality out of the tool's scope. The trade-off is that the tool inherits the gaps of that text: a document with no usable text is a document the tool cannot read. That shows up in the limitations below.

**Rules before models.** Some answers do not need an LLM: an exempt case class, or a case with no documents. Encoding those as rules is cheaper, faster and easier to explain than sending them to a model.

## Results (2026 pilot)

The tool ran as a pilot during 2026. Numbers below come from the pilot's Qlik Sense dashboards and exports; each one lists its source and date.

| Metric | Value | Source and date |
| --- | --- | --- |
| Cases analyzed | 191,590 unique cases | Qlik Sense export, 2026-12-09 |
| Status determined (fee waiver or fees due) | ~88% (62.8% fee waiver, 25.3% not a fee waiver) | Qlik Sense dashboard, 2026-12-10 |
| Not analyzed for lack of valid documents | 11.9% | Qlik Sense dashboard, 2026-12-10 |
| Cases with fees identified | 24.8% (47,565 cases) | Qlik Sense export, 2026-12-09 |
| Documents read | ~1.3 million | Qlik Sense export, 2026-12-09 |
| Throughput | ~640 cases per business day; peak of 2,938 in one day (2026-03-06) | Qlik Sense export, business days from 2026-01-28 to 2026-12-09 |
| Time per case | 28.6 s average, 18.8 s median | Qlik Sense export, 2026-12-09 |
| Cost | US$ 0.11 per case analyzed | Author's cost figure, 2026-12-09 |

The 24.8% (export of 12-09) and the 25.3% (dashboard of 12-10) are the same measure on different days.

**Secondary metric: value of the claim.** Where both values exist, the value the tool extracted from the documents matched the value recorded in the case-management data exactly in **93.4%** of **37,056** cases compared, and was within ±5% in 94.3%.

**From proof of concept to pilot.**

| | Proof of concept (Aug 2025) | 2026 pilot |
| --- | --- | --- |
| Cases analyzed | 10,969 | 191,590 |
| Fees identified | 15.24% | 24.8% overall; 35–40% in the last months |

Sources: POC report (Aug 2025) and the pilot's Qlik Sense export (2026-12-09).

## What didn't work, and what I learned

**11.9% of cases could not be analyzed.** They had no valid documents for the tool to read. This is the cost of relying on text that already exists: when the document has no usable text, or the relevant document is missing, the tool stops. These cases go to the team, which is the right default, but it is also the clearest next target: better document coverage would move a large share of them into the resolved group.

**The proof of concept left 27.9% "not determined".** In the POC report (Aug 2025), more than a quarter of cases ended without a conclusion. In the pilot, the cases without a status are almost all in the "no valid documents" group, so the open problem moved from cases the models could not decide to cases with nothing readable to decide on.

**A value mismatch is not always an error.** In the value-of-the-claim comparison, some cases differ between the tool and the recorded metadata, and some have a value in only one of the two sources. Part of this is the tool catching a value that changed during the case, which the metadata did not reflect. Treating every mismatch as a model error would understate the tool and hide real data gaps. The comparison is more useful as a way to find cases worth a second look.

**Next steps.** Most of what is left is not a model problem. Standardized petitions would make the waiver request easier to find, and written decision criteria for edge cases would make "fee waiver or fees due" less dependent on interpretation, for people and for the tool alike.

## Stack

- **Language and service:** Python, FastAPI, Pydantic, CLI, background worker
- **AI / LLM:** Claude Sonnet via AWS Bedrock, GPT via Azure OpenAI, prompt versioning in Langfuse
- **Data:** PostgreSQL (results, processing queue, cache, history)
- **Observability:** Langfuse (LLM traces, cost and quality per model), Elasticsearch (structured logs)
- **Analytics:** Qlik Sense dashboards for the business unit
- **Delivery:** Docker, CI/CD on Azure DevOps with automated tests and static code analysis
- **Architecture:** hexagonal (ports and adapters)

## Note

The IArrecadação code is institutional and private, and this repository does not contain any of it. This is a personal account by the author, Rafael Fracasso, and not an official TJMT document. Numbers are from the 2026 pilot as reported on the dates above.
