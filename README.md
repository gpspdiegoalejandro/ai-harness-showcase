# AI engineering harness: a case study

**English** · [Português](./README.pt-BR.md)

I built a private harness that turns coding assistants into a disciplined software delivery team: specialist agents, on-demand engineering guidance, runtime guardrails, and a delivery course that runs from an idea to an open pull request. It is built to serve three assistants, Claude Code, Antigravity and Codex, from a single source.

This repository explains **how it was designed, what it has achieved and what I learned**. The harness itself stays private: nothing here can be installed.

## Highlights

| Result | Measured |
|---|---|
| **1 escaped defect in 42 deliveries** | On a real project with several repositories, before the latest improvements. None found in the 8 measured deliveries that followed |
| **About 65% less context per specialist agent** | From 75,000–87,000 tokens to 27,000–30,000 before the agent starts working |
| **18 times faster to prove that a guard works** | 80 seeded faults across eight guards: from 53 minutes to 3, with every fault still caught |
| **625 review findings handled** | By isolated reviewers and checks, across 28 deliveries of the harness itself |

How each number was measured, and what it does not prove, is in [Results](./docs/results.md).

## The problem

A coding assistant is fast and capable, and it fails in ways that look like success:

- It says the tests pass without having run them, or after running only some of them.
- It reviews its own code and approves it.
- It loses the thread when a session ends, because the state lived in the chat.
- It runs a destructive command as "cleanup".
- It gives the same confidence to a verified fact and to a guess.

A longer prompt does not fix this. I treat the assistant as part of an engineering system, with contracts, evidence, isolated review and a human decision at the points that matter.

## What I built

```mermaid
flowchart TB
    H["Human partner<br/>approves the definition and the plan, merges"]
    subgraph Harness["Harness: one source for every assistant"]
        D["Shared doctrine<br/>short, loaded in every session"]
        L["Delivery course<br/>eight steps"]
        A["15 agents<br/>architect, specialists, coordinators"]
        S["103 skills<br/>loaded only when they apply"]
        G["Guardrails<br/>check the agent's actions as they happen"]
        T["Evidence scripts<br/>tests, state, review packets"]
    end
    R["Project repositories, board and CI"]
    H --> L
    D --> L
    L --> A
    A --> S
    A --> T
    A --> G
    G --> R
    T --> R
    R --> H
```

| Part | What it is responsible for |
|---|---|
| **Doctrine** | The few rules every session needs, kept under a size budget |
| **Skills** | Detailed guidance by subject, read only when the task calls for it |
| **Agents** | One owner per area: backend, frontend, data, security, infrastructure, quality, observability and design |
| **Guardrails** | Refuse destructive commands, access to secret files, code written before the plan's checklist, and waits with no limit |
| **Scripts** | Produce the evidence, so a claim rests on output and not on the agent's memory |

The [architecture](./docs/architecture.md) page goes deeper into each part.

### Where each assistant stands

| Assistant | Stage |
|---|---|
| **Claude Code** | In daily use. The measurements on this page come mainly from it |
| **Antigravity** | Adapted, with a full review of the harness run from inside Antigravity. End-to-end validation on a real project comes next |
| **Codex** | Third assistant of the project. Its adaptation is the next stage, followed by the same validation |

## How a delivery runs

```mermaid
flowchart LR
    T["Triage<br/>fixes only"] --> D["Definition"]
    D --> P["Plan"]
    P --> I["Implementation"]
    I --> V["Verification"]
    V --> R["Review"]
    R --> N["Integration<br/>pull request open"]
    N --> M{{"Human merge"}}
    M --> C["Closure"]
```

A fix first has to prove that it is worth doing. A feature starts at the definition. Small changes take a shorter path, and what that path waives is written down, so no step disappears silently.

The course can run step by step with me or autonomously, with work dispatched to new agents. In both modes the tests, the evidence and the isolated review are the same.

## What this project demonstrates

| Capability | Where to see it |
|---|---|
| **Leading AI agents as a team**: roles, mandates, delegation and limits on autonomy | [Architecture](./docs/architecture.md), [decision 5](./docs/decisions.md#5-autonomy-changes-who-answers-not-what-is-required) |
| **Context engineering**: giving each agent what it needs and nothing else | [Results](./docs/results.md), [decision 7](./docs/decisions.md#7-context-is-a-budget) |
| **Software architecture**: one source of rules, thin adapters, explicit contracts | [Decision 6](./docs/decisions.md#6-one-source-thin-adapters) |
| **Quality engineering**: evidence before claims, and tests that are themselves tested | [Decision 8](./docs/decisions.md#8-a-guard-is-tested-by-breaking-it), [excerpts](./docs/excerpts.md) |
| **Judgment under trade-offs**: choosing what not to build, and saying what it costs | [Engineering decisions](./docs/decisions.md) |
| **Learning from failure**: finding the cause and changing the design | [Field notes](./docs/field-notes.md) |

## Scale

As of December 26, 2026, four months after the first commit:

| | |
|---|---|
| Agents | 15 |
| Skills | 103, of which 27 declare third-party source material |
| Self-test files | 62, checked on Windows and Linux |
| Merged pull requests | 156 |
| Closed issues | 484 |
| Commits on the main branch | 1,291 |

## My role

I designed the harness and I am its only maintainer. I work as the technical lead of a team of agents:

- **I decide:** the direction, the priorities, the definitions, the plans and every merge.
- **I delegate:** specialist analysis, implementation, testing and review, each to an agent with a clear mandate.
- **I hold the bar:** when a result is weak, I look for the cause in the system, not only in that answer, and change the harness so it does not happen again.

The harness is built with the same assistants it governs. Its own changes also go through a plan, isolated review and automated tests, in proportion to their size.

## Read more

- [Architecture](./docs/architecture.md): the layers, how agents are led and how evidence flows.
- [Results](./docs/results.md): what was measured, how, and the limits of each number.
- [Engineering decisions](./docs/decisions.md): eight choices, what I rejected and what each one costs.
- [Field notes](./docs/field-notes.md): three defects found in real use, and what they changed.
- [Code excerpts](./docs/excerpts.md): three short pieces rewritten for this repository.

## Credits and rights

Some skills in the private harness adapt or include third-party material, whose origin is recorded there. None of that material is reproduced here.

All rights reserved. See [LICENSE](./LICENSE). I am happy to walk through the real system in an interview.
