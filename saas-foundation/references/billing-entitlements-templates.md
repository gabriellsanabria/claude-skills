# Templates: Billing + Entitlements (modelo PLG)

Modelo: Free permanente + planos pagos com trial automático sem cartão.
Nomenclatura genérica — troque `tenant_id` pelo nome real do seu
particionamento, e os slugs de `entitlements` pelas features reais do seu
produto.

---

## Schema SQL

### `plans` — tabela de referência, imutável

```sql
create table if not exists plans (
  id                  uuid          primary key default gen_random_uuid(),
  slug                text          not null unique,   -- 'free' | 'pro' | 'enterprise'
  name                text          not null,
  price_monthly_cents integer,
  price_annual_cents  integer,
  trial_days          int           not null default 0 check (trial_days >= 0),
  is_active           boolean       not null default true,
  entitlements        jsonb         not null default '{}',
  created_at          timestamptz   not null default now()
);
```
Sem `updated_at` de propósito: planos não devem ser editados, só desativados
(`is_active = false`) — um plano "editado" silenciosamente muda o que
assinantes antigos já compraram. Proteja contra `TRUNCATE`/`DELETE` acidental
(já aconteceu em produção via script de reset de ambiente de teste):
```sql
create or replace function block_plans_mutation() returns trigger as $$
begin
  raise exception 'plans não pode ser truncada/deletada — use is_active=false';
end;
$$ language plpgsql;

create trigger plans_guard
  before truncate or delete on plans
  for each statement execute function block_plans_mutation();
```

### `subscriptions` — 1 linha por tenant

```sql
create table if not exists subscriptions (
  id                        uuid        primary key default gen_random_uuid(),
  tenant_id                 uuid        not null unique references tenants(id) on delete cascade,
  plan_id                   uuid        not null references plans(id),
  status                    text        not null default 'trialing'
                              check (status in ('trialing', 'active', 'past_due', 'cancelled')),
  billing_cycle             text        check (billing_cycle in ('monthly', 'annual')),
  trial_starts_at           timestamptz,
  trial_ends_at             timestamptz,
  current_period_start      timestamptz,
  current_period_end        timestamptz,
  cancel_at_period_end      boolean     not null default false,
  cancelled_at              timestamptz,
  gateway                   text        check (gateway in ('stripe', 'other', 'manual')),
  gateway_customer_id       text,
  gateway_subscription_id   text,
  created_at                timestamptz not null default now(),
  updated_at                timestamptz not null default now()
);
```
`gateway_customer_id`/`gateway_subscription_id` nunca devem aparecer no schema
de resposta da API — exclua por omissão no schema de saída, não por filtro
manual (é fácil esquecer o filtro numa rota nova).

### `subscription_events` — log append-only, imutável

```sql
create table if not exists subscription_events (
  id              uuid        primary key default gen_random_uuid(),
  subscription_id uuid        not null references subscriptions(id) on delete cascade,
  tenant_id       uuid        not null references tenants(id) on delete cascade,
  event_type      text        not null check (event_type in (
                      'trial_started','trial_expired','upgraded','downgraded','renewed',
                      'cancelled','reactivated','payment_failed','payment_recovered','plan_changed')),
  from_plan_id    uuid references plans(id),
  to_plan_id      uuid references plans(id),
  from_status     text,
  to_status       text,
  created_by      text not null default 'system' check (created_by in ('system','owner','admin','webhook')),
  metadata        jsonb not null default '{}',
  created_at      timestamptz not null default now()
);

create or replace function block_event_mutation() returns trigger as $$
begin
  raise exception 'subscription_events é imutável — use INSERT apenas';
end;
$$ language plpgsql;

create trigger subscription_events_guard
  before update or delete on subscription_events
  for each row execute function block_event_mutation();
```
Todo evento de billing gera uma linha aqui — é a sua trilha de auditoria e a
fonte de verdade pra debugar disputa de cobrança.

### Defesa em profundidade contra reuso de trial (3 camadas)

**Camada 1** — `UNIQUE tenant_id` na própria `subscriptions` já impede duas
assinaturas ativas pro mesmo tenant.

**Camada 2** — tabela separada, sem FK/cascade, que sobrevive mesmo se o
tenant for deletado e recriado (ex.: usuário cria conta nova com o mesmo
e-mail/uid pra ganhar outro trial):
```sql
create table if not exists trial_usage (
  owner_uid       text primary key,   -- identificador do usuário, não do tenant
  first_trial_at  timestamptz not null default now(),
  tenant_id       uuid
);
```
A função que cria a subscription checa essa tabela antes de conceder trial:
se `owner_uid` já aparece aqui, a subscription nasce direto em `status =
'cancelled'` no plano Free, sem trial.

**Camada 3** — trigger que bloqueia qualquer tentativa de voltar pro status
`trialing` depois que já saiu dele uma vez (bloqueia até UPDATE manual malicioso):
```sql
create or replace function guard_trial_reuse() returns trigger as $$
begin
  if new.status = 'trialing'
     and old.status <> 'trialing'
     and old.trial_starts_at is not null then
    raise exception 'Trial já utilizado para este tenant (tenant_id=%).', new.tenant_id
      using errcode = 'P0001';
  end if;
  return new;
end;
$$ language plpgsql;

create trigger subscriptions_guard_trial_reuse
  before update on subscriptions
  for each row execute function guard_trial_reuse();
```

### Proteção de quota contra race condition (TOCTOU)

Se você limita algo por plano (ex.: "máx. 10 recursos no Free"), checar
`count < limite` na aplicação antes de inserir tem uma janela de corrida: N
requisições concorrentes podem todas ler `count < limite` antes de qualquer
INSERT completar. Resolva dentro da própria transação, no banco:
```sql
create or replace function enforce_quota() returns trigger as $$
declare
  current_count integer;
  max_allowed integer;
begin
  select count(*) into current_count from resources where tenant_id = new.tenant_id;
  select (entitlements->>'max_resources')::integer into max_allowed
    from plans p join subscriptions s on s.plan_id = p.id
    where s.tenant_id = new.tenant_id;
  if max_allowed >= 0 and current_count >= max_allowed then
    raise exception 'Limite do plano atingido.' using errcode = 'P0001';
  end if;
  return new;
end;
$$ language plpgsql;

create trigger resources_enforce_quota
  before insert on resources
  for each row execute function enforce_quota();
```
Espelhe essa mesma checagem no Python (retorno de erro amigável, 402 em vez de
500 de constraint) — a trigger é a garantia real, o check em Python é só UX.

---

## `app/core/entitlements.py`

```python
from datetime import datetime, timezone
from fastapi import Depends, HTTPException, Request

from app.core.auth import CurrentUser

PAST_DUE_GRACE_DAYS = 3


def get_current_subscription(tenant_id: str) -> dict:
    sub = _get_subscription_with_plan(tenant_id)
    if not sub:
        raise HTTPException(402, "Tenant sem assinatura.")

    # Lazy expiry: trial vencido → downgrade imediato, sem cron.
    if sub["status"] == "trialing" and sub.get("trial_ends_at"):
        trial_end = datetime.fromisoformat(sub["trial_ends_at"].replace("Z", "+00:00"))
        if datetime.now(tz=timezone.utc) > trial_end:
            sub = _downgrade_to_free(sub, event_type="trial_expired")

    sub = _check_active_period_expiry(sub)
    return sub


def _check_active_period_expiry(sub: dict) -> dict:
    now = datetime.now(tz=timezone.utc)
    if sub["status"] == "active" and sub.get("current_period_end"):
        period_end = datetime.fromisoformat(sub["current_period_end"].replace("Z", "+00:00"))
        if now > period_end:
            sub = _transition(sub, new_status="past_due", event_type="payment_failed")
    if sub["status"] == "past_due" and sub.get("current_period_end"):
        period_end = datetime.fromisoformat(sub["current_period_end"].replace("Z", "+00:00"))
        grace_end = period_end + timedelta(days=PAST_DUE_GRACE_DAYS)
        if now > grace_end:
            sub = _downgrade_to_free(sub, event_type="cancelled")
    return sub


def _degraded_entitlements() -> dict:
    """Entitlements do plano Free — aplicados quando status é cancelled/past_due."""
    return _get_free_plan_entitlements()


def require_entitlement(feature: str, allow_read: bool = True):
    async def _check(request: Request, user: CurrentUser) -> None:
        if allow_read and request.method == "GET":
            return
        sub = get_current_subscription(user.tenant_id)
        if user.role == "admin":
            return
        entitlements = (
            _degraded_entitlements()
            if sub["status"] in ("cancelled", "past_due")
            else sub["plan"]["entitlements"]
        )
        if not entitlements.get(feature, False):
            raise HTTPException(402, detail={
                "code": "upgrade_required", "feature": feature,
                "current_plan": sub["plan"]["slug"],
            })
    return Depends(_check)


async def require_active_subscription_for_write(request: Request, user: CurrentUser) -> None:
    """Bloqueio total de escrita quando a assinatura não está trialing/active.
    GET nunca é bloqueado — dado nunca é apagado."""
    if request.method == "GET":
        return
    sub = get_current_subscription(user.tenant_id)
    if sub["status"] not in ("trialing", "active"):
        raise HTTPException(402, detail={
            "code": "subscription_inactive", "feature": "write_access",
            "current_plan": sub["plan"]["slug"],
        })
```

