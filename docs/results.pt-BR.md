# Resultados

[English](./results.md) · **Português**

Meço o harness como mediria qualquer outro sistema: com uma base de comparação, um método definido e os limites à vista. As medições abaixo vêm principalmente de trabalho feito com o Claude Code.

## Qualidade num projeto real

O harness é usado num projeto privado com repositórios separados de backend, frontend e infraestrutura.

| Medida | Resultado |
|---|---|
| Entregas na base (fechadas de 23 de outubro a 26 de novembro de 2026) | 42 |
| Defeitos escapados na base | **1** |
| Pull requests com CI vermelho, nas 17 entregas que registraram todas as fases | **1 de 26** |
| Defeitos escapados encontrados nas 8 entregas medidas depois, até 24 de dezembro | **0** |

Defeito escapado é o encontrado depois da revisão e do merge, naquilo que a entrega mudou.

## O que a revisão isolada encontra

Em 28 entregas do próprio harness:

| Medida | Resultado |
|---|---|
| Achados | 625: 3 críticos, 248 importantes, 374 menores |
| Levantados na primeira onda de revisores | 494 |
| Defeitos importantes criados pelas próprias correções | 18, em 10 das 28 entregas |

A última linha é o motivo de a correção também ser revisada. Corrigir um achado é uma mudança como outra qualquer, e pode quebrar alguma coisa.

## Custo de contexto

Tudo o que é carregado antes de o trabalho começar é pago de novo em cada requisição.

| Medida | Antes | Depois |
|---|---|---|
| Contexto de um agente especialista ao começar | 74.700 a 87.300 tokens | 27.000 a 29.700 tokens |
| Tamanho da doutrina comum | 101 KB | 31 KB |

Duas mudanças explicam o ganho. Os especialistas deixaram de receber as instruções do projeto inteiro e ganharam um briefing curto, próprio. A doutrina ficou só com o que toda sessão precisa, e o resto foi para referências lidas sob demanda. Uma sessão nova passou a abrir com cerca de 28.900 tokens a menos.

A primeira linha compara as medianas por tipo de agente com um despacho de cada um dos 12 tipos depois da mudança.

## Velocidade para testar uma guarda

Para mostrar que um teste protege mesmo uma guarda, uma falha é plantada de propósito e o teste tem de detectá-la. Antes, isso rodava o arquivo de testes inteiro a cada falha.

| Medida | Antes | Depois |
|---|---|---|
| Dez falhas plantadas em cada uma de oito guardas | 3.200 s | 177 s |
| Falhas detectadas | 80 de 80 | 80 de 80 |

O ganho veio de separar a decisão de cada guarda da entrada e da saída dela, para que um caso possa rodar sozinho. Sete das oito guardas ficaram pelo menos dez vezes mais rápidas. Uma não mudou.

## O que esses números não provam

- **Começar com menos contexto ainda não é uma entrega mais barata.** Nas 8 entregas medidas até agora, o custo total variou demais para afirmar uma redução.
- **Não há grupo de controle.** O mesmo trabalho não foi repetido sem o harness, então os resultados de qualidade descrevem o que aconteceu e não isolam a causa.
- **As amostras são pequenas**, e as entregas são muito diferentes entre si.
- **Eu construí o sistema e eu o medi.** Por isso o método está descrito aqui.
- **Defeitos podem aparecer depois.** A contagem cobre o que tinha sido encontrado até a data informada.

O efeito das melhorias mais recentes será medido nas próximas entregas do projeto, contra esta mesma base.
