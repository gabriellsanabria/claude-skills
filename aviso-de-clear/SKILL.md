---
name: aviso-de-clear
description: Regra de contexto para agentes de código. Use SEMPRE que a sessão estiver longa e cara em tokens, depois de um aviso de contexto resumido, ao fechar uma tarefa ou fase numa sessão que já fez muita coisa, ou quando o usuário reclamar de gasto. Manda gravar a passagem, avisar o usuário que precisa de /clear e TRAVAR: nenhuma ação até ele limpar.
---

# Aviso de /clear

Contexto longo gasta token em toda resposta. Quando a sessão pesa, o agente avisa, grava a passagem e para. Só o usuário limpa (`/clear`).

## Quando avisar

O agente não mede o contexto com precisão. Estime e erre para o lado de avisar, sempre num **ponto seguro** (entre tarefas, nunca no meio de uma edição). Avise se qualquer um valer:

1. O sistema avisou que o contexto foi resumido ou compactado.
2. A sessão já fechou 3 ou mais tarefas, ou fez mais de umas 150 chamadas de ferramenta, ou já passou de umas 3 horas.
3. Você percebe que está relendo o que já leu, repetindo explicação ou perdendo um fato antigo.
4. O usuário diz que está caro ou pede para limpar.

Não avise com o trabalho pela metade. Antes, deixe o estado consistente: termine o menor passo coerente ou reverta o que está solto, e anote no que falta.

## O que fazer, nesta ordem

1. **Gravar a passagem** (com a "Mensagem de retomada" no topo, a mesma que irá ao chat) em `docs/handoff/HANDOFF-<PAPEL>-AAAA-MM-DD.md`. Conteúdo curto: papel e nome da sessão, regras combinadas com o usuário, estado (o que está no ar, commits), o que está em andamento e o que falta, pendências do usuário, armadilhas. Nunca segredo, senha, token ou chave. Não commite o arquivo.
2. **Avisar o usuário** com este formato fixo. A mensagem de retomada é OBRIGATÓRIA, vai inteira no chat, dentro de um bloco de código (para copiar de uma vez), e a MESMA mensagem fica também no topo da passagem, sob o título "Mensagem de retomada". Aviso sem a mensagem completa não vale: o usuário cola essa mensagem depois do /clear para o novo contexto assumir o trabalho.

   > PRECISO DE /clear
   > Motivo: <1 linha>
   > Passagem: <caminho do arquivo>
   > Mensagem para colar depois do /clear:
   > ```
   > <prompt de retomada de 3 a 5 linhas, autossuficiente: papel da sessão, caminho da passagem para ler, "não começar trabalho novo nem ação irreversível sem o meu sim", e "diga em 3 linhas o que entendeu e aguarde atribuição">
   > ```

3. **TRAVAR.** Depois do aviso, não execute nada: nenhuma ferramenta, nenhum commit, nenhum push, nenhuma mensagem a outra sessão, nenhuma leitura. Se o usuário escrever outra coisa antes de limpar, responda só "Aguardando seu /clear" e repita o caminho da passagem.
4. A trava só termina quando o contexto for limpo. Depois do /clear o agente não lembra de nada e retoma pela passagem.

## Proibido

- Continuar trabalhando "só mais uma tarefa" depois de avisar.
- Pedir que outra sessão faça o que você está travado de fazer.
- Gravar segredo na passagem.
- Avisar a cada resposta: um aviso por sessão, até o usuário limpar.
- Avisar sem a mensagem de retomada completa no chat, ou deixar que um relatório de subagente chegue depois e a empurre para fora da vista: se isso acontecer, repita só o bloco da mensagem.
