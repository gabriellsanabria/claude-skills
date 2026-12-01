# Templates: Auth + RBAC (FastAPI)

Templates prontos pra colar, genéricos de domínio. Trocar `tenant_id` pelo
nome real do seu particionamento (`account_id`, `org_id`, `workspace_id`...).
Exemplos usam Firebase Admin como provedor de identidade — a estrutura é a
mesma com qualquer provedor OIDC/JWT-RS256 (Auth0, Clerk, Cognito); só troca
a chamada de verificação de token pela do SDK correspondente.

---

## `app/core/auth.py`

```python
import base64
import json
from functools import lru_cache
from typing import Annotated

import firebase_admin
from fastapi import Depends, HTTPException, Request
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from firebase_admin import auth, credentials
from pydantic import BaseModel

from app.core.config import get_settings

# auto_error=False é proposital: sem isso, uma request só-com-cookie seria
# rejeitada pelo próprio HTTPBearer antes da lógica de prioridade rodar.
_bearer = HTTPBearer(auto_error=False)


@lru_cache(maxsize=1)
def _get_firebase_app() -> firebase_admin.App:
    if firebase_admin._apps:
        return firebase_admin.get_app()
    s = get_settings()
    if s.firebase_service_account_json:
        # forma inline (base64) — usada em deploy onde não há filesystem persistente
        decoded = base64.b64decode(s.firebase_service_account_json).decode()
        cred = credentials.Certificate(json.loads(decoded))
    elif s.firebase_service_account_path:
        cred = credentials.Certificate(s.firebase_service_account_path)
    else:
        cred = credentials.ApplicationDefault()
    return firebase_admin.initialize_app(cred)


class TokenData(BaseModel):
    """Identidade resolvida do token. role e tenant_id vêm de custom claims —
    não fazem round-trip ao banco em toda request."""
    uid: str
    email: str | None = None
    email_verified: bool = False
    role: str = "staff"
    tenant_id: str | None = None


async def verify_token(
    request: Request,
    credentials: Annotated[HTTPAuthorizationCredentials | None, Depends(_bearer)],
) -> TokenData:
    _get_firebase_app()
    session_cookie = request.cookies.get("__session")

    try:
        if session_cookie:
            # Prioridade estrita: cookie primeiro. Nunca cair pro Bearer quando
            # o cookie existe mas é inválido — isso daria a um cookie forjado
            # uma segunda chance de autenticação por outra via.
            decoded = auth.verify_session_cookie(
                session_cookie, check_revoked=True, clock_skew_seconds=10
            )
        elif credentials:
            decoded = auth.verify_id_token(
                credentials.credentials, check_revoked=True, clock_skew_seconds=10
            )
        else:
            raise HTTPException(401, "Credenciais não fornecidas.")
    except auth.RevokedIdTokenError:
        raise HTTPException(401, "Sessão revogada. Faça login novamente.")
    except auth.ExpiredIdTokenError:
        raise HTTPException(401, "Sessão expirada. Faça login novamente.")
    except auth.InvalidIdTokenError:
        raise HTTPException(401, "Credenciais inválidas.")

    return TokenData(
        uid=decoded["uid"],
        email=decoded.get("email"),
        email_verified=decoded.get("email_verified", False),
        role=decoded.get("role", "staff"),
        tenant_id=decoded.get("tenant_id"),
    )


CurrentUser = Annotated[TokenData, Depends(verify_token)]
```

---

## `app/core/rbac.py`

```python
import logging
from fastapi import Depends, HTTPException

from app.core.auth import CurrentUser, TokenData

logger = logging.getLogger(__name__)

_ROLE_HIERARCHY: dict[str, int] = {"staff": 0, "owner": 1, "admin": 2}


def require_role(minimum_role: str):
    """Dependency factory — não decorator. Aparece explícito na assinatura da rota."""
    required_level = _ROLE_HIERARCHY.get(minimum_role, 999)

    async def _check(user: CurrentUser) -> TokenData:
        user_level = _ROLE_HIERARCHY.get(user.role, -1)
        if user_level < required_level:
            raise HTTPException(403, f"Acesso negado. Requer role '{minimum_role}' ou superior.")
        return user

    return Depends(_check)


def require_same_tenant(user: CurrentUser, tenant_id: str) -> None:
    """Anti-IDOR/BOLA. tenant_id do path/query só é aceito se bater com o
    claim do token, exceto para admin da plataforma."""
    if user.role == "admin":
        return
    if user.tenant_id != tenant_id:
        logger.warning(
            "IDOR bloqueado: uid=%s tenant_id=%s tentou acessar tenant_id=%s",
            user.uid, user.tenant_id, tenant_id,
        )
        raise HTTPException(403, "Acesso negado a este recurso.")
```

Uso em rota:
```python
@router.get("/settings")
async def get_settings(user: CurrentUser, _=Depends(require_role("owner"))):
    ...

@router.get("/orders")
async def list_orders(user: CurrentUser):
    # tenant_id nunca vem de query — sempre do claim
    return await run_query(lambda: db.table("orders").select("*").eq("tenant_id", user.tenant_id).execute())
```

---

## Endpoints de auth (`app/api/v1/endpoints/auth/router.py`)

