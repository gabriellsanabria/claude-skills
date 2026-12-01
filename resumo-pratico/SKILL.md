---
name: resumo-pratico
description: Formato de resposta pragmático para o usuário quando ele cola um pedido de outra pessoa (dev, cliente, chamado) ou pergunta "o que ele pediu e o que fizemos". Entrega em 3 blocos curtos (pediu, fizemos, resposta pronta) em linguagem simples. Usar quando o usuário disser "n entendi", "resume", "o que pediu", "o que fizemos", "resposta pronta", ou colar um pedido longo e pedir pra executar.
---

# resumo-pratico

O usuário quer entender rápido e já ter o que mandar de volta. Sem relatório técnico longo.

## Formato (sempre estes 3 blocos, nesta ordem)

**Ele pediu:** 1 a 3 frases. O problema real e o que a pessoa quer saber ou conseguir. Sem repetir a teoria dela inteira.

**Fizemos:** lista curta, 3 a 6 itens, cada um com o resultado (confirmou, não confirmou, achou X). Só fatos verificados. O que não deu pra provar, dizer em 1 frase.

**Resposta pronta:** texto que o usuário copia e cola pra pessoa, entre aspas. Curto, direto, com a conclusão e o próximo passo ou o que falta da pessoa (ex.: horário exato, print).

## Regras

1. Linguagem de quem explica pra um colega, sem jargão que não precise. Termo técnico só se for o nome real de algo (fila, worker).
2. Resultado antes de detalhe. Nada de tabela grande nem dump de log.
3. Problema que não foi resolvido ou falha de ferramenta (ex.: pull que falhou): 1 linha no fim, sem drama.
4. Nunca cortar negação, número ou horário.
5. Não terminar com pergunta genérica. Se precisar de decisão, 1 pergunta objetiva.
6. Ações irreversíveis seguem pedindo confirmação em frase completa.
