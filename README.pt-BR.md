# Harness de engenharia com IA: um estudo de caso

[English](./README.md) · **Português**

Construí um harness privado que transforma assistentes de código numa equipe disciplinada de entrega de software: agentes especialistas, orientação de engenharia carregada sob demanda, guardas em tempo de execução e um percurso que vai da ideia ao pull request aberto. Ele é feito para servir a três assistentes, Claude Code, Antigravity e Codex, a partir de uma fonte única.

Este repositório explica **como ele foi projetado, o que já alcançou e o que aprendi**. O harness em si continua privado: nada aqui pode ser instalado.

## Destaques

| Resultado | O que foi medido |
|---|---|
| **1 defeito escapado em 42 entregas** | Num projeto real com vários repositórios, antes das melhorias mais recentes. Nenhum encontrado nas 8 entregas medidas depois |
| **Cerca de 65% menos contexto por agente especialista** | De 75.000 a 87.000 tokens para 27.000 a 30.000, antes de o agente começar a trabalhar |
| **18 vezes mais rápido para provar que uma guarda funciona** | 80 falhas plantadas em oito guardas: de 53 minutos para 3, com todas ainda detectadas |
| **625 achados de revisão tratados** | Por revisores isolados e conferências, em 28 entregas do próprio harness |

Como cada número foi medido, e o que ele não prova, está em [Resultados](./docs/results.pt-BR.md).

## O problema

Um assistente de código é rápido e capaz, e falha de formas que parecem sucesso:

- Diz que os testes passam sem ter rodado nenhum, ou depois de rodar só uma parte.
- Revisa o próprio código e o aprova.
- Perde o fio quando a sessão termina, porque o estado estava no chat.
- Roda um comando destrutivo como se fosse limpeza.
- Dá a mesma confiança a um fato verificado e a um palpite.

Um prompt mais longo não resolve isso. Trato o assistente como parte de um sistema de engenharia, com contratos, evidência, revisão isolada e decisão humana nos pontos que importam.

## O que construí

```mermaid
flowchart TB
    H["Parceiro humano<br/>aprova a definição e o plano, faz o merge"]
    subgraph Harness["Harness: uma fonte para todos os assistentes"]
        D["Doutrina comum<br/>curta, carregada em toda sessão"]
        L["Percurso de entrega<br/>oito passos"]
        A["15 agentes<br/>arquiteto, especialistas, coordenadores"]
        S["103 skills<br/>carregadas só quando se aplicam"]
        G["Guardas<br/>conferem as ações do agente na hora"]
        T["Scripts de evidência<br/>testes, estado, pacotes de revisão"]
    end
    R["Repositórios do projeto, quadro e CI"]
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

| Parte | Pelo que responde |
|---|---|
| **Doutrina** | As poucas regras de que toda sessão precisa, com limite de tamanho |
| **Skills** | Orientação detalhada por assunto, lida só quando a tarefa pede |
| **Agentes** | Um dono por área: backend, frontend, dados, segurança, infraestrutura, qualidade, observabilidade e design |
| **Guardas** | Recusam comando destrutivo, acesso a arquivo de segredo, código escrito antes do checklist do plano e espera sem limite |
| **Scripts** | Produzem a evidência, para que uma afirmação se apoie na saída e não na memória do agente |

A página de [arquitetura](./docs/architecture.pt-BR.md) aprofunda cada parte.

### Em que estágio está cada assistente

| Assistente | Estágio |
|---|---|
| **Claude Code** | Em uso diário. As medições desta página vêm principalmente dele |
| **Antigravity** | Adaptado, com uma revisão completa do harness feita de dentro do próprio Antigravity. A validação de ponta a ponta num projeto real vem a seguir |
| **Codex** | Terceiro assistente do projeto. A adaptação é a próxima etapa, seguida da mesma validação |

## Como uma entrega acontece

```mermaid
flowchart LR
    T["Triagem<br/>só na correção"] --> D["Definição"]
    D --> P["Plano"]
    P --> I["Implementação"]
    I --> V["Verificação"]
    V --> R["Revisão"]
    R --> N["Integração<br/>pull request aberto"]
    N --> M{{"Merge humano"}}
    M --> C["Fechamento"]
