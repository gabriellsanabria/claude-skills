# Templates: Frontend (React + TypeScript)

Espelha do lado do cliente os padrões de `auth-rbac-templates.md` e
`billing-entitlements-templates.md`. Exemplos usam Firebase client SDK +
React Query, mas a estrutura vale pra qualquer combinação equivalente.

---

## `apiFetch` / `publicFetch`

```ts
let _on402: ((detail: PlanLimitDetail | null) => void) | null = null;

// Variável de módulo, não React state — evita acoplar o interceptor a um
// componente específico ou reconstruir a função a cada render.
export function register402Handler(handler: (detail: PlanLimitDetail | null) => void): void {
  _on402 = handler;
}

export class ApiError extends Error {
  constructor(message: string, public status: number, public detail?: unknown) {
    super(message);
  }
}

async function fetchWithTimeout(url: string, options: RequestInit, timeoutMs = 15000): Promise<Response> {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), timeoutMs);
  try {
    return await fetch(url, { ...options, signal: controller.signal });
  } finally {
    clearTimeout(timeout);
  }
}

async function getIdToken(): Promise<string> {
  const user = auth.currentUser;
  if (!user) throw new Error("Usuário não autenticado.");
  return await user.getIdToken(false); // SDK cuida do refresh automático — nunca persistir o token
}

export async function apiFetch<T>(path: string, options: RequestInit = {}): Promise<T> {
  const token = await getIdToken();
  const response = await fetchWithTimeout(`${API_URL}/api/v1${path}`, {
    ...options,
    credentials: "include", // manda o cookie __session junto
    headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}`, ...options.headers },
  });
  if (!response.ok) {
    const body = await response.json().catch(() => ({}));
    if (response.status === 402 && _on402) {
      _on402(typeof body?.detail === "object" ? body.detail : null);
    }
    throw new ApiError(body?.detail?.message ?? "Erro na requisição.", response.status, body?.detail);
  }
  return response.status === 204 ? (undefined as T) : response.json();
}

export async function publicFetch<T>(path: string, options: RequestInit = {}): Promise<T> {
  const response = await fetchWithTimeout(`${API_URL}/api/v1${path}`, {
    ...options,
    headers: { "Content-Type": "application/json", ...options.headers },
  });
  if (!response.ok) {
    const body = await response.json().catch(() => ({}));
    throw new ApiError(body?.detail?.message ?? "Erro na requisição.", response.status, body?.detail);
  }
  return response.status === 204 ? (undefined as T) : response.json();
}
```

---

## Bridge de sessão assíncrona (`AuthContext`)

`onAuthStateChanged` do Firebase dispara numa cadeia paralela ao próprio
`signIn`/`signUp`. Sem uma ponte explícita, o `getMe()` que sincroniza o
perfil do servidor corre antes do cookie de sessão terminar de ser criado —
e como o backend prioriza cookie sobre Bearer de forma estrita (regra 1.3 do
`SKILL.md`), ele nunca cai pro Bearer mesmo que o cookie esteja desatualizado.

```ts
const sessionReadyRef = useRef<Promise<void> | null>(null);

async function signIn(email: string, password: string) {
  const result = await signInWithEmailAndPassword(auth, email, password);
  sessionReadyRef.current = (async () => {
    await result.user.getIdToken(true);       // força refresh — auth_time precisa ser recente
    await apiAuth.createSession().catch(() => {});
  })();
  await sessionReadyRef.current;
  await refreshServerProfile();
}

async function refreshServerProfile() {
  // depois de qualquer mudança de custom claim (ex.: onboarding), o cookie
  // precisa ser recriado — ele é um retrato fixado no momento da emissão,
  // não se atualiza sozinho.
  await auth.currentUser?.getIdToken(true);
  await apiAuth.createSession().catch(() => {});
  const profile = await apiAuth.getMe();
  setServerProfile(profile);
}

async function logout() {
  // revogar no backend ANTES do signOut local — depois do signOut,
  // getIdToken() já não funciona mais pra autenticar a chamada de revogação.
  await apiAuth.logout().catch(() => {});
  await signOut(auth);
}
```

Nota de robustez: `createSession()` pode ter uma janela curta de propagação
depois de um `revoke_refresh_tokens` imediatamente anterior (ex.: logout
seguido de novo login rápido) — um retry único com delay curto (~1.5s)
resolve na prática.

---

## `useSubscription` (React Query)

```ts
export function useSubscription() {
  const { serverProfile } = useAuth();
  const tenantId = serverProfile?.tenant_id ?? null;

  const subQuery = useQuery<Subscription | null>({
    queryKey: ["subscription", tenantId],
    queryFn: () => subscriptionApi.getSubscription(),
    enabled: !!tenantId,
    staleTime: 3 * 60_000,
  });

  const plansQuery = useQuery<Plan[]>({
    queryKey: ["plans"],
    queryFn: () => subscriptionApi.getPlans(),
    enabled: !!tenantId,
    staleTime: 60 * 60_000, // planos mudam raramente — cache mais longo
  });

  const subscription = subQuery.data;
  const isPro = subscription?.status === "trialing" || subscription?.status === "active";

  return {
    subscription,
    plans: plansQuery.data ?? [],
    isLoading: subQuery.isLoading,
    error: subQuery.error,
    refetch: subQuery.refetch,
    isPro,
    isFree: !isPro,
    trialDaysRemaining: subscription?.trial_days_remaining ?? null,
  };
}
```

---

## Modal de upgrade com cooldown

```ts
const COOLDOWN_MS = 5 * 60 * 1000;
const COOLDOWN_KEY = "app_upgrade_modal_last_shown";

const isOpenRef = useRef(false);

register402Handler((detail) => {
  if (isOpenRef.current) return; // já está aberto — não empilha
  const lastShown = parseInt(sessionStorage.getItem(COOLDOWN_KEY) ?? "0", 10);
  if (Date.now() - lastShown < COOLDOWN_MS) return; // cooldown ativo
  openUpgradeModal({ feature: detail?.feature ?? undefined });
});

function closeUpgradeModal() {
  // grava o timestamp no FECHAMENTO, não na abertura — o cooldown conta a
  // partir de quando o usuário dispensou o modal, não de quando apareceu.
  sessionStorage.setItem(COOLDOWN_KEY, String(Date.now()));
  setIsOpen(false);
  isOpenRef.current = false;
}
```

---

## Guarda de rota (`RequireTenant`)

Espelha `require_active_subscription_for_write` do backend, mas no nível de
UI inteira — não escrita isolada. Dado nunca some, só a interface muda.

```tsx
function RequireTenant({ children }: { children: ReactNode }) {
  const { serverProfile, isLoading } = useAuth();

  if (isLoading) return <Skeleton />;
  if (!serverProfile?.tenant_id) return <Redirect to="/onboarding" />;

  if (serverProfile.subscription_status === "past_due" ||
      serverProfile.subscription_status === "cancelled") {
    return <SubscriptionBlockedScreen status={serverProfile.subscription_status} />;
  }
  // status "active" com plano free (downgrade deliberado) e "trialing"
  // NÃO bloqueiam — só past_due/cancelled bloqueiam a UI inteira.

  return <>{children}</>;
}
```
