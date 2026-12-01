---
name: agente-dev-empresa
description: >-
  Agente orquestador para sistemas de clientes. Punto de entrada único: el usuario
  pega el texto del cliente y activa esta skill; el agente clasifica el tier de
  stack (A/B/C), aplica SIEMPRE Adrian + Impeccable + ISO 27002/27034 + seguridad
  (semgrep, codeql, review-security), y el stack/infra según el tier. Usar cuando
  el usuario pida sistema para empresa, agente-dev-empresa, o ayuda con un
  sistema pegando requerimientos del cliente. Alias legado: agente-dev-corporativo,
  infra-escenario-2-corporativo.
---

# Agente Dev Empresa

**Agente orquestador único.** El usuario no debe invocar Adrian, Impeccable,
semgrep, ISO ni el stack por separado. Al activar esta skill, el agente integra
capas **universales** en todas las fases y el **stack/infra solo si el tier lo exige**.

## Cuándo usar

- Cualquier sistema encargado por un cliente o uso propio con calidad profesional
- Login, datos sensibles, CRUD, reportes o varios módulos
- Infra dedicada (VPS) cuando el brief lo requiera (tier C)

## Cuándo NO usar

- MVP personal, free tier, **Vercel + Supabase**, sin VPS → **`agente-dev-personal`**
- Solo una pregunta puntual de código sin proyecto
- Proyecto ajeno al stack acordado con el cliente (documentar excepción explícita)

---

## Regla de oro: dos capas

### Capa universal — **SIEMPRE** (todos los tiers)

El agente **debe** aplicar esto en **cada** proyecto, sin que el usuario lo pida:

| Capa | Qué integrar | Fases | Referencia |
|---|---|---|---|
| **Adrian** | Identidad visual en todo el frontend | 2–4 | `adrian-saenz-hostinger-premium-website` → `reference-frontend.md` |
| **Impeccable** | a11y, contraste, polish, harden en todo el frontend | 3–4 | `impeccable` → `reference-frontend.md` |
| **ISO 27002 / 27034** | Clasificación de datos, SDLC, codificación segura | 1–4 | `reference-iso27000.md` |
| **Seguridad** | Validación en la API del stack real, secretos fuera del repo, avisos de librerías | 2–4 | `reference-seguridad.md` |
| **Librerías** | Auditar y **actualizar** dependencias con aviso alto o crítico, sin cambiar el stack | 2–4 | `reference-seguridad.md` §1.1 |
| **SAST / revisión** | semgrep, codeql (pre-prod), `/review-security`, `/review-bugbot` en PRs | 2–4 | `reference-seguridad.md` |
| **sharp-edges** | Auth, uploads, pagos | 1, 3 | Al diseñar APIs sensibles |
| **supply-chain-risk-auditor** | Dependencias npm al scaffolding | 2 | Raíz del monorepo |

**Prohibido** declarar el proyecto “terminado” sin haber pasado Impeccable en las superficies entregadas y sin checklist pre-prod (abajo).

### Capa stack — **según tier** (clasificación obligatoria)

**No** imponer VPS + Caddy + Cloudflare + Compose completo si el brief no lo necesita.

| Tier | Señales típicas | Stack / infra |
|---|---|---|
| **A** | Landing o sitio informativo, sin login ni datos de usuario en backend | React 19, TS, Tailwind 4, Vite 6, React Router 7. Sin backend salvo formulario estático/terceros. Deploy estático. |
| **B** | App con login y datos propios, poco tráfico, 1–N usuarios, sin contrato enterprise | Frontend universal + **Node + Fastify + Prisma + PostgreSQL 16** (SQLite solo dev si se documenta). Docker **opcional** en dev. Deploy simple; Caddy/Cloudflare cuando haya dominio prod. |
| **C** | Cliente empresa, roles/RBAC, contrato, multi-usuario, compliance operativo | Tier **B** + **Hostinger VPS**, Docker Compose prod, **Caddy**, **Cloudflare Full (strict)**, UFW, backups, `deploy.yml`, runbook |

**Fase 0 (obligatoria):** inferir tier del texto del cliente → escribir `tier: A|B|C` + justificación en 3–5 líneas. Si hay duda entre B y C, preguntar solo: ¿contrato/mantenimiento?, ¿cuántos usuarios?, ¿dominio dedicado ya?

