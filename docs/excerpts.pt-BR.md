# Trechos de código

[English](./excerpts.md) · **Português**

Três trechos curtos, **reescritos para este repositório** para mostrar como encaro o problema. São simplificados e não são o código do harness. Cada um importa um módulo que não é publicado, então nenhum roda como está. O código e os comentários dele estão em inglês.

## Uma negação que se explica

O agente lê o motivo e muda de caminho, então o motivo faz parte do contrato. Os casos incluem o que deve passar, e não só o que deve ser negado.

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

## Um veredito de teste que sabe dizer "não sei"

Um código de saída zero não prova que os testes rodaram: um filtro pode não ter encontrado nenhum. O verde precisa de evidência positiva, e o que não está claro não ganha crédito.

```js
import { hasGreenSummary } from './runner-summaries.mjs'; // not published

export function judgeSuite({ finished, steps }) {
  if (!finished) return 'interrupted';
  if (steps.some((step) => step.exitCode !== 0)) return 'red';
  return steps.some(hasGreenSummary) ? 'green' : 'unreadable';
}
```

## O próximo passo, lido do trabalho

A ordem das linhas é a regra: a primeira que se encaixa decide. Os fatos vêm da issue, da branch e dos pull requests, nunca do chat.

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
