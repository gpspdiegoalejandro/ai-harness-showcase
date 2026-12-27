# Decisões de engenharia

[English](./decisions.md) · **Português**

Oito escolhas que deram forma ao harness. Cada uma diz o que rejeitei e o que a escolha custa.

## 1. A guarda lembra; ela não roda os testes

**Situação.** Um agente podia encerrar a sessão sem rodar a suíte de testes. Um desenho anterior rodava a suíte sozinho no fim da sessão.

**Decisão.** O hook agora só confere se o conteúdo atual tem uma execução verde registrada e lembra o agente quando não tem. O agente roda a suíte por um script que prende o resultado ao conteúdo exato que foi testado.

**Rejeitado.** Rodar a suíte dentro do hook. Isso exigia travas, detecção de máquina ocupada, limpeza da árvore de processos e um limite de tempo: muito código para repetir o que o CI já garante.

**Custo.** Um agente pode ignorar o lembrete. O CI e a revisão humana têm a palavra final, e o desenho diz isso.

## 2. As guardas protegem contra erro honesto, não contra ataque

**Situação.** Toda guarda local pode ser contornada por quem controla a mesma máquina, e sempre existe um jeito mais elaborado de fazer isso.

**Decisão.** O modelo de ameaça é um agente cooperativo que comete um erro. Um contorno que exige uma sintaxe que nenhum agente cooperativo escreveria fica fora do escopo, e isso é registrado.

**Rejeitado.** Endurecer as guardas locais contra falsificação deliberada. Uma guarda que roda no ambiente do próprio agente não vence essa corrida, e cada rodada tira tempo dos defeitos reais.

**Custo.** As guardas locais não são uma barreira de segurança. Esse papel é do CI, da proteção de branch e da revisão humana.

## 3. A revisão é isolada, paralela e com limite

**Situação.** Um agente que revisa o próprio trabalho herda as próprias suposições. A revisão sem fim tem o problema oposto: cada rodada a mais relê a entrega, e cada revisor tardio abre outra rodada.

**Decisão.** Os revisores rodam em contextos isolados e começam todos numa onda só, cada um com um mandato definido. O número de rodadas é fixo.

```mermaid
flowchart LR
    W["Uma onda de<br/>revisores isolados"] --> F1["Primeira correção"]
    F1 --> RR["Releitura dirigida<br/>da correção"]
    RR -->|nada restou| E["A revisão termina"]
    RR -->|algo restou| F2["Segunda correção"]
    F2 --> CK["Uma conferência"]
    CK -->|está certa| E
    CK -->|correção com defeito| RV["Desfaz essa correção<br/>e registra o achado"]
    RV --> E
    CK -->|crítico ainda aberto| B["Entrega bloqueada:<br/>o humano decide"]
```

**Rejeitado.** A autorrevisão, e repetir a revisão até ninguém achar mais nada.

**Custo.** Alguns achados viram issues registradas em vez de correções. Um achado crítico, nunca: ele bloqueia a entrega.

## 4. O estado mora no trabalho, não no chat

**Situação.** Uma entrega longa dura mais que uma sessão. Se o próximo passo depende do que foi dito no chat, retomar é adivinhar.

**Decisão.** A issue, a branch e os pull requests guardam o estado. Um script os lê e responde qual é o próximo passo. Se algo não pode ser lido, ele acusa o erro em vez de adivinhar.

**Rejeitado.** Usar a memória do assistente ou um resumo do chat como passagem de bastão.

**Custo.** Cada passo precisa deixar o próprio registro antes de contar como feito.

## 5. A autonomia muda quem responde, não o que é exigido

**Situação.** Parar em cada escolha é lento. A autonomia total deixa o agente redefinir o trabalho.

**Decisão.** A autonomia é concedida de forma explícita, para uma execução. O agente então responde às escolhas de rotina e as registra. Decisões estruturais, efeitos irreversíveis e o merge continuam com o humano. Os testes, a evidência e a revisão isolada são os mesmos nos dois modos.

**Rejeitado.** Autonomia como configuração padrão, ou como algo que o agente deduz do contexto.

**Custo.** Algumas execuções param e esperam o humano voltar.

## 6. Uma fonte, adaptadores finos

**Situação.** Cada assistente tem o próprio formato de hook, os próprios nomes de ferramenta e o próprio jeito de carregar contexto. Cópias separadas das regras se afastariam com o tempo.

**Decisão.** As regras e a lógica das guardas existem uma vez só. Cada assistente ganha um adaptador fino que traduz os eventos dele para a lógica comum, com testes para cada adaptador. O Claude Code e o Antigravity funcionam assim hoje. O Codex é o próximo e vai pôr a escolha à prova: as regras devem ficar como estão, e a parte nova deve ser o adaptador.

**Rejeitado.** Um harness separado para cada assistente.

**Custo.** Toda mudança precisa ser pensada para todos os assistentes, e um adaptador pode quebrar quando um deles é atualizado.

## 7. Contexto é orçamento

**Situação.** A doutrina comum tinha chegado a 101 KB. Toda sessão pagava por ela, e todo agente despachado também, antes de fazer qualquer trabalho.

**Decisão.** Cada texto precisa justificar o contexto que ocupa. A doutrina ficou com o que toda sessão precisa, o resto foi para referências lidas no momento certo, e os especialistas receberam um briefing curto, próprio. As regras foram movidas, não enfraquecidas, e um script agora vigia o tamanho.

**Rejeitado.** Resumir as regras para caberem. Uma regra mais curta que perdeu a condição custa mais do que os tokens que economiza.

**Custo.** O agente precisa abrir a referência certa na hora certa, então o lugar de cada regra passa a fazer parte do desenho. O efeito está em [Resultados](./results.pt-BR.md).

## 8. Uma guarda é testada quebrando a guarda

**Situação.** Um teste que passa mostra que o código satisfaz o teste. Não mostra que o teste perceberia se o código estivesse errado.

**Decisão.** Os testes de uma guarda precisam falhar quando ela é quebrada de propósito. Cada falha plantada tem de ser detectada pelo caso feito para detectá-la. Os casos cobrem tanto o que deve passar quanto o que deve ser negado.

**Rejeitado.** Usar cobertura de linhas como prova. Uma linha pode rodar sem que nada confira o resultado dela.

**Custo.** Esse tipo de prova era lento a ponto de desestimular o uso. Reestruturar as guardas para que um caso rode sozinho levou uma rodada completa de 53 minutos para 3.
