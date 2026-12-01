---
name: saas-foundation
description: >
  Framework de referência para fundação segura de SaaS multi-tenant —
  autenticação, RBAC, anti-IDOR/BOLA, isolamento por tenant e
  billing/entitlements com modelo PLG. Extraído e validado em produção.
  Consultar SEMPRE que desenhar ou revisar auth, autorização,
  particionamento de dados por tenant ou lógica de assinatura em
  qualquer projeto novo ou existente.
---

Este framework não é teórico. É o padrão que roda hoje em produção num SaaS
real, testado contra o checklist OWASP WSTG. Cada regra abaixo
existe porque resolveu um problema concreto — quando relevante, o problema
original está descrito no arquivo de `references/` correspondente.

Os templates em `references/` usam nomenclatura genérica (`tenant_id`, não
`store_id`). Adapte os nomes ao seu domínio, mas não reintroduza os
mesmos erros que essa nomenclatura genérica já corrigiu.

---

## 1 — Identidade e sessão

**REGRA 1.1 — Identidade é validada por um provedor externo, nunca por segredo próprio.**
Nada de HMAC caseiro com uma `SECRET_KEY` sua para assinar tokens de sessão.
Use um provedor de identidade com JWT assinado por chave assimétrica (RS256) —
Firebase Auth, Auth0, Clerk, Cognito. Você nunca guarda senha, nunca reinventa
hashing, nunca tem uma chave simétrica que se vazar derruba todo o sistema de
uma vez.

**REGRA 1.2 — Uma única dependency resolve a identidade em toda rota autenticada.**
```
# ERRADO — cada rota decodifica o token do seu jeito
@router.get("/x")
async def x(authorization: str = Header(...)):
    token = authorization.replace("Bearer ", "")
    payload = jwt.decode(token, ...)  # duplicado em toda rota, fácil de esquecer o check_revoked
```
```
# CORRETO — uma dependency, tipada, reusada via alias
CurrentUser = Annotated[TokenData, Depends(verify_token)]

@router.get("/x")
async def x(user: CurrentUser):
    ...
```
Ver `references/auth-rbac-templates.md` para o `verify_token()` completo.

**REGRA 1.3 — Dupla via de credencial, com prioridade estrita.**
Cookie `httpOnly`/`Secure`/`SameSite=Strict` é o caminho preferencial (imune a
roubo via XSS). Bearer token é fallback — só quando **não existe** cookie, nunca
como fallback de "cookie inválido". Se um cookie forjado/expirado pudesse ser
descartado a favor de um Bearer legítimo, um invasor ganharia uma segunda
chance de autenticação por outra via.

**REGRA 1.4 — Revogação é ativa, não só por expiração.**
Toda validação de token/cookie usa `check_revoked=True` (ou equivalente do seu
provedor). Sem isso, um `logout` só apaga o cookie do lado do cliente — o
token continua válido no servidor até expirar sozinho. `POST /logout` deve
revogar no provedor (`revoke_refresh_tokens` ou similar), matando a sessão de
verdade.

**REGRA 1.5 — Fluxos de recuperação de senha são anti-enumeração.**
`forgot-password` sempre retorna a mesma resposta genérica e faz exatamente
o mesmo número de chamadas externas, exista ou não o e-mail. Response
diferente ou chamada a mais/a menos vaza se aquele e-mail tem conta.

---

## 2 — RBAC

**REGRA 2.1 — Hierarquia numérica simples, não enum de permissões granulares.**
```
# CORRETO
_ROLE_HIERARCHY: dict[str, int] = {"staff": 0, "owner": 1, "admin": 2}

def require_role(minimum_role: str):
    required_level = _ROLE_HIERARCHY.get(minimum_role, 999)
    async def _check(user: CurrentUser) -> TokenData:
        if _ROLE_HIERARCHY.get(user.role, -1) < required_level:
            raise HTTPException(403, f"Acesso negado. Requer role '{minimum_role}' ou superior.")
        return user
    return Depends(_check)
```
Uso: `@router.get("/settings") async def f(user: CurrentUser, _=Depends(require_role("owner")))`.
Isso cobre 90% dos casos de SaaS B2B (staff < owner < admin da plataforma).
Só migre para permissões granulares (RBAC com matriz ação×recurso) quando
tiver um caso de uso real que a hierarquia não resolve — não antes.

