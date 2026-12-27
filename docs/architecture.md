# Architecture

**English** · [Português](./architecture.pt-BR.md)

This page describes the ideas behind each layer. It leaves out the rules themselves, which stay in the private harness.

## Knowledge arrives in layers

An agent that receives everything at once pays for it in every request and still misses what matters. Knowledge is split by when it is needed:

```mermaid
flowchart TB
    A["Every session<br/>short shared doctrine"] --> B["The task touches a subject<br/>the skill of that subject"]
    B --> C["A specific moment arrives<br/>the reference for that moment"]
    B --> D["The work is dispatched<br/>the specialist's own briefing"]
```

Each rule lives in one place and is cited from the others. A size budget is checked by script, so the doctrine cannot quietly grow back.

## Agents are led, not just prompted

The 15 agents have three kinds of role:

| Role | What it does |
|---|---|
| **Architect** | Makes cross-cutting decisions and arbitrates between specialists |
| **Specialists** | Own an area, implement in it and review what touches it |
| **Coordinators and on-demand agents** | Keep the board and the harness itself in order, audit requirements, bring in existing projects |

Leading them follows the same principles as leading people:

- **A clear mandate.** Each dispatch says what to do, what is already decided and where the responsibility ends.
- **The right level for the task.** Collecting facts, implementing a settled plan and reviewing a security change do not need the same model.
- **No one approves their own work.** Reviewers start with a clean context and receive the change, not the author's opinion of it.
- **Bounded autonomy.** An autonomous run records each decision it makes and stops when the decision belongs to me.

## Guardrails act at the moment of the action

```mermaid
sequenceDiagram
    participant Agent
    participant Adapter as Assistant adapter
    participant Guard as Shared guard logic
    participant Repo as Repository
    Agent->>Adapter: wants to run a command or edit a file
    Adapter->>Guard: the same question, in a common format
    alt allowed
        Guard-->>Adapter: allow
        Adapter->>Repo: the action runs
    else denied
        Guard-->>Agent: deny, with the reason and the way forward
    end
```

Every guard has a written contract: what it decides, which honest mistakes it covers, what is out of scope and which real tool proves its reading of the input. Where a real tool can settle the question, its actual output is captured and used as the reference in the tests.

## Evidence follows the work

A claim such as "the tests pass" is only accepted with its proof. Scripts create that proof and tie it to the exact content it refers to. If the content changes, the proof no longer counts.

The same principle holds for progress. The issue, the branch and the pull requests say where a delivery is, so another session, or another agent, can continue without the original chat.

## Several deliveries at once

Independent deliveries run in parallel, each in its own workspace, with its own clones and environment. They share one machine, so heavy work such as a full test suite asks for admission first: a machine-wide registry decides when it can start without disturbing a measurement or exhausting the computer.

## What the engineering guidance covers

| Area | Main technologies |
|---|---|
| **Backend** | Java, Quarkus, reactive programming, hexagonal architecture |
| **Frontend and mobile** | Next.js, Angular, Flutter |
| **Data** | PostgreSQL, zero-downtime migrations, Redis, MongoDB, ClickHouse, vector search |
| **Security and identity** | Keycloak, OAuth 2.1, Kong Gateway, threat modeling, secrets management |
| **Infrastructure** | AWS, Terraform, Docker, GitHub Actions, Go for edge agents |
| **Messaging** | Kafka, change data capture, Amazon SQS |
| **Quality** | JUnit, Testcontainers, Playwright, k6 |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Loki |

The harness is independent of any project: each workspace declares its repositories, documentation and board in a configuration file.