```

Uma correção primeiro precisa provar que vale a pena. Uma funcionalidade começa pela definição. Mudanças pequenas seguem um caminho mais curto, e o que ele dispensa está escrito, para que nenhum passo suma em silêncio.

O percurso pode andar passo a passo comigo ou de forma autônoma, com o trabalho despachado a agentes novos. Nos dois modos, os testes, a evidência e a revisão isolada são os mesmos.

## O que este projeto demonstra

| Capacidade | Onde ver |
|---|---|
| **Liderar agentes de IA como uma equipe**: papéis, mandatos, delegação e limites de autonomia | [Arquitetura](./docs/architecture.pt-BR.md), [decisão 5](./docs/decisions.pt-BR.md#5-a-autonomia-muda-quem-responde-não-o-que-é-exigido) |
| **Engenharia de contexto**: dar a cada agente o que ele precisa e nada além | [Resultados](./docs/results.pt-BR.md), [decisão 7](./docs/decisions.pt-BR.md#7-contexto-é-orçamento) |
| **Arquitetura de software**: uma fonte de regras, adaptadores finos, contratos explícitos | [Decisão 6](./docs/decisions.pt-BR.md#6-uma-fonte-adaptadores-finos) |
| **Engenharia de qualidade**: evidência antes da afirmação, e testes que também são testados | [Decisão 8](./docs/decisions.pt-BR.md#8-uma-guarda-é-testada-quebrando-a-guarda), [trechos](./docs/excerpts.pt-BR.md) |
| **Critério diante de trade-offs**: escolher o que não construir e dizer quanto custa | [Decisões de engenharia](./docs/decisions.pt-BR.md) |
| **Aprender com a falha**: achar a causa e mudar o desenho | [Notas de uso](./docs/field-notes.pt-BR.md) |

## Escala

Em 26 de dezembro de 2026, quatro meses depois do primeiro commit:

| | |
|---|---|
| Agentes | 15 |
| Skills | 103, das quais 27 declaram material de terceiros como origem |
| Arquivos de autoteste | 62, conferidos em Windows e Linux |
| Pull requests integrados | 156 |
| Issues fechadas | 484 |
| Commits na branch principal | 1.291 |

## Meu papel

Projetei o harness e sou o único mantenedor. Trabalho como líder técnico de uma equipe de agentes:

- **Eu decido:** a direção, as prioridades, as definições, os planos e cada merge.
- **Eu delego:** a análise especializada, a implementação, os testes e a revisão, cada um a um agente com mandato claro.
- **Eu sustento o padrão:** quando um resultado é fraco, procuro a causa no sistema, e não só naquela resposta, e mudo o harness para que não se repita.

O harness é construído com os mesmos assistentes que ele governa. As mudanças dele também passam por plano, revisão isolada e testes automatizados, na proporção do tamanho de cada uma.

## Para ler mais

- [Arquitetura](./docs/architecture.pt-BR.md): as camadas, como os agentes são liderados e como a evidência circula.
- [Resultados](./docs/results.pt-BR.md): o que foi medido, como, e os limites de cada número.
- [Decisões de engenharia](./docs/decisions.pt-BR.md): oito escolhas, o que rejeitei e o que cada uma custa.
- [Notas de uso](./docs/field-notes.pt-BR.md): três defeitos achados em uso real e o que eles mudaram.
- [Trechos de código](./docs/excerpts.pt-BR.md): três trechos curtos, reescritos para este repositório.

## Créditos e direitos

Algumas skills do harness privado adaptam ou incluem material de terceiros, com a origem registrada lá. Nada desse material é reproduzido aqui.

Todos os direitos reservados. Veja [LICENSE](./LICENSE). Posso apresentar o sistema real numa entrevista.