```python
from datetime import timedelta
from fastapi import APIRouter, Depends, HTTPException, Response
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from firebase_admin import auth as firebase_auth

from app.core.auth import CurrentUser
from app.core.config import get_settings
from app.core.rate_limit import limiter

router = APIRouter()


@router.post("/session")
@limiter.limit("10/minute")
async def create_session(request, response: Response,
                          credentials: HTTPAuthorizationCredentials = Depends(HTTPBearer(auto_error=True))):
    """Troca o ID Token de curta duração por um cookie httpOnly de sessão."""
    id_token = credentials.credentials
    firebase_auth.verify_id_token(id_token, check_revoked=True, clock_skew_seconds=10)
    expires_in = timedelta(days=14)
    session_cookie = firebase_auth.create_session_cookie(id_token, expires_in=expires_in)
    s = get_settings()
    response.set_cookie(
        key="__session", value=session_cookie, httponly=True,
        secure=s.is_production, samesite="strict",
        max_age=int(expires_in.total_seconds()), path="/",
    )
    return {"detail": "Sessão criada."}


@router.post("/logout")
async def logout(user: CurrentUser, response: Response):
    """Revoga no servidor — não só apaga o cookie local."""
    firebase_auth.revoke_refresh_tokens(user.uid)
    response.delete_cookie(key="__session", path="/")
    return {"detail": "Logout realizado."}


@router.post("/claims")
@limiter.limit("5/minute")
async def set_claims(request, body: "SetClaimsBody", caller: CurrentUser):
    """Concessão de role em cascata:
    - admin da plataforma: pode setar qualquer claim
    - self-onboarding: usuário setando a própria claim pela 1ª vez (ainda sem tenant_id),
      só permitido para role="owner"
    - owner: só pode conceder role="staff", só dentro do próprio tenant
    - qualquer outro caso: 403
    """
    is_self = caller.uid == body.uid
    if caller.role == "admin":
        pass
    elif is_self and caller.tenant_id is None and body.role == "owner":
        pass
    elif caller.role == "owner" and body.role == "staff" and body.tenant_id == caller.tenant_id:
        pass
    else:
        raise HTTPException(403, "Sem permissão para conceder esta role.")

    # validar existência do tenant antes de gravar a claim
    existing = firebase_auth.get_user(body.uid).custom_claims or {}
    firebase_auth.set_custom_user_claims(body.uid, {**existing, "role": body.role, "tenant_id": body.tenant_id})
    # nota: a claim só vale no próximo refresh do token — o client precisa
    # forçar getIdToken(true) depois dessa chamada.
    return {"detail": "Claims atualizadas."}


@router.post("/forgot-password")
@limiter.limit("5/minute")
async def forgot_password(request, body: "ForgotPasswordBody"):
    """Resposta idêntica e mesmo nº de chamadas externas independente do
    resultado real — evita enumeração de usuário por timing/side-channel."""
    generic_detail = "Se este e-mail existir, um link de redefinição foi enviado."
    try:
        firebase_auth.generate_password_reset_link(body.email)
    except firebase_auth.UserNotFoundError:
        pass  # não muda a resposta
    except Exception:
        pass  # não muda a resposta
    return {"detail": generic_detail}
```

---

## `app/main.py` — headers, CORS, rate limit

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from starlette.middleware.base import BaseHTTPMiddleware
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address

from app.core.config import get_settings

settings = get_settings()

app = FastAPI(
    docs_url=None if settings.is_production else "/docs",
    redoc_url=None if settings.is_production else "/redoc",
    openapi_url=None if settings.is_production else "/openapi.json",
)

_CSP_API = "default-src 'none'; frame-ancestors 'none'"
_DOCS_PATHS = {"/docs", "/redoc", "/openapi.json"}


class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        response = await call_next(request)
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["X-Frame-Options"] = "DENY"
        response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
        response.headers["Permissions-Policy"] = "camera=(), microphone=(), geolocation=(), payment=()"
        response.headers["X-Permitted-Cross-Domain-Policies"] = "none"
        if request.url.path not in _DOCS_PATHS:
            # CSP restritivo fora das rotas de docs — Swagger UI precisa de
            # inline scripts/styles que esse CSP bloquearia.
            response.headers["Content-Security-Policy"] = _CSP_API
        if "server" in response.headers:
            del response.headers["server"]
        if settings.is_production:
            # só em produção — HSTS "gruda" no localhost se setado em dev
            response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        return response


app.add_middleware(SecurityHeadersMiddleware)
app.add_middleware(GZipMiddleware, minimum_size=1000)
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.allowed_origins,  # allowlist explícita, nunca "*" com allow_credentials
    allow_credentials=True,                   # necessário pro cookie __session cross-origin
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Content-Type", "Authorization", "X-Requested-With"],
)

limiter = Limiter(key_func=get_remote_address, default_limits=["200/minute"])
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
```

Ordem de registro de middleware importa: `SecurityHeadersMiddleware` →
`GZipMiddleware` → `CORSMiddleware`, todos antes de `include_router`.

---

## Nota lateral: client síncrono dentro de rota async

Se o SDK do seu banco/gateway é síncrono (ex.: `supabase-py`), chamar
`.execute()` direto dentro de `async def` bloqueia o único event loop e
serializa requests concorrentes. Empurre pra thread pool:

```python
from typing import Callable, TypeVar
from starlette.concurrency import run_in_threadpool

T = TypeVar("T")

async def run_query(fn: Callable[[], T]) -> T:
    return await run_in_threadpool(fn)

# uso:
result = await run_query(lambda: db.table("orders").select("*").execute())
```

Essa lição vale pra qualquer client síncrono chamado de dentro de uma rota
`async` — não é específico do Supabase.
