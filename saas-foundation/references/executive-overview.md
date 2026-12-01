# Fundação de SaaS, para quem não vai escrever o código

Para CEO, PO, Scrum Master, fundador visionário — tanto quem não sabe por
onde começar quanto quem já conhece o framework e precisa cobrar/auditar o
time técnico. Sem jargão técnico como pré-requisito; os termos técnicos
aparecem entre parênteses só pra você conseguir apontar o time pro pilar
certo em `SKILL.md`.

## Em uma frase

Todo SaaS que cobra de mais de um cliente precisa garantir 3 coisas antes de
vender a primeira assinatura: que ninguém entra na conta de outro cliente sem
senha, que ninguém vê ou mexe no dado de outro cliente mesmo estando logado
na própria conta, e que a cobrança não trava nem apaga dado quando alguém
deixa de pagar. Este framework é a receita testada dessas 3 coisas, mais o
modelo de trial/plano que sustenta a venda em si.

## Por que isso não é "depois a gente ajusta"

- É a única parte do produto onde um bug não gera um print de erro, gera
  vazamento de dado de um cliente pra outro — o pior tipo de incidente pra
  reputação e pra LGPD/GDPR.
- Corrigir isso depois que o produto já tem clientes reais é ordens de
  magnitude mais caro: migrar dado com cliente usando o sistema ao vivo, sem
  downtime, é um projeto próprio, não um PR.
- Investidor e cliente enterprise perguntam sobre isso em due diligence. Não
  ter resposta pronta atrasa negociação.
- Sem essa fundação decidida antes, cada dev resolve autenticação e cobrança
  do seu próprio jeito, projeto a projeto — o retrabalho de unificar depois é
  dobrado.

## Os 5 pilares, sem jargão técnico

1. **Quem é você** (identidade e sessão) — a pessoa logada é mesmo quem diz
   ser, e se ela sair ou for removida, o acesso morre na hora, não só quando
   o navegador "esquece" sozinho.
2. **O que você pode fazer** (papéis / RBAC) — nem todo usuário dentro da
   mesma conta pode fazer tudo. Um funcionário não deveria conseguir mudar a
   forma de pagamento; só o dono da conta.
3. **O que você pode ver** (isolamento entre clientes) — a garantia mais
   importante de todas: o Cliente A nunca, em hipótese nenhuma, acessa dado
   do Cliente B, mesmo trocando um número na URL.
4. **Quanto você paga e o que isso libera** (cobrança e limites de plano) —
   o sistema sabe sozinho quando um trial acabou ou um pagamento falhou, sem
   depender de alguém rodar uma tarefa manual, e nunca apaga dado do cliente
   por falta de pagamento, só restringe o que ele pode fazer.
5. **A casa em ordem** (infraestrutura de segurança) — as travas que
   protegem tudo isso por baixo: criptografia em trânsito, limite de
   tentativas de login, cabeçalhos de segurança do navegador.

## Como isso entra no roadmap

Regra prática: os pilares 1-3 (identidade, papéis, isolamento) precisam
existir **antes** do segundo cliente pagante entrar no sistema — não são
feature, são pré-requisito de vender pra mais de uma empresa ao mesmo tempo.
O pilar 4 (cobrança) pode nascer simples, até manual, no primeiro cliente e
crescer conforme o volume justifica automação. O pilar 5 é checklist de
lançamento, não trabalho contínuo.

Erro comum: tratar "segurança" como um sprint que cabe em qualquer lugar do
backlog. Na prática, o pilar 3 (isolamento entre clientes) é fundação
estrutural — se for feito errado no começo, toda tabela nova criada depois
herda o erro, e a correção vira uma migração de banco em produção, não um PR.

## Perguntas pra fazer ao seu time técnico

Auditoria de 10 minutos, sem precisar entender a resposta técnica — só notar
**se** a resposta existe e é direta:

- "Se eu trocar o ID de um pedido na URL pelo de outro cliente, o que
  acontece?" — resposta certa é "erro 403, acesso negado". Nunca "não devia
  dar, mas não testamos".
- "Quando um funcionário é desligado, em quanto tempo o acesso dele morre de
  verdade?" — resposta certa é "na próxima requisição". Nunca "quando o token
  expirar sozinho" (pode ser horas ou dias).
- "O que acontece com o cliente que deixa de pagar? Ele perde dado?" —
  resposta certa é "nunca perde dado, só perde funcionalidade".
- "Como vocês testam se um cliente não vê dado de outro?" — se a resposta é
  "a gente confia no código", é sinal de alerta.
- "Isso já passou por um teste de invasão (pentest) ou revisão de
  segurança?" — não precisa ser formal, mas precisa ter acontecido pelo
  menos uma vez.

## Sinais de alerta, mesmo que o time diga "está tudo certo"

- Ninguém consegue te mostrar o log de uma tentativa de acesso bloqueada,
  porque isso nunca foi registrado.
- O ID do cliente (tenant) aparece na URL ou no corpo da requisição e "a
  gente confia que o frontend nunca manda errado" — isso é o mesmo que
  confiar na palavra de quem pode estar tentando invadir.
- Existe um endpoint "só pra teste" que simula pagamento aprovado, e ele está
  no mesmo servidor de produção sem trava de ambiente.
- O plano de assinatura é checado só na hora de criar a conta, nunca de novo
  depois — ninguém percebe quando um trial vence.
- Cancelamento de assinatura apaga dado do cliente na hora, em vez de só
  restringir acesso.

## Onde ir a partir daqui

Se você é do time técnico e vai implementar: `SKILL.md` tem as regras
numeradas com código. Se você só precisa entender a arquitetura pra
conversar com o time: o diagrama de fluxo e o mapa mental (na versão visual
desta skill) mostram a mesma coisa sem código nenhum.