# Notas de uso

[English](./field-notes.md) · **Português**

Três defeitos achados usando o harness. Os três estavam nas guardas, a parte feita para evitar defeitos.

## Uma flag bloqueou o comando seguro

**O que aconteceu.** Depois de um merge, o agente tentou apagar a branch já integrada com `git branch -d`. A guarda recusou o comando como destrutivo.

**Por quê.** A regra mirava `git branch -D`, que força a remoção de uma branch não integrada. O padrão ignorava maiúsculas e minúsculas, então também casava `-d`, a forma segura, que o próprio Git se recusa a executar numa branch não integrada.

**O que mudou.** A regra passou a diferenciar maiúsculas de minúsculas, e as duas formas foram testadas: a segura passa, a forçada continua negada.

**Lição.** Uma guarda precisa de testes para o que deve permitir. Um alarme falso ensina as pessoas a contornar a guarda.

## Um build verde registrado como vermelho

**O que aconteceu.** Execuções de teste completas e bem-sucedidas foram registradas como falha.

**Por quê.** A guarda procurava na saída palavras como "fail" perto de "test". Uma linha comum de log da aplicação tinha as duas, dentro de nomes de dados de teste.

**O que mudou.** Primeiro, cada marcador de falha passou a exigir a forma que a ferramenta dele imprime. Depois, o veredito deixou de depender dessa busca: o vermelho vem do código de saída, e o verde também exige o resumo de sucesso do próprio executor de testes. Uma execução que termina sem erro, mas sem esse resumo, é dada como ilegível e não ganha crédito.

**Lição.** Texto feito para pessoas é evidência fraca. Quando a evidência não é clara, "não sei" precisa ser uma resposta válida.

## A guarda que dependia da pasta atual

**O que aconteceu.** As guardas funcionavam a partir da raiz do workspace e quebravam quando a sessão começava dentro de um dos repositórios do projeto.

**Por quê.** O assistente achava a configuração dos hooks subindo pelas pastas, mas o caminho relativo do script era resolvido a partir da pasta da sessão.

**O que mudou.** Os comandos foram ancorados na pasta que guarda a configuração, e a correção foi confirmada numa sessão real.

**Lição.** Testar a lógica não basta. O ponto em que o assistente chama a guarda faz parte da guarda.
