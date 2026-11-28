# Hermes

A local, multi-agent desktop application I design and build — a runtime that coordinates several cooperating agents under one control layer, with its own persistent memory and human-in-the-loop approvals.

## Architecture

Hermes is organized in four layers: a control dashboard the operator works from, an orchestration runtime, a network of specialized agents, and a shared memory store that every agent reads from and writes to.

```mermaid
flowchart TB
    User["Victor (operator)"]

    subgraph Dashboard["Agentic Control Dashboard"]
        Network["Agent network view"]
        Approvals["Approvals - human in the loop"]
        Activity["Activity log"]
    end

    Runtime["Mission Control runtime - orchestrator"]

    subgraph Agents["Agent network"]
        Writer["Writing bot - style-aware drafting"]
        Memory["Memory bot - durable-memory curator"]
        Reviewer["Reviewer bot - evidence, policy, completion"]
    end

    Wiki[("Memory Wiki - durable memory + activity log")]

    User <--> Dashboard
    Dashboard <--> Runtime
    Runtime --> Writer
    Runtime --> Memory
    Runtime --> Reviewer
    Writer <--> Wiki
    Memory <--> Wiki
    Reviewer <--> Wiki
    Approvals -. gates actions .-> Runtime
    Activity --- Wiki
```

### Layers

**Agentic Control Dashboard** — the operator's control surface: the agent network, an approval step for every consequential action, and a live activity log drawn from the Memory Wiki.

**Mission Control runtime** — the orchestration layer that coordinates the agents, routes work between them, and enforces the approval gate before any action with real-world effect is carried out.

**Agent network** — specialized agents, each with a defined role:

- **Writing bot** — drafts in the operator's own writing style.
- **Memory bot** — the reserved curator for approved, durable memory; only approved information reaches the Memory Wiki.
- **Reviewer bot** — independently checks evidence, policy compliance, and completion criteria before work is considered done.

**Memory Wiki** — the persistent backbone: durable memory and the activity log that every agent reads from and writes to, so context and history survive across sessions.

### Principles

- **Local-first** — runs as a desktop application on the operator's own machine.
- **Human-in-the-loop** — consequential actions require explicit approval before execution.
- **Independent review** — a dedicated reviewer checks work against evidence, policy, and completion criteria rather than trusting it by default.
- **Curated, durable memory** — only approved information becomes durable memory, kept in the Memory Wiki.

## Status

In active development — the Agentic Control dashboard (agent network, approvals, wiki-backed activity log) is the current focus.

## About the code

The source is private by design. This page describes the architecture and how the system works; it intentionally contains no source code. Happy to walk through the implementation directly.

---

© Victor Mastache. All rights reserved.
