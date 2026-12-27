# Code excerpts

**English** · [Português](./excerpts.pt-BR.md)

Three short pieces, **rewritten for this repository** to show how I approach the problem. They are simplified and are not the harness's source. Each one imports a module that is not published, so none of them runs as is.

## A denial that explains itself

The agent reads the reason and changes course, so the reason is part of the contract. The cases include what must pass, not only what must be denied.

```js
import { splitCommands } from './shell-reader.mjs'; // not published

const RULES = [
  { pattern: /^git\s+branch\s+-D\b/, reason: 'deletes a branch even if it was never merged' },
  { pattern: /^git\s+reset\s+--hard\b/, reason: 'discards uncommitted work' },
];

export function reviewCommand(line) {
  for (const command of splitCommands(line)) {
    const rule = RULES.find(({ pattern }) => pattern.test(command));
    if (rule) return { verdict: 'deny', reason: rule.reason };
  }
  return { verdict: 'allow' };
}

export const CASES = [
  { line: 'git branch -D feature/login', verdict: 'deny' },
  { line: 'git fetch && git reset --hard origin/main', verdict: 'deny' },
  { line: 'git branch -d feature/login', verdict: 'allow' }, // Git refuses it when unmerged
  { line: 'git reset --soft HEAD~1', verdict: 'allow' }, // keeps the work
];
```

## A test verdict that can say "I don't know"

An exit code of zero is not proof that tests ran: a filter may have matched none. Green needs positive evidence, and anything unclear earns no credit.

```js
import { hasGreenSummary } from './runner-summaries.mjs'; // not published

export function judgeSuite({ finished, steps }) {
  if (!finished) return 'interrupted';
  if (steps.some((step) => step.exitCode !== 0)) return 'red';
  return steps.some(hasGreenSummary) ? 'green' : 'unreadable';
}
```

## The next step, read from the work

The order of the rows is the rule: the first one that fits decides. The facts come from the issue, the branch and the pull requests, never from the chat.

```js
import { readDelivery } from './delivery-facts.mjs'; // not published; throws when a fact cannot be read

const ROWS = [
  { fits: (d) => d.pullRequests.length > 0 && d.pullRequests.every((pr) => pr.merged), next: () => 'closure' },
  { fits: (d) => d.pullRequests.some((pr) => pr.open), next: () => 'wait for the human merge' },
  { fits: (d) => !d.planApproved && !d.definitionApproved, next: () => 'definition' },
  { fits: (d) => !d.planApproved, next: () => 'plan' },
  { fits: (d) => d.stages.some((stage) => !stage.done), next: (d) => d.stages.find((stage) => !stage.done).name },
];

export async function nextStep(issue) {
  const delivery = await readDelivery(issue);
  const row = ROWS.find(({ fits }) => fits(delivery));
  return row ? row.next(delivery) : 'integration';
}
```
