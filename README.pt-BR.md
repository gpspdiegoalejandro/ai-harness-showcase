# Harness de engenharia com IA: um estudo de caso

[English](./README.md) · **Português**

Construí um harness privado que transforma assistentes de código num processo disciplinado de entrega de software: agentes especialistas, orientação de engenharia carregada sob demanda, guardas em tempo de execução e um percurso que vai da ideia ao pull request aberto. Ele funciona em dois assistentes, Claude Code e Antigravity, a partir de uma fonte única.

Este repositório explica **como ele foi projetado e o que aprendi**. O harness em si continua privado: nada aqui pode ser instalado.

## O problema

Um assistente de código é rápido e capaz, e falha de formas que parecem sucesso:

- Diz que os testes passam sem ter rodado nenhum, ou depois de rodar só uma parte.
- Revisa o próprio código e o aprova.
- Perde o fio quando a sessão termina, porque o estado estava no chat.
- Roda um comando destrutivo como se fosse limpeza.
- Dá a mesma confiança a um fato verificado e a um palpite.

Prompts mais longos não resolveram. O que ajudou foi tratar o assistente como parte de um sistema de engenharia, com contratos, evidência, revisão isolada e decisão humana nos pontos que importam.

## O que construí

```mermaid
flowchart TB
    H["Parceiro humano<br/>aprova a definição e o plano, faz o merge"]
    subgraph Harness["Harness: uma fonte, dois assistentes"]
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

## Em números

Em 26 de dezembro de 2026, quatro meses depois do primeiro commit:

| | |
|---|---|
| Agentes | 15 |
| Skills | 103, das quais 27 declaram material de terceiros como origem |
| Arquivos de autoteste | 62 |
| Pull requests integrados | 156 |
| Issues fechadas | 484 |
| Commits na branch principal | 1.291 |

Esses números mostram o tamanho do trabalho, não o efeito dele. A medição do efeito em entregas de projetos reais ainda está em andamento.

## Para ler mais

Os três documentos estão em inglês:

- [Decisões de engenharia](./docs/decisions.md): seis escolhas, o que rejeitei e o que cada uma custa.
- [Notas de uso](./docs/field-notes.md): três defeitos achados em uso real e o que eles mudaram.
- [Trechos de código](./docs/excerpts.md): três trechos curtos, reescritos para esta página.

## Meu papel

Projetei o harness e sou o único mantenedor. Defino as regras, aprovo as definições e os planos e decido cada merge. Eu o construo com os mesmos assistentes que ele governa, então as mudanças dele também passam por plano, revisão isolada e testes automatizados, na proporção do tamanho de cada uma.

## Créditos e direitos

Algumas skills do harness privado adaptam ou incluem material de terceiros, com a origem registrada lá. Nada desse material é reproduzido aqui.

Todos os direitos reservados. Veja [LICENSE](./LICENSE). Posso apresentar o sistema real numa entrevista.
