# Hermes

A local, multi-agent system I design and build to turn business goals into reviewed, traceable actions. Cooperating specialist agents work through a governed workflow, with bounded autonomy for approved private operations and exact human approval for third-party communications and public outputs. The Nous Research Hermes runtime provides agent profiles and sessions; a custom Python and LangGraph layer governs orchestration, execution, and verification.

## Architecture

A run follows six logical lanes — **Goal → Governance → Orchestration → Specialists → Verify → Human** — using only the agents it needs. Human approval is conditional on the action: approved owner-only operations can proceed automatically, while third-party outputs require an exact approval. Policy checks apply before execution, and connector results return as receipts for verification.

```mermaid
flowchart TB
    Goal(["Owner goal or recurring workflow"])
    Policy["Policy Gate: rules and scope"]
    subgraph Orchestration
        Hermes["Hermes: supervisor"]
        Athena["Athena: planner"]
        Hermes <--> Athena
    end
    Specialists["Specialists: research, writing, meetings and media"]
    Argus["Argus: review"]
    Authority{"Action authority"}
    Human["Human: exact approval"]
    Forge["Forge: governed execution"]
    Connectors["Registered connectors"]
    Verify["Receipts and verification"]
    Store[("Run ledger and Memory Wiki")]

    Goal --> Policy --> Hermes
    Hermes --> Specialists --> Argus
    Argus -->|revise within limits| Hermes
    Argus -->|accepted action| Authority
    Authority -->|standing private authority| Forge
    Authority -->|third-party or public output| Human
    Human -->|approved exact action| Forge
    Forge -->|policy recheck| Connectors
    Connectors --> Verify --> Store
    Hermes <--> Store
    Argus --> Store
```

The diagram shows the action path. Research can also invoke approved read-only connectors during evidence gathering; drafting alone does not require an external action or human approval. A policy denial stops execution regardless of approval.

## Control plane

Three services run the system:

| Component | Role |
| --- | --- |
| **Core Gateway** | The base Hermes runtime for profiles, memory, and sessions. Native specialist profiles preserve the central execution boundary. |
| **Agentic Control** | Runs the governed LangGraph workflow, chat, approval execution, and recurring-workflow controls. Deterministic rules and registered capabilities constrain tool use. |
| **Mission Control** | The operational dashboard for agents, runs, health, and evidence. Selected-agent artifact drawers consolidate communications, meetings, media, approvals, receipts, verification, and memory. |

A persistent local scheduler runs recurring workflows independently of the browser. Versioned agent and tool registries, structured events, bounded run limits, and audit records support all three services.

## The agent mesh

Twelve model-driven agent roles, grouped into lanes, plus a deterministic governance actor:

| Agent | Lane | Role |
| --- | --- | --- |
| **Hermes** | Orchestration | Supervisor — routes work, checks completion, and selects permitted recovery actions. |
| **Athena** | Orchestration | Planner — defines steps, dependencies, and acceptance criteria. |
| **Mercury** | Specialist | Inbox triage — turns bounded email evidence into prioritized, source-linked actions. |
| **Calliope** | Specialist | Writer — prepares grounded replies, briefs, newsletters, and channel copy. |
| **Forge** | Specialist | Connector executor — performs registered operations within standing private authority or exact human approval. |
| **Agora** | Specialist | Signal analyst — ranks source evidence and recommends relevant topics and content angles. |
| **Scout** | Specialist | Researcher — gathers approved local and public-source evidence with provenance and explicit gaps. |
| **Chronos** | Specialist | Calendar coordinator — prepares meeting proposals, availability checks, private holds, and approval-bound invitations. |
| **Iris** | Specialist | Campaign strategist — creates grounded campaign briefs and channel plans. |
| **Muse** | Specialist | Media producer — creates assets through registered local media capabilities. |
| **Mnemosyne** | Specialist | Memory curator — records governed outcomes and durable knowledge with provenance. |
| **Argus** | Verify | Reviewer — checks evidence, policy compliance, and completion; can reject outputs and request bounded revision. |
| **Policy Gate** | Governance | Deterministic system actor — evaluates scope, authorization, execution limits, and recovery constraints. |

Agents are logical roles, not twelve separately loaded model servers. Tool access is role-specific; external connector execution stays behind Forge's governed gateway.

## Governed execution and approval

The system operates under bounded **A2 autonomy**. Authority depends on the operation and destination:

| Operation | Authority |
| --- | --- |
| Approved inbox and public-source reads; local research, drafts, and media preparation | Automatic within registered scope. |
| Owner-calendar availability and private tentative holds without attendees or notifications | Automatic within standing private authority. |
| Reviewed artifacts archived to designated private, app-owned Drive folders | Automatic with upload verification. |
| Notifications and prepared reports sent only to the confirmed owner | Automatic within the approved owner-only scope. |
| Third-party email or messages, calendar invitations with attendees, applications or external forms, and public publication | Exact human approval for the specific action. |
| Destructive actions, financial transactions, paid promotion, and unregistered operations | Blocked under the current policy. |

An exact approval binds **one tool, one operation, and one set of arguments**. It is single-use and cannot be redirected to another destination or payload. Recurring schedules do not extend that authority: each approval-bound output needs its own exact approval.

Execution receipts distinguish attempted, executed, and verified actions. An uncertain external result is stopped for reconciliation rather than automatically retried. Secrets remain outside prompts and artifacts, in the operating system's credential store.

## Recovery and governance

After a failure, the **Policy Gate** supplies the controlling rule, permitted recovery actions, remaining retry allowance, approval state, and duplicate-execution risk. **Hermes** selects a bounded retry, a registered fallback, or a safe stop. Configured optional agents may be skipped only when policy permits, with the missing contribution made explicit.

Transient internal failures may retry when no external side effect exists. Policy denials, uncertain mutations, active exact approvals, exhausted limits, and duplicate-execution risks block automatic retry. Recovery memory can rank permitted options; it cannot expand authority. Routine recovery does not require a human decision, but a new third-party or public action still requires exact approval.

## Memory and model

SQLite stores structured run state, actions, approvals, events, and execution evidence. The **Memory Wiki** holds governed knowledge and activity records. Working context remains bounded, while retained knowledge includes provenance; secrets and unsupported conclusions do not become durable memory.

The current default is **Hermes 3 8B Q6 through Ollama**, shared by the twelve agent roles with role-specific prompts and limited state. Per-agent model mappings and policy-constrained local fallback configuration support recovery without changing authorization. The system does not require twelve model copies in memory.

The local stack combines Python, LangGraph, local web control surfaces, SQLite, filesystem artifacts, and operating-system scheduling. Encrypted backups and restore verification support recovery of the operational store.

## Use cases

The system runs defined process types; each execution retains its run identity and evidence:

| Use case | What it does | Agents |
| --- | --- | --- |
| **Play My Day** | Reviews bounded inbox evidence, prioritizes actions, drafts replies, coordinates meeting proposals, and sends owner-only notifications. Third-party replies and invitations require exact approval. | Hermes, Athena, Mercury, Calliope, Forge, Chronos, Argus |
| **Daily VaaS Reports** | Researches approved sources, ranks signals, writes and reviews Value as a Service reports, archives them privately, and delivers them only to the owner. | Agora, Argus, Calliope, Forge, Hermes, Mnemosyne, Scout |
| **Signal Discovery** | Retrieves bounded approved public-source evidence for topic discovery and downstream ranking, preserving source links and access gaps. | Forge, Hermes; Scout and Agora when research and ranking are required |
| **IQNatura Campaigns** | Prepares campaign briefs, channel copy, and local media; reviews and privately archives the package. Public publishing remains a separately approved action. | Argus, Calliope, Forge, Iris, Muse, Mnemosyne |

Chat-managed daily workflows can be created, listed, paused, resumed, and canceled. The scheduler records occurrences and run history, prevents duplicate claims, and continues while the browser is closed. Canceling a schedule preserves its audit history.

## Status

In active development and running locally. Governed inbox, calendar, research, writing, private archiving, local media, and recurring workflows are implemented. Availability of each external operation depends on its configured connection and policy scope.

The Meta publishing gateway includes destination-specific approvals, immutable publication packages, scheduling, and verification. Live publication remains connection-gated until authentication and approved HTTPS media staging are configured. Unsupported media-generation steps are explicitly unavailable.

A hosted deployment remains a future migration option; this page does not represent it as deployed. This public overview describes the implementation and configured boundaries, not a guarantee of uninterrupted service or independently audited security.

## About the code

The source is private by design. This page describes the architecture and how the system works; it intentionally contains no implementation source, credentials, private operational records, or commercial pricing. Happy to walk through the implementation directly.

---

© Victor Mastache. All rights reserved.
