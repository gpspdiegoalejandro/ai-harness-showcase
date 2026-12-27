# AI engineering harness: a case study

**English** · [Português](./README.pt-BR.md)

I built a private harness that turns coding assistants into a disciplined software delivery process: specialist agents, on-demand engineering guidance, runtime guardrails, and a delivery course that runs from an idea to an open pull request. It works on two assistants, Claude Code and Antigravity, from a single source.

This repository explains **how it was designed and what I learned**. The harness itself stays private: nothing here can be installed.

## The problem

A coding assistant is fast and capable, and it fails in ways that look like success:

- It says the tests pass without having run them, or after running only some of them.
- It reviews its own code and approves it.
- It loses the thread when a session ends, because the state lived in the chat.
- It runs a destructive command as "cleanup".
- It gives the same confidence to a verified fact and to a guess.

Longer prompts did not solve this. What helped was treating the assistant as part of an engineering system, with contracts, evidence, isolated review and a human decision at the points that matter.

## What I built

```mermaid
flowchart TB
    H["Human partner<br/>approves the definition and the plan, merges"]
    subgraph Harness["Harness: one source, two assistants"]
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

## By the numbers

As of December 26, 2026, four months after the first commit:

| | |
|---|---|
| Agents | 15 |
| Skills | 103, of which 27 declare third-party source material |
| Self-test files | 62 |
| Merged pull requests | 156 |
| Closed issues | 484 |
| Commits on the main branch | 1,291 |

These numbers show the scale of the work, not its effect. Measuring the effect on real project deliveries is still in progress.

## Read more

- [Engineering decisions](./docs/decisions.md): six choices, what I rejected and what each one costs.
- [Field notes](./docs/field-notes.md): three defects found in real use, and what they changed.
- [Code excerpts](./docs/excerpts.md): three short pieces rewritten for this page.

## My role

I designed the harness and I am its only maintainer. I set the rules, approve the definitions and plans, and decide every merge. I build it with the same assistants it governs, so its own changes also go through a plan, isolated review and automated tests, in proportion to their size.

## Credits and rights

Some skills in the private harness adapt or include third-party material, whose origin is recorded there. None of that material is reproduced here.

All rights reserved. See [LICENSE](./LICENSE). I am happy to walk through the real system in an interview.
