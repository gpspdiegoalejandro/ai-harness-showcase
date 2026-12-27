# Engineering decisions

**English** · [Português](./decisions.pt-BR.md)

Eight choices that shaped the harness. Each one lists what I rejected and what the choice costs.

## 1. The guard reminds; it does not run the tests

**Situation.** An agent could finish a session without running the test suite. An earlier design ran the suite automatically when the session ended.

**Decision.** The hook now only checks whether the current content has a green run on record, and reminds the agent when it does not. The agent runs the suite through a script that ties the result to the exact content tested.

**Rejected.** Running the suite inside the hook. It needed locks, busy-machine detection, process-tree cleanup and a time budget: a lot of code to repeat what CI already guarantees.

**Cost.** An agent can ignore the reminder. CI and human review have the final word, and the design says so.

## 2. Guards protect against honest mistakes, not attacks

**Situation.** Every local guard can be bypassed by someone who controls the same machine, and there is always a more elaborate way to do it.

**Decision.** The threat model is a cooperative agent that makes a mistake. A bypass that needs syntax no cooperative agent would write is out of scope, and is recorded as such.

**Rejected.** Hardening local guards against deliberate forgery. A guard running in the agent's own environment cannot win that race, and each round takes time from real defects.

**Cost.** Local guards are not a security boundary. That role belongs to CI, branch protection and human review.

## 3. Review is isolated, parallel and capped

**Situation.** An agent that reviews its own work inherits its own assumptions. Open-ended review has the opposite problem: each extra round rereads the delivery, and each late reviewer opens another round.

**Decision.** Reviewers run in isolated contexts and all start in one wave, each with a defined mandate. The number of rounds is fixed.

```mermaid
flowchart LR
    W["One wave of<br/>isolated reviewers"] --> F1["First fix"]
    F1 --> RR["Directed re-review<br/>of the fix"]
    RR -->|nothing left| E["Review ends"]
    RR -->|something left| F2["Second fix"]
    F2 --> CK["One check"]
    CK -->|sound| E
    CK -->|fix is faulty| RV["Revert that fix<br/>and record the finding"]
    RV --> E
    CK -->|critical still open| B["Delivery blocked:<br/>human decides"]
```

**Rejected.** Self-review, and repeating the review until nobody finds anything.

**Cost.** Some findings become recorded issues instead of fixes. A critical finding never does: it blocks the delivery.

## 4. State lives in the work, not in the chat

**Situation.** A long delivery outlives a session. If the next step depends on what was said in the chat, resuming means guessing.

**Decision.** The issue, the branch and the pull requests hold the state. A script reads them and answers which step comes next. If something cannot be read, it reports an error instead of guessing.

**Rejected.** Using the assistant's memory or a chat summary as the handover.

**Cost.** Each step has to leave its record before it counts as done.

## 5. Autonomy changes who answers, not what is required

**Situation.** Stopping at every choice is slow. Full autonomy lets an agent redefine the work.

**Decision.** Autonomy is granted explicitly, for one run. The agent then answers routine choices and records them. Structural decisions, irreversible effects and the merge stay with the human. Tests, evidence and isolated review are the same in both modes.

**Rejected.** Autonomy as a default setting, or as something the agent can infer from context.

**Cost.** Some runs stop and wait until the human is back.

## 6. One source, thin adapters

**Situation.** Each assistant has its own hook format, tool names and way of loading context. Separate copies of the rules would drift apart.

**Decision.** Rules and guard logic exist once. Each assistant gets a thin adapter that translates its events into the shared logic, with tests for each adapter. Claude Code and Antigravity work this way today. Codex is the next one, and it will put the choice to the test: the rules should stay as they are, and the new part should be the adapter.

**Rejected.** A separate harness for each assistant.

**Cost.** Every change has to be considered for every assistant, and an adapter can break when one of them is updated.

## 7. Context is a budget

**Situation.** The shared doctrine had grown to 101 KB. Every session paid for it, and so did every agent dispatched, before doing any work.

**Decision.** Each text has to justify the context it takes. The doctrine kept what every session needs, the rest moved to references read at the right moment, and specialists received a short briefing of their own. The rules were moved, not weakened, and a script now guards the size.

**Rejected.** Summarizing the rules to make them fit. A shorter rule that lost its condition costs more than the tokens it saves.

**Cost.** An agent has to open the right reference at the right time, so where each rule lives becomes part of the design. The effect is in [Results](./results.md).

## 8. A guard is tested by breaking it

**Situation.** A passing test shows that the code satisfies the test. It does not show that the test would notice if the code were wrong.

**Decision.** The tests of a guard have to fail when the guard is broken on purpose. Each planted fault must be caught by the case meant to catch it. The cases cover what must be allowed as well as what must be denied.

**Rejected.** Using line coverage as proof. A line can run without anything checking its result.

**Cost.** This kind of proof was slow enough to discourage its use. Restructuring the guards so that one case can run alone brought a full round from 53 minutes to 3.
