# Results

**English** · [Português](./results.pt-BR.md)

I measure the harness as I would any other system: with a baseline, a defined method and the limits stated. The measurements below come mainly from work done with Claude Code.

## Quality on a real project

The harness is used on a private project with separate backend, frontend and infrastructure repositories.

| Measure | Result |
|---|---|
| Deliveries in the baseline (closed from October 23 to November 26, 2026) | 42 |
| Escaped defects in the baseline | **1** |
| Pull requests with a red CI, in the 17 deliveries that recorded every phase | **1 of 26** |
| Escaped defects found in the 8 measured deliveries that followed, up to December 24 | **0** |

An escaped defect is one found after the review and the merge, in what the delivery changed.

## What isolated review finds

Across 28 deliveries of the harness itself:

| Measure | Result |
|---|---|
| Findings | 625: 3 critical, 248 important, 374 minor |
| Raised in the first wave of reviewers | 494 |
| Important defects introduced by the fixes themselves | 18, in 10 of the 28 deliveries |

The last row is why a fix is also reviewed. Correcting a finding is a change like any other, and it can break something.

## Context cost

Everything loaded before the work starts is paid for again in each request.

| Measure | Before | After |
|---|---|---|
| Context of a specialist agent at the start | 74,700–87,300 tokens | 27,000–29,700 tokens |
| Size of the shared doctrine | 101 KB | 31 KB |

Two changes explain it. Specialists stopped receiving the instructions of the whole project and got a short briefing of their own. The doctrine kept only what every session needs, and the rest moved to references read on demand. A new session now opens with about 28,900 fewer tokens.

The first row compares the medians by agent type with one dispatch of each of the 12 types after the change.

## Speed of testing a guard

To show that a test really protects a guard, a fault is planted on purpose and the test has to catch it. That used to run the whole test file for each fault.

| Measure | Before | After |
|---|---|---|
| Ten planted faults in each of eight guards | 3,200 s | 177 s |
| Faults caught | 80 of 80 | 80 of 80 |

The gain came from separating each guard's decision from its input and output, so a single case can run alone. Seven of the eight guards became at least ten times faster. One did not change.

## What these numbers do not prove

- **A smaller starting context is not yet a cheaper delivery.** In the 8 deliveries measured so far, the total cost varied too much to claim a reduction.
- **There is no control group.** The same work was not repeated without the harness, so the quality results describe what happened and do not isolate the cause.
- **The samples are small**, and deliveries differ a lot from one another.
- **I built the system and I measured it.** That is why the method is described here.
- **Defects can appear later.** The count covers what had been found by the date given.

The effect of the latest improvements will be measured on the project's next deliveries, against this same baseline.
