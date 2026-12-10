# LIA: an IT support agent in Microsoft Teams

An AI agent in Microsoft Teams that answers IT questions from a knowledge base, runs a small set of controlled actions such as unlocking an Active Directory account, and opens and follows up tickets in Fluig when it cannot solve the problem. I co-developed it with another engineer at Grupo Locks, an agribusiness group in Brazil.

> Personal case study by the author. The code belongs to the company and is private; this page has text and diagrams only.

## At a glance

- **935** support sessions for **121** people
- **84%** of sessions **ended without an IT ticket** (69% with an action run by LIA, 12% answered from the knowledge base)
- **150** tickets opened automatically in Fluig
- **US$ 4.97** estimated model cost in total, about **US$ 0.005** per session

Sources, dates and how to read these numbers are in [Results](#results).

- **Role:** co-developer. Another engineer did much of the work on LIA's behavior (how it talks, decides and responds). My part was the infrastructure and the integrations: deployment and CI/CD, the usage and cost dashboard with AD login, observability, the knowledge base and Fluig integrations, the ticket monitor and the account-unlock action.
- **Period:** development from Jun to Oct 2026; in use since then
- **Stack:** Hermes Agent (open source, third party) as orchestrator, OpenRAG (open source, third party) as knowledge base, MCP, Docker Swarm, Azure DevOps, Keycloak
- **Status:** in use (dashboard read on 2026-12-10)

## Context and problem

The IT support team received a steady flow of repetitive requests: a locked account, a stuck session in the ERP, a "how do I" question that already had an answer in the documentation. Many of these became tickets opened by hand, which costs the requester time writing them and the team time triaging them.

The idea was to meet people where they already work, in Teams: answer from the documentation, fix the few things that are safe to fix automatically, and otherwise open a ticket and track it.

## What I built (and what we built together)

LIA is a Teams chat agent. The orchestration (the agent loop that reads the conversation and decides which tool to call) is Hermes Agent, an open source project by a third party that we deployed and configured. The tools LIA can call are exposed through an MCP server with 10 tools.

```mermaid
flowchart TD
    U["Employee in<br/>Microsoft Teams"] --> H["Orchestrator:<br/>Hermes Agent (open source)"]
    H --> M["MCP server<br/>(10 tools)"]
    M --> KB["Knowledge base search<br/>(OpenRAG, open source)"]
    M --> ACT["Controlled actions:<br/>account unlock in AD,<br/>ERP session reset, ..."]
    M --> TK["Fluig: open ticket,<br/>check ticket status"]
    KB -- "answered" --> U
    ACT -- "resolved" --> U
    TK -- "ticket opened" --> U
    MON["Ticket monitor"] --> TK
    MON -- "status updates" --> U
    H --> OBS["Usage and cost tracking"]
    M --> OBS
    OBS --> D["Dashboard<br/>(login via AD through Keycloak)"]
```

What LIA does:

- **Answers from the knowledge base.** Questions go to a knowledge base built on OpenRAG. The IT documentation is imported into it by a pipeline, so answers follow the documentation instead of the model's general knowledge.
- **Runs controlled actions.** A small, fixed set of actions, such as unlocking an AD account or ending a stuck ERP session, each exposed as a specific tool rather than as general access to the systems behind it.
- **Opens and follows up tickets.** When LIA cannot solve the problem, it opens a ticket in Fluig (the company's service desk) on the user's behalf. A ticket monitor tracks open tickets so LIA can report progress.

My parts in detail:

- **Infrastructure and delivery.** Deployment of the orchestrator and the supporting services on Docker Swarm, with CI/CD on Azure DevOps.
- **Dashboard.** A usage and cost dashboard with login through the corporate AD via Keycloak (OIDC). It shows who used LIA, so it is restricted to authorized staff, and none of that detail appears here.
- **Observability.** Plugins that record each session, the tools called, tokens and estimated cost, which is where every number on this page comes from.
- **Integrations.** The knowledge base integration with OpenRAG, the Fluig integration for opening and querying tickets, the ticket monitor, and the account-unlock action.

```mermaid
flowchart LR
    subgraph Swarm["Docker Swarm"]
        H["Hermes Agent<br/>(orchestrator)"]
        M["MCP server"]
        R["OpenRAG<br/>(knowledge base)"]
        MON["Ticket monitor"]
        D["Dashboard"]
    end
    CI["Azure DevOps<br/>CI/CD"] -.-> Swarm
    T["Microsoft Teams"] --> H
    H --> M
    M --> R
    M --> F["Fluig"]
    M --> AD["Active Directory"]
    MON --> F
    D --> KC["Keycloak<br/>(AD login)"]
    DOC["IT documentation"] --> IMP["Import pipeline"] --> R
```

## Key decisions and trade-offs

**Use an existing orchestrator and knowledge base.** Hermes Agent and OpenRAG are open source projects by third parties. Using them put the work into the company-specific parts (tools, integrations, deployment, measurement). The trade-off is dependency on how those projects evolve.

**Narrow tools, not broad access.** Every action LIA can take is a specific MCP tool with a defined scope, such as "unlock this account", not a general connection to AD or the ERP. That limits what a wrong decision by the model can do, and it makes each action easy to log and count. The cost is that every new capability needs a new tool.

**A ticket as the fallback, not a dead end.** When LIA cannot help, it opens the ticket itself instead of telling the user to go and open one. The person does not have to retype the problem.

**Measure from day one, including cost.** The observability plugins and the dashboard were part of the build, not an afterthought. Every session is classified by what LIA did, and model usage is tracked in tokens and estimated cost. That is what makes a per-session cost possible to report.

## Results

All numbers come from LIA's observability dashboard, read on 2026-12-10.

| Metric | Value |
| --- | --- |
| Support sessions (one session per person per day) | 935 |
| People served | 121 |
| Sessions that ended without an IT ticket | 84% (785 of 935) |
| ...resolved by an action run by LIA | 69% (645) |
| ...answered from the knowledge base only | 12% (116) |
| Tickets opened automatically in Fluig | 150 (16% of sessions) |
| Actions run by LIA | 2,011 |
| Knowledge base lookups | 488 |
| Estimated model cost | US$ 4.97 in total, 561k tokens, about US$ 0.005 per session |

### How to read these numbers

The dashboard classifies each session by the tool LIA used: **resolved** (it ran an action such as an account unlock or a session reset), **answered** (it only searched the knowledge base), **became a ticket** (it opened a ticket in Fluig), or **no action** (24 sessions).

There is **no confirmation from the user** that the problem was actually solved. So 84% is the share of sessions that ended without an IT ticket. It is an upper bound on tickets that were not needed, not proof that 785 tickets never existed: the person may have given up, or opened a ticket through another channel.

### Caveats

- **Measurement window.** LIA started in June 2026, but persistent metrics only exist from 2026-09-30. The dashboard window is labeled "last 12 months", so the exact period behind the totals is not clean, and I do not report monthly rates.
- **Internal use inflates totals.** Some of the most active users work in IT or built LIA, which inflates some totals, especially actions.
- **Ticket counts.** The per-category breakdown of tickets on the dashboard adds up to more than 150, and the difference is not explained. I use the 150 total.
- **Not yet measured.** Response time, and a comparison with the period before LIA. The overall ticket volume in Fluig covers all requesters and does not isolate LIA's effect.

## What didn't work, and what I learned

**The headline number needs a definition.** "84%" is easy to misread as a count of tickets that would otherwise have been opened. Without a confirmation step from the user, the honest wording is "ended without an IT ticket". A short "did this solve your problem?" at the end of a session would turn an upper bound into a measured resolution rate.

**Totals mix real demand with testing.** Usage by the people who build and support LIA is in the same numbers as everyone else's. Separating internal and test usage from regular users would make the totals cleaner.

**Next steps.** Add user confirmation at the end of a session, separate internal usage in the dashboard, measure response time, and compare ticket volume before and after LIA on a like-for-like basis.

## Stack

- **Agent:** Hermes Agent (open source, third party) as orchestrator; Gemini (LLM)
- **Knowledge base:** OpenRAG (open source, third party), with an import pipeline for IT documentation
- **Tools:** MCP server with 10 tools (knowledge base, Fluig tickets, controlled AD and ERP actions)
- **Integrations:** Microsoft Teams, Fluig, Active Directory
- **Identity:** Keycloak (OIDC) with AD login for the dashboard
- **Delivery:** Docker Swarm, CI/CD on Azure DevOps
- **Observability:** custom plugins for sessions, actions, tokens and cost; usage and cost dashboard

## Note

The LIA code belongs to Grupo Locks and is private; this repository does not contain any of it. LIA was co-developed with another engineer, and Hermes Agent and OpenRAG are third-party open source projects used as components. This is a personal account by the author, Rafael Fracasso, and not an official Grupo Locks document. Numbers are as reported on the date above.