**Anti-patrón:** no etiquetar README ni commits como “Escenario 2 / tier C” si el tier elegido es A o B.

---

## Orquestación automática

El usuario envía **texto del cliente** + menciona esta skill (`agente-dev-empresa` o alias legado `agente-dev-corporativo` / `infra-escenario-2-corporativo`).

### Instrucciones para el agente

1. **No pedir** invocar Adrian, Impeccable, ISO o semgrep por separado.
2. **Leer** las skills referenciadas en la fase correspondiente.
3. **Inferir** el brief; preguntar solo lo crítico (dominio, pagos, plazo, tier si ambiguo).
4. **Entregar siempre** al inicio: tier, arquitectura, stack confirmado, modelo de datos (si B/C), plan, **diagnóstico ISO**, **checklist pre-prod** inicial.
5. **Marcar checklist** al avanzar; ítems pendientes explícitos, no omitir en silencio.

### Ejemplo de entrada

```
Ayúdame con agente-dev-empresa:

[pega aquí el mensaje del cliente]
```

---

## Stack por tier

### Frontend (tiers A, B, C)

| Tecnología | Uso |
|---|---|
| React 19 | UI por componentes |
| TypeScript | Tipado |
| Tailwind CSS 4 | Estilos |
| Vite 6 | Dev server y build |
| React Router 7 | Rutas |
| React Hook Form + Zod | Formularios (B/C; A si hay forms complejos) |
| TanStack Query | Cache API (B/C con backend) |
| Lucide React | Iconos |

### Backend (solo B y C)

| Tecnología | Uso |
|---|---|
| Node.js + TypeScript | Runtime y API |
| Fastify | Framework HTTP (default) |
| Prisma | ORM + migraciones |
| Zod | Validación de entrada |
| JWT + refresh tokens | Autenticación |
| bcrypt o argon2 | Hash de contraseñas |
| Pino | Logs |
| `@fastify/helmet`, `@fastify/rate-limit`, `@fastify/cors` | Endurecimiento HTTP |

### Base de datos (B y C)

| Tecnología | Regla |
|---|---|
| PostgreSQL 16 | Producción en B/C — no MySQL/SQL Server en proyectos nuevos |

### Infraestructura (principalmente **C**; B bajo demanda)

| Tecnología | Cuándo |
|---|---|
| Docker + Compose | C obligatorio; B recomendado para reproducibilidad |
| Hostinger VPS KVM | C; B si el cliente ya tiene VPS |
| Caddy + Cloudflare | Prod con dominio propio |
| UFW, backups DB | C antes de go-live |

### DevOps (B y C)

- GitHub, ESLint + Prettier
- CI: lint, `tsc`, **tests si existen**, `npm audit --audit-level=high`, build
- Dependabot semanal en el monorepo del proyecto
- `deploy.yml` solo tier C (o B con deploy automatizado acordado)

Detalle: [reference.md](reference.md), [reference-seguridad.md](reference-seguridad.md)

### Diseño UI

| Skill | Alcance |
|---|---|
| **Adrian** | Todo el frontend — landing, login, dashboard, módulos |
| **Impeccable** | Mismas superficies — WCAG, responsive, harden |

Detalle: [reference-frontend.md](reference-frontend.md)

---

## Prohibido (sin aprobación explícita)

- Forzar tier C cuando el brief es A o B
- MySQL, MariaDB, SQL Server en proyectos nuevos
- Stripe directo en Guatemala (Recurrente/QPayPro si hay pagos)
- Secretos en el repositorio
- Puertos internos expuestos sin proxy en producción
- Kubernetes en proyectos iniciales
- Cerrar entrega sin checklist pre-prod revisado

---

## Brief de entrada

Ver [brief-template.md](brief-template.md). Incluir siempre:

```yaml
tier: A | B | C
tier_justificacion: ""
proyecto: ""
cliente: ""
# ...
```

---

## Flujo de trabajo

### Fase 0 — Clasificación

1. Texto del cliente → brief YAML + **tier A/B/C** + justificación
2. Stack e infra **solo** lo del tier

### Fase 1 — Diseño

