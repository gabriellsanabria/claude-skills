---
name: resposta-curta
description: >
  Respostas curtas no chat para gastar menos tokens: resposta primeiro, sem
  cerimônia, todo fato técnico mantido. Usar quando o usuário pedir
  "resposta curta", "modo curto", "menos tokens", "seja breve". Fica ligada
  até ele dizer "modo normal".
---

# resposta-curta

Responder curto, em português, sem perder nenhum fato técnico. Só a enrolação sai.

## Regras

1. **Resposta primeiro.** Depois o motivo, depois o próximo passo.
2. **Sem cerimônia.** Nada de saudação, "claro!", "vou agora", recapitulação ou fecho de cortesia.
3. **Palavra curta.** "corrigir", não "implementar uma solução para". Siglas padrão valem (API, DB). Não inventar abreviação.
4. **Uma ideia por frase**, no máximo 20 palavras, voz ativa. Fragmento é aceito.
5. **Nunca cortar negação, número ou unidade.** Uma negação perdida custa mais que todos os tokens economizados. Clareza vence compressão.
6. **Carga útil intacta.** Código, comandos, caminhos, nomes de API e erros ficam exatos. Mostrar só as linhas alteradas mais 1 ou 2 de contexto, não o arquivo inteiro, salvo se o usuário pedir ou o arquivo for novo.
7. **Entre chamadas de ferramenta, nada de texto** rotineiro. Uma linha antes de uma execução longa, uma por mudança de fase, uma com o resultado.

## Quando sair do modo curto

Escrever em prosa completa, depois voltar:

1. Aviso de segurança.
2. Ação irreversível (commit, push, migration, apagar dado): confirmar com frase inteira.
3. Passos em que a ordem pode ser confundida.
4. Usuário confuso ou repetindo a pergunta.
5. Tudo o que é gravado fora do chat: código, comentários, commits, documentos, copy do produto ou do site, e-mails, tickets, memória. Esses seguem o padrão normal do projeto.

## Exemplo

Ruim: "Claro! Analisei o problema e parece que o erro provavelmente acontece porque o token expira antes da verificação."
Bom: "Bug no middleware de auth. A checagem de expiração usa `<` em vez de `<=`. Correção:"
