# Hermes

A local, multi-agent system I design and build — an "agentic mesh" that runs cooperating specialist agents through a governed workflow, with a human-in-the-loop approval gate before anything leaves the system. Built on the Nous Research Hermes agent runtime with a custom governance and control layer.

## Architecture

A run moves through six lanes in order — **Goal → Governance → Orchestration → Specialists → Verify → Human** — and only the agents a run needs take part.

```mermaid
flowchart TB
    Victor(["Victor - goal and owner"])
    Policy["Policy Gate - governance"]

    subgraph Orchestration
        Hermes["Hermes (supervisor)"]
        Athena["Athena (planner)"]
    end

    subgraph Specialists
        Mercury["Mercury - triage"]
        Calliope["Calliope - writer"]
        Agora["Agora - signal rank"]
        Scout["Scout - research"]
        Chronos["Chronos - calendar"]
        Iris["Iris - campaigns"]
        Muse["Muse - media"]
        Mnemosyne["Mnemosyne - memory"]
        Forge["Forge - connectors / execution"]
    end

    Argus["Argus - reviewer"]
    Approve{"Human approval"}
    Ext["External connectors"]
    Wiki[("Memory Wiki / system of record")]

    Victor --> Policy
    Policy --> Orchestration
    Orchestration --> Specialists
    Specialists --> Argus
    Argus -->|pass| Approve
    Argus -->|reject| Orchestration
    Approve -->|approved| Forge
    Forge --> Ext
    Orchestration <--> Wiki
    Specialists <--> Wiki
```

## Control plane

Three services run the system:

| Component | Role |
| --- | --- |
| **Core Gateway** | The base agent runtime (Nous Research Hermes) — profiles, memory, sessions. |
| **Agentic Control** | Runs the governed graph and executes approvals inline; the operator's control surface. |
| **Mission Control** | The dashboard and read model — Run / Fleet / Summary views over a live snapshot, plus the Memory Wiki. |

## The agent mesh

Twelve model-driven agents, grouped into lanes by role:

| Agent | Lane | Role |
| --- | --- | --- |
| **Hermes** | Orchestration | Supervisor — plans the run and makes the recovery decision after any failure. |
| **Athena** | Orchestration | Planner. |
| **Mercury** | Specialist | Triage and classification of inbound evidence. |
| **Calliope** | Specialist | Writer — drafts replies and reports in the operator's voice. |
| **Forge** | Specialist | Connector / execution — the only agent that calls external tools, and only after approval. |
| **Agora** | Specialist | Signal ranking. |
| **Scout** | Specialist | Public-source research. |
| **Chronos** | Specialist | Calendar and availability. |
| **Iris** | Specialist | Campaign planning. |
| **Muse** | Specialist | Media assets. |
| **Mnemosyne** | Specialist | Memory curator — reserved for approved, durable memory. |
| **Argus** | Verify | Independent reviewer — checks evidence, policy compliance, and completion; can reject and trigger a bounded revision loop. |
| **Policy Gate** | Governance | System actor — applies business rules and requires explicit approval before any external output. |

## Governed execution and approval

Every external action passes through an exact-approval gate. An approval is bound to **one tool, one operation, and one set of arguments** — it can't be reused or redirected, it is single-use, and a connector timeout is quarantined rather than silently retried. Nothing reaches the outside world — an email, a post, a calendar event — until a human approves it, and the approval only unlocks the exact action it was issued for.

## Recovery and governance

After any failure, the supervisor (**Hermes**) decides the next step — retry, retry with the failure reason attached, continue without an optional agent, or stop safely — always bounded by the **Policy Gate** and informed by a recovery-memory record of what was tried before and how it turned out. The operator is escalated to only when a necessary outside action is required. Memory only ranks the options the Policy Gate already allows; it never widens the system's authority.

## Memory and model

A shared system-of-record holds every run, action, approval, and event. The **Memory Wiki** holds durable knowledge and the activity log that agents read from and write to. All agents run on a single local open-weights model.

## Use cases

The system runs defined process types; each execution is a run tagged to one:

| Use case | What it does | Agents |
| --- | --- | --- |
| **Play My Day** | Reads mail, drafts replies in the operator's voice, saves drafts and notifies — any outbound send gated behind approval. | Hermes, Athena, Mercury, Calliope, Forge, Chronos, Argus |
| **Daily VaaS Reports** | Research, signal ranking, then Value-as-a-Service reports for delivery. | Agora, Argus, Calliope, Hermes, Mnemosyne, Scout |
| **Signal Discovery** | Discovers and ranks public signals for a topic. | Forge, Hermes |
| **IQNatura Campaigns** | Plans a governed marketing campaign — channels, content, media. | Argus, Calliope, Forge, Iris, Muse |

## Status

In active development — running locally today, with a planned migration to a hosted deployment.

## About the code

The source is private by design. This page describes the architecture and how the system works; it intentionally contains no source code. Happy to walk through the implementation directly.

---

© Victor Mastache. All rights reserved.