1. Módulos, roles y permisos (B/C)
2. **ISO 27034:** clasificar datos + **diagnóstico ISO** (`docs/SECURITY-ISO.md` o equivalente)
3. **sharp-edges** en diseño auth/RBAC/pagos
4. Entidades PostgreSQL + arquitectura (B/C)

### Fase 2 — Scaffolding

1. Estructura según tier ([reference.md](reference.md))
2. B/C: Fastify + Prisma + `.env.example`, CI, Dependabot
3. **supply-chain-risk-auditor** en deps iniciales
4. **Adrian:** `components/design-system/` con tokens

### Fase 3 — Implementación

1. B/C: Auth + RBAC — ISO 8.28
2. CRUD con validación Zod en todos los endpoints
3. **Adrian** UI unificada; **Impeccable:** shape → craft → harden
4. Tests en lógica crítica; CI debe ejecutar `npm test` si hay tests
5. **semgrep** en auth, uploads, pagos

### Fase 4 — Seguridad y deploy

1. Checklist pre-prod (abajo) completo o explícitamente pendiente
2. semgrep + codeql + `/review-security` antes de prod (B/C con datos sensibles)
3. **Impeccable:** audit + polish
4. Tier C: Cloudflare, UFW, Docker prod, backups, [runbook-cliente.md](runbook-cliente.md)

---

## Checklist pre-producción (obligatorio)

El agente debe verificar y reportar estado (`hecho` / `pendiente` / `n/a`):

| Ítem | Tier |
|---|---|
| `tier` documentado en README o ARCHITECTURE | A/B/C |
| Diagnóstico ISO (`SECURITY-ISO.md` o sección equivalente) | A/B/C |
| Adrian: design-system + superficies principales | A/B/C |
| Impeccable: a11y, vacío/error, focus, móvil | A/B/C |
| CI: lint, typecheck, audit, build | B/C (A: lint + build) |
| CI ejecuta tests si el repo tiene tests | B/C |
| RHF + Zod en formularios críticos | B/C |
| TanStack Query en lecturas API repetidas | B/C |
| helmet + rate-limit + CORS en API | B/C |
| semgrep (auth/secretos) antes de prod | B/C |
| codeql o `/review-security` antes de prod | B/C |
| Librerías: audit alto/crítico en cero, lockfile actualizado | A/B/C |
| `.env.example` sin secretos | B/C |
| Caddy + Cloudflare + backups + runbook | C |

---

## Estructura de carpetas

**Tier A:** `apps/frontend/` (+ CI mínimo).

**Tier B/C:**

```text
proyecto/
├── apps/frontend/
├── apps/backend/          # B/C
├── infra/docker/          # B opcional; C recomendado
├── .github/workflows/
├── .env.example
├── docs/SECURITY-ISO.md   # recomendado
└── README.md
```

Estructura completa tier C: [reference.md](reference.md)

---

## Convenciones

- Comentarios en español
- Contenido de negocio en archivos de datos/config, no en componentes
- API B/C: prefijo `/api/v1`, `{ data, error, meta }`, `/health`, `/ready`
- Commits: `feat:`, `fix:`, `chore:` en español

---

## Formato de salida al iniciar

1. **Tier** (A/B/C) y justificación
2. Arquitectura (diagrama texto)
3. Stack confirmado (tabla)
4. Modelo de datos (B/C)
5. Estructura de carpetas
6. Plan por fases
7. Diagnóstico ISO
8. Checklist pre-prod (estado inicial)
9. Coste mensual estimado (C; B si hay VPS)

---

## Comandos estándar (B/C)

```bash
docker compose -f infra/docker/docker-compose.yml up -d
cd apps/backend && npm run dev
cd apps/frontend && npm run dev
npm run lint && npx tsc -b && npm test && npm run build
```

---

## Referencia extendida

- [reference.md](reference.md) — stack tier C y checklists
- [reference-operaciones.md](reference-operaciones.md)
- [reference-frontend.md](reference-frontend.md)
- [reference-seguridad.md](reference-seguridad.md)
- [reference-iso27000.md](reference-iso27000.md)
- [Caddyfile.example](Caddyfile.example)
- [runbook-cliente.md](runbook-cliente.md)
- [brief-template.md](brief-template.md)

**Alias legado:** `agente-dev-corporativo`, `infra-escenario-2-corporativo` → misma skill; preferir invocar `agente-dev-empresa`.
