# Checklist OWASP WSTG + estudos de caso

## Checklist consolidado

| Item WSTG | Controle | Onde está o template |
|---|---|---|
| AUTHN-04 (token forjável) | JWT assinado RS256 por provedor externo, nunca segredo simétrico próprio | `auth-rbac-templates.md` §auth.py |
| AUTHN-06 (e-mail não verificado) | `email_verified` no `TokenData`, bloqueio de ações sensíveis até verificar | `auth-rbac-templates.md` §TokenData |
| AUTHN-09 (recuperação de senha) | Link de reset via provedor, nunca senha temporária em texto puro | `auth-rbac-templates.md` §forgot-password |
| AUTHZ-02 (RBAC) | Hierarquia numérica + dependency factory `require_role` | `SKILL.md` §2 |
| AUTHZ-04 (IDOR/BOLA) | `require_same_tenant`, tenant_id só do claim, verificação de bulk | `SKILL.md` §3 |
| SESS-06 (revogação de sessão) | `check_revoked=True` + `/logout` que revoga no servidor | `auth-rbac-templates.md` §verify_token |
| INPA-02 (força de senha) | Validação de senha forte no provedor de identidade ou endpoint dedicado | delegado ao provedor (Firebase/Auth0 já validam) |
| BUSLOGIC (abuso de trial) | Defesa em 3 camadas contra reuso de trial | `billing-entitlements-templates.md` §trial |
| BUSLOGIC (race condition de quota) | Trigger `BEFORE INSERT` conta dentro da transação | `billing-entitlements-templates.md` §quota |

---

## Estudo de caso 1 — Defesa em profundidade contra reuso de trial

Um trial gratuito sem cartão é o alvo mais óbvio de abuso (criar conta nova a
cada expiração). A solução de uma camada só ("checar se já teve trial antes
de criar") falha de duas formas: (a) se o registro de "já teve trial" está na
mesma tabela que é apagada quando o usuário deleta a conta, deletar+recriar
zera o registro; (b) se a checagem só acontece na criação, um UPDATE direto no
banco (ou um bug de outra rota) pode reverter o status de volta pra
`trialing`.

A solução real usa 3 camadas independentes, cada uma cobrindo o furo da
anterior:
1. Constraint `UNIQUE` no identificador do tenant — impede duas assinaturas
   simultâneas.
2. Tabela de "uso de trial" chaveada pelo identificador do **usuário** (não do
   tenant), sem FK/cascade — sobrevive a delete+recreate do tenant.
3. Trigger de banco que bloqueia qualquer UPDATE que tente voltar o status pra
   `trialing` depois que ele já saiu de lá uma vez — pega até tentativa manual
   direto no banco.

A lição generaliza: qualquer "benefício de uso único" (trial, cupom de
primeira compra, indicação) precisa da mesma pergunta — "o que acontece se o
usuário deletar e recriar a conta?" — e normalmente a resposta certa é uma
tabela de rastreio amarrada ao identificador de pessoa, não ao identificador
de conta/tenant.

---

## Estudo de caso 2 — TOCTOU de quota

"Checar antes de agir" (`if count < limite: insert`) parece correto em teste
manual e falha sob carga real: duas requisições concorrentes podem ler
`count < limite` como verdadeiro antes de qualquer uma delas completar o
INSERT — ambas passam, o limite é violado. Isso é clássico TOCTOU
(time-of-check to time-of-use).

A correção não é "adicionar um lock" na aplicação (frágil, fácil de esquecer
numa rota nova) — é mover a contagem e a checagem para dentro da mesma
transação atômica no banco, via trigger `BEFORE INSERT`. O Python continua
fazendo uma checagem otimista antes (pra devolver um erro 402 amigável em vez
de um 500 de constraint), mas a garantia real está no banco.

---

## Estudo de caso 3 — Claim-based isolation vs. tabela de junção (trade-off real)

Modelo simples: `role` + `tenant_id` gravados como custom claim no próprio
token do usuário. Resolve o caso comum (1 usuário, 1 tenant) sem round-trip ao
banco em toda request, e sem precisar de uma tabela `user_tenant_roles`
many-to-many.

Esse modelo tem um teto: quando o produto precisa de **múltiplos usuários com
papéis diferentes em múltiplos tenants ao mesmo tempo** (ex.: uma pessoa que
administra 3 contas diferentes, ou um modelo de organização/marca com várias
unidades), claim única por usuário não basta — um claim só guarda um
`tenant_id` por vez.

Um caso real: um produto SaaS chegou a modelar isso como tabela relacional
completa (organização → marca → unidade física, com uma tabela de junção
usuário↔organização carregando o papel de cada um). O modelo funcionava, mas
foi revertido antes do lançamento — decisão de produto, não limitação técnica:
a funcionalidade de multi-organização não era necessária pro público inicial,
e o modelo simples (claim-based) tinha menos superfície de bug e menos
latência.

A lição: comece com claim-based isolation. Migre para tabela de junção
relacional só quando tiver um caso de uso real de "múltiplos tenants por
usuário" — não antecipe essa complexidade sem demanda confirmada. Se migrar,
o ponto de entrada da mudança é `verify_token()`/`TokenData`: em vez de
`tenant_id: str | None`, ele passa a resolver uma lista de
`(tenant_id, role)` e toda rota que hoje lê `user.tenant_id` direto precisa
passar a receber o tenant como parâmetro explícito, validado contra essa
lista.

---

## Estudo de caso 4 — Endpoint de simulação vazando upgrade grátis

Endpoints de teste/QA para simular eventos de pagamento (ex.: "simular
pagamento bem-sucedido", "simular fim de período") são úteis pra testar todos
os estados da máquina de assinatura sem esperar o ciclo real de cobrança. O
risco: se esse endpoint existe na mesma API de produção e não tem uma
checagem de ambiente, qualquer usuário autenticado pode chamá-lo diretamente
e virar plano pago de graça — não é uma vulnerabilidade teórica, é a rota
funcionando exatamente como projetada, só que no ambiente errado.

A correção é uma linha (`if is_production: raise HTTPException(404)`), mas o
ponto de atenção é processual: todo endpoint criado "só pra QA" precisa dessa
checagem no momento em que é criado, não como revisão posterior — é fácil
esquecer depois que o endpoint já está em uso há semanas em staging.