**REGRA 2.2 — RBAC é dependency, não decorator ad-hoc por rota.**
Decorators customizados por rota (`@only_owner`, `@admin_required`) fragmentam
a lógica e são fáceis de esquecer numa rota nova. Uma dependency factory
centraliza o comportamento e aparece explicitamente na assinatura da função —
quem lê a rota vê o requisito de acesso sem abrir outro arquivo.

---

## 3 — Anti-IDOR/BOLA e isolamento multi-tenant

Esta é a seção mais crítica. IDOR/BOLA (Broken Object Level Authorization) é
consistentemente a vulnerabilidade nº1 em APIs multi-tenant — é o que acontece
quando o tenant_id vem de um lugar que o cliente controla.

**REGRA 3.1 — `tenant_id` nunca vem do cliente para o próprio recurso do usuário.**
```
# ERRADO — tenant_id do body é confiável?
@router.get("/orders")
async def list_orders(tenant_id: str, user: CurrentUser):
    return db.table("orders").select("*").eq("tenant_id", tenant_id).execute()
    # nada impede um usuário autenticado de trocar tenant_id na query string
```
```
# CORRETO — tenant_id vem do claim assinado do próprio token
@router.get("/orders")
async def list_orders(user: CurrentUser):
    return db.table("orders").select("*").eq("tenant_id", user.tenant_id).execute()
```
A única exceção legítima é `role == "admin"` explicitamente verificado antes
de aceitar um `tenant_id` de query/path — nunca implícito.

**REGRA 3.2 — A checagem de tenant é uma função central, não um `if` espalhado.**
```
def require_same_tenant(user: CurrentUser, tenant_id: str) -> None:
    if user.role == "admin":
        return
    if user.tenant_id != tenant_id:
        logger.warning("IDOR bloqueado: uid=%s tenant_id=%s tentou acessar tenant_id=%s",
                        user.uid, user.tenant_id, tenant_id)
        raise HTTPException(403, "Acesso negado a este recurso.")
```
Logar toda tentativa bloqueada — é o sinal mais barato que você tem de scanning
automatizado ou de um bug no frontend vazando IDs de outro tenant.

**REGRA 3.3 — Operações em massa verificam TODOS os IDs antes de agir.**
```
# ERRADO — confia que todo ID do lote pertence ao tenant do usuário
for item_id in body.ids:
    db.table("orders").delete().eq("id", item_id).execute()
```
```
# CORRETO — resolve o conjunto real de IDs do tenant primeiro, compara
found = db.table("orders").select("id").in_("id", body.ids).eq("tenant_id", user.tenant_id).execute()
found_ids = {r["id"] for r in found.data}
for item_id in body.ids:
    if item_id not in found_ids:
        raise HTTPException(403, f"Acesso negado: {item_id}")
```
Um bulk-delete que processa item a item sem essa verificação prévia é um IDOR
em lote — um único ID de outro tenant misturado no payload apaga dado alheio.

**REGRA 3.4 — Claim-based isolation é suficiente até você precisar de verdade de multi-organização.**
Guardar `role` + `tenant_id` como custom claim do próprio token (em vez de uma
tabela de junção `user_tenant_roles` many-to-many) resolve o caso comum: um
usuário pertence a um tenant só. É mais simples de implementar e mais barato
de verificar (sem round-trip ao banco a cada request). Ver estudo de caso em
`references/threat-model-checklist.md` sobre quando isso deixa de bastar
(multi-organização real, um usuário em vários tenants) e o trade-off de migrar
para tabela relacional.

---

## 4 — Billing / Entitlements (modelo PLG)

**REGRA 4.1 — Expiração é lazy, calculada na leitura, nunca por cron.**
Trial vencido ou período pago vencido não é detectado por um job rodando de
hora em hora — é resolvido dentro da própria função que busca a assinatura,
toda vez que ela é chamada (todo `GET`, todo entitlement check). Isso elimina
uma classe inteira de bug ("o cron não rodou", "o cron rodou duas vezes") e
garante que o estado está sempre correto no momento do uso, não no momento do
último cron.

**REGRA 4.2 — Downgrade automático, nunca bloqueio abrupto de leitura.**
Assinatura vencida degrada para o plano gratuito (leitura sempre liberada,
escrita condicionada a entitlement) — não apaga dado, não derruba a conta.
`GET` nunca é bloqueado por causa de billing; só escrita (`POST`/`PUT`/`PATCH`/
`DELETE`) é condicionada.

**REGRA 4.3 — Entitlement check é dependency factory, parametrizada por feature.**
```
def require_entitlement(feature: str, allow_read: bool = True):
    async def _check(request: Request, user: CurrentUser) -> None:
        if allow_read and request.method == "GET":
            return
        sub = get_current_subscription(user.tenant_id)  # já resolve lazy expiry
        if user.role == "admin":
            return
        entitlements = _degraded_entitlements() if sub["status"] in ("cancelled", "past_due") else sub["plan"]["entitlements"]
        if not entitlements.get(feature, False):
            raise HTTPException(402, detail={"code": "upgrade_required", "feature": feature})
    return Depends(_check)
```
Ver `references/billing-entitlements-templates.md` para o schema SQL completo
e a versão com grace period.

**REGRA 4.4 — Gateway de pagamento é um adapter substituível, nunca acoplado ao core.**
A lógica de trial/entitlement/status não sabe nada sobre Stripe/PagarMe/outro
gateway — só conhece uma máquina de estados (`trialing → active → past_due →
cancelled`). O gateway só faz duas coisas: iniciar checkout e mapear eventos
de webhook para transições dessa máquina de estados. Trocar de gateway não
deveria tocar em nenhuma rota de negócio.

---

## 5 — Camadas de infraestrutura

**REGRA 5.1 — Clients externos pesados são singleton por processo.**
```
@lru_cache(maxsize=1)
def get_identity_provider(): ...

@lru_cache(maxsize=1)
def get_db_client(): ...
```
Recriar o client do Firebase/Supabase/Stripe a cada request desperdiça conexão
e handshake. Um singleton via cache resolve isso sem precisar de um framework
de DI.

**REGRA 5.2 — Security headers, CORS e rate limit são middlewares globais, independentes de rota.**
Não são decisão por endpoint — são camada de infraestrutura aplicada uma vez:
`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
`Content-Security-Policy` restritivo (com exceção explícita para as rotas de
docs, que precisam de inline scripts), `Strict-Transport-Security` só em
produção (nunca em dev, senão HSTS "gruda" no `localhost`), CORS com allowlist
explícita de origem (nunca `*` quando `allow_credentials=True`), rate limit
default global com override mais restrito nas rotas sensíveis (`/session`,
`/claims`, `/forgot-password`).

---

## Checklist rápido antes de considerar a fundação pronta

- [ ] Nenhuma rota decodifica token manualmente — tudo passa pela dependency única (`CurrentUser`)
- [ ] Cookie httpOnly tem prioridade sobre Bearer, nunca o contrário
- [ ] `/logout` revoga no servidor (provedor de identidade), não só apaga cookie local
- [ ] `forgot-password` responde igual exista ou não o e-mail
- [ ] RBAC é hierarquia numérica + dependency factory, não decorator espalhado
- [ ] `tenant_id` nunca é lido de body/query/path para o próprio recurso do usuário — só do claim
- [ ] Toda tentativa de IDOR bloqueada é logada
- [ ] Bulk operations verificam o conjunto completo de IDs contra o tenant antes de agir
- [ ] Assinatura vencida faz downgrade automático — leitura nunca é bloqueada, só escrita
- [ ] Expiração de trial/período é calculada na leitura, não por cron
- [ ] Endpoints de simulação/teste de pagamento são bloqueados em produção (`is_production` check)
- [ ] Gateway de pagamento está isolado atrás de um adapter, não espalhado pela lógica de negócio
- [ ] Security headers + CORS + rate limit são middleware global, não decisão por rota

## Referências

- `references/executive-overview.md` — versão sem jargão pra CEO/PO/Scrum Master: por que importa, os 5 pilares em linguagem de negócio, perguntas de auditoria pro time técnico, sinais de alerta
- `references/auth-rbac-templates.md` — templates completos de `auth.py`, `rbac.py`, endpoints de auth, `main.py`
- `references/billing-entitlements-templates.md` — schema SQL, `entitlements.py`, router de subscription, adapter de gateway
- `references/frontend-templates.md` — `apiFetch`, contexto de auth, hook de assinatura, guarda de rota
- `references/threat-model-checklist.md` — checklist OWASP WSTG mapeado + estudos de caso
