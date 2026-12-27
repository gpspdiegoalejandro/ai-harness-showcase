# Arquitetura

[English](./architecture.md) · **Português**

Esta página descreve as ideias por trás de cada camada. Ela deixa de fora as regras em si, que ficam no harness privado.

## O conhecimento chega em camadas

Um agente que recebe tudo de uma vez paga por isso em cada requisição e ainda deixa passar o que importa. O conhecimento é dividido pelo momento em que é necessário:

```mermaid
flowchart TB
    A["Toda sessão<br/>doutrina comum e curta"] --> B["A tarefa toca um assunto<br/>a skill daquele assunto"]
    B --> C["Chega um momento específico<br/>a referência daquele momento"]
    B --> D["O trabalho é despachado<br/>o briefing do próprio especialista"]
```

Cada regra mora num lugar só e é citada pelos outros. Um limite de tamanho é conferido por script, para que a doutrina não volte a crescer sem ninguém notar.

## Agentes são liderados, não só acionados por prompt

Os 15 agentes têm três tipos de papel:

| Papel | O que faz |
|---|---|
| **Arquiteto** | Toma as decisões transversais e arbitra entre os especialistas |
| **Especialistas** | São donos de uma área, implementam nela e revisam o que a toca |
| **Coordenadores e agentes sob demanda** | Mantêm em ordem o quadro e o próprio harness, auditam requisitos, trazem projetos existentes |

Liderá-los segue os mesmos princípios de liderar pessoas:

- **Mandato claro.** Cada despacho diz o que fazer, o que já está decidido e onde a responsabilidade termina.
- **O nível certo para a tarefa.** Coletar fatos, implementar um plano já definido e revisar uma mudança de segurança não pedem o mesmo modelo.
- **Ninguém aprova o próprio trabalho.** Os revisores começam com o contexto limpo e recebem a mudança, não a opinião do autor sobre ela.
- **Autonomia com limites.** Uma execução autônoma registra cada decisão que toma e para quando a decisão é minha.

## As guardas agem no momento da ação

```mermaid
sequenceDiagram
    participant Agent as Agente
    participant Adapter as Adaptador do assistente
    participant Guard as Lógica comum das guardas
    participant Repo as Repositório
    Agent->>Adapter: quer rodar um comando ou editar um arquivo
    Adapter->>Guard: a mesma pergunta, num formato comum
    alt permitido
        Guard-->>Adapter: permite
        Adapter->>Repo: a ação acontece
    else negado
        Guard-->>Agent: nega, com o motivo e o caminho a seguir
    end
```

Toda guarda tem um contrato escrito: o que ela decide, quais erros honestos cobre, o que fica fora do escopo e qual ferramenta real comprova a leitura que ela faz da entrada. Onde uma ferramenta real resolve a questão, a saída verdadeira dela é capturada e usada como referência nos testes.

## A evidência acompanha o trabalho

Uma afirmação como "os testes passam" só é aceita com a prova. Scripts criam essa prova e a prendem ao conteúdo exato a que ela se refere. Se o conteúdo muda, a prova deixa de valer.

O mesmo princípio vale para o andamento. A issue, a branch e os pull requests dizem onde a entrega está, então outra sessão, ou outro agente, continua sem o chat original.

## Várias entregas ao mesmo tempo

Entregas independentes andam em paralelo, cada uma no próprio workspace, com clones e ambiente próprios. Elas dividem a mesma máquina, então o trabalho pesado, como uma suíte completa de testes, primeiro pede admissão: um registro único da máquina decide quando ele pode começar sem atrapalhar uma medição nem esgotar o computador.

## O que a orientação de engenharia cobre

| Área | Principais tecnologias |
|---|---|
| **Backend** | Java, Quarkus, programação reativa, arquitetura hexagonal |
| **Frontend e mobile** | Next.js, Angular, Flutter |
| **Dados** | PostgreSQL, migrações sem parada, Redis, MongoDB, ClickHouse, busca vetorial |
| **Segurança e identidade** | Keycloak, OAuth 2.1, Kong Gateway, modelagem de ameaças, gestão de segredos |
| **Infraestrutura** | AWS, Terraform, Docker, GitHub Actions, Go para agentes de borda |
| **Mensageria** | Kafka, captura de mudanças de dados (CDC), Amazon SQS |
| **Qualidade** | JUnit, Testcontainers, Playwright, k6 |
| **Observabilidade** | OpenTelemetry, Prometheus, Grafana, Loki |

O harness não depende de nenhum projeto: cada workspace declara os próprios repositórios, a documentação e o quadro num arquivo de configuração.