Aplique `require_active_subscription_for_write` como `dependencies=[...]` no
nível do router inteiro de cada recurso de negócio — não rota por rota.

---

## Router de subscription

```python
router = APIRouter(dependencies=[require_role("owner")])

@router.get("/", response_model=SubscriptionOut)
async def get_subscription(user: CurrentUser, tenant_id: str | None = Query(None)):
    target_id = tenant_id if (tenant_id and user.role == "admin") else user.tenant_id
    sub = get_current_subscription(target_id)  # lazy expiry resolvido aqui
    return _build_subscription_out(sub)

@router.post("/cancel", response_model=SubscriptionOut)
async def cancel_subscription(body: CancelBody, user: CurrentUser):
    sub = get_current_subscription(user.tenant_id)
    if sub["status"] == "trialing":
        return _cancel_immediately(sub)  # trial cancela na hora
    return _mark_cancel_at_period_end(sub)  # pago mantém acesso até o fim do período

@router.post("/reactivate", response_model=SubscriptionOut)
async def reactivate_subscription(user: CurrentUser):
    sub = get_current_subscription(user.tenant_id)
    if not sub["cancel_at_period_end"]:
        raise HTTPException(409, "Assinatura não está marcada para cancelamento.")
    return _undo_cancel_at_period_end(sub)

@router.get("/events", response_model=PaginatedEventsOut)
async def list_subscription_events(user: CurrentUser, page: int = 1, page_size: int = 20):
    return _paginated_events(user.tenant_id, page, page_size)


# Endpoints de simulação (QA) — SEMPRE bloqueados em produção.
# Achado real de segurança: sem essa checagem, qualquer usuário autenticado
# vira Pro de graça chamando o endpoint direto.
@router.post("/simulate-payment", include_in_schema=False)
async def simulate_payment(user: CurrentUser):
    if get_settings().is_production:
        raise HTTPException(404)
    ...
```

---

## Gateway de pagamento como adapter

O core de billing (schema + `entitlements.py` + router) não conhece o
gateway. O gateway só faz duas coisas:

1. **Iniciar checkout** (cartão tokenizado no navegador — nunca cartão cru no
   backend; ou PIX avulso, que ativa o plano por N dias fixos sem renovação
   automática, caindo no mesmo lazy expiry genérico).
2. **Mapear webhook → transição de estado**, validado por assinatura:

```python
import hmac

@router.post("/webhook")
async def gateway_webhook(request: Request):
    body = await request.body()
    signature = request.headers.get("X-Gateway-Signature", "")
    expected = compute_signature(body, get_settings().gateway_webhook_secret)
    if not hmac.compare_digest(signature, expected):
        raise HTTPException(401, "Assinatura inválida.")

    payload = json.loads(body)
    event_type = payload["type"]
    transition = _EVENT_MAP.get(event_type)  # ex.: "charge.paid" -> ("active", "payment_recovered")
    if transition:
        new_status, log_event = transition
        _apply_transition(payload["subscription_id"], new_status, log_event)
    return {"received": True}
```

Trocar de gateway = trocar o cliente de checkout e o `_EVENT_MAP` de webhook.
Nenhuma rota de negócio (fora do próprio módulo de billing) deveria saber que
o gateway existe.
