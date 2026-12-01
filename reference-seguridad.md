# Seguridad — Agente Dev Empresa

Herramientas de seguridad y marco **ISO/IEC 27002 + 27034** (+ complementos 29134,
27701, OWASP ASVS según brief) para proyectos de empresa.

**Marco normativo:** ver [reference-iso27000.md](reference-iso27000.md) para
mapeo completo controles ISO → stack → herramientas y **disparadores Fase 1**.

---

## 0. Cadena de seguridad (orden obligatorio para el agente)

| Orden | Cuándo | Herramienta |
|---|---|---|
| 1 | Día 1 scaffolding | `supply-chain-risk-auditor` |
| 2 | Diseño auth / uploads / pagos | `sharp-edges` |
| 3 | Durante desarrollo (módulos sensibles) | `semgrep` (important) |
| 4 | PRs según reglas §3.1 | `/review-security`, `/review-bugbot` |
| 5 | Pre-staging / pre-prod (tier B/C) | `semgrep` (completo) + `codeql` |
| 6 | Tras scans | `sarif-parsing` (consolidar SARIF) |
| 7 | CI con agentes IA o `pull_request_target` | `agentic-actions-auditor` |

**Regla:** el audit de dependencias en CI es red de seguridad, **no** sustituye supply-chain ni semgrep. Si el audit encuentra avisos altos o críticos, el agente **actualiza** esas librerías (ver §1.1). No basta con dejar el aviso escrito.

---

## 1.1 Actualizar librerías con aviso de seguridad

Obligatorio en Fase 2 (al crear el proyecto) y en Fase 4 (antes de entregar o de producción). Vale para **cualquier stack**: no se cambia el lenguaje ni el framework para “ponerlas al día”.

1. Auditar con la herramienta del ecosistema que el proyecto ya usa:

| Ecosistema | Comando | Qué se commitea |
|---|---|---|
| npm / Node | `npm audit --audit-level=high` | `package.json` y `package-lock.json` |
| Python | `pip-audit -r requirements.txt` (o el archivo que el proyecto fije) | el `requirements*.txt` o el lock que ya exista |
| Flutter / Dart | `dart pub outdated` y el aviso del paquete | `pubspec.yaml` y `pubspec.lock` |
| Otros | el audit oficial de ese gestor | su lockfile |

2. Subir **solo** lo que tenga aviso alto o crítico, dentro del rango que el proyecto ya permite. No saltar a una versión mayor nueva si el parche cabe en la misma línea (`8.2.2` → `8.3.5` sí; cambiar de framework no).
3. Si `npm audit fix` (o el equivalente) falla por un bug del instalador local, repetir el mismo comando dentro de un contenedor del runtime del proyecto (`node`, `python`, etc.). No inventar versiones a mano sin el registro.
4. Volver a auditar. El resultado aceptable es **cero avisos altos o críticos**. Si uno no tiene parche, dejarlo escrito en `docs/SECURITY-ISO.md` o en el checklist, con el enlace del aviso y por qué no se pudo subir.
5. Si la app corre en Docker y la imagen hace `npm ci` o `pip install` al construir, reconstruir esa imagen. El lockfile nuevo no entra en un contenedor ya creado.
6. No usar `--force` para romper el árbol de dependencias salvo que el aviso no tenga otra salida y el usuario lo acepte.

---

## 1. Pipeline CI/CD (obligatorio en todo proyecto)

Configurar en `.github/` de cada repo del proyecto:

| Herramienta | Archivo | Qué hace |
|---|---|---|
| **GitHub Actions CI** | `.github/workflows/ci.yml` | lint → tsc → test → build en cada PR |
| **npm audit** | paso en `ci.yml` | Detecta vulnerabilidades en dependencias npm |
| **Dependabot** | `.github/dependabot.yml` | PRs semanales de actualización de dependencias |

### Plantilla mínima CI (seguridad)

```yaml
- name: Auditoria de dependencias
  run: npm audit --audit-level=high
```

### Plantilla Dependabot

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
    commit-message:
      prefix: "chore(deps)"
```

### Semgrep en CI (recomendado tier B/C)

Job opcional aparte de `ci.yml`; fallar en hallazgos **ERROR** o **CRITICAL**:

```yaml
# .github/workflows/semgrep.yml (opcional)
- uses: semgrep/semgrep-action@v1
  with:
    config: p/owasp-top-ten
```

El agente **también** ejecuta la skill `semgrep` localmente en Fase 3–4; CI no reemplaza
pre-prod manual/codeql.

### Secretos en repositorio

- Nunca commitear `.env` ni claves; usar `.env.example` vacío.
- Repos en GitHub: activar **secret scanning** / push protection si el plan lo permite.
- Complemento: reglas semgrep de secretos en pre-prod.

---

## 2. Skills de análisis estático (SAST)

Instaladas en `C:\Users\emanu\.cursor\skills\`

| Skill | Ruta | Cuándo usar | Stack empresa |
|---|---|---|---|
| **semgrep** | `.cursor/skills/semgrep/` | Auditoría rápida de vulnerabilidades, secretos, OWASP | **Sí** — escanear `apps/frontend` y `apps/backend` |
| **codeql** | `.cursor/skills/codeql/` | Análisis profundo de flujo de datos y taint en TS/JS | **Sí** — antes de release mayor o auditoría formal |
| **sarif-parsing** | `.cursor/skills/sarif-parsing/` | Leer y consolidar resultados SARIF de Semgrep/CodeQL | **Sí** — después de cada scan |
| **sharp-edges** | `.cursor/skills/sharp-edges/` | APIs y configs con diseño propenso a errores de seguridad | **Sí** — al diseñar auth, permisos, uploads, pagos |
| **supply-chain-risk-auditor** | `.cursor/skills/supply-chain-risk-auditor/` | Riesgo en dependencias npm (CVEs, mantenimiento, scripts) | **Sí** — al iniciar proyecto y antes de prod |
| **agentic-actions-auditor** | `.cursor/skills/agentic-actions-auditor/` | Seguridad en workflows de GitHub Actions con agentes IA | **Sí** — si CI usa agentes IA o `pull_request_target` |
| **entry-point-analyzer** | `.cursor/skills/entry-point-analyzer/` | Entry points en smart contracts (Solidity, etc.) | **No** — solo si el proyecto incluye blockchain |

### Flujo recomendado por fase

| Fase | Herramientas |
|---|---|
| Inicio del proyecto | `supply-chain-risk-auditor` |
| Durante desarrollo | `semgrep` (modo important only) en cada módulo crítico |
| Pre-release | `codeql` + `semgrep` (run all) + `sharp-edges` en auth/uploads |
| Revisión de PR | `/review-security` (skill Cursor) |
| Post-scan | `sarif-parsing` para consolidar hallazgos |

### Comandos de invocación

```
# Análisis estático
/semgrep          → escaneo Semgrep (requiere aprobación del plan)
/codeql           → análisis CodeQL profundo

# Revisión de cambios
/review-security  → subagente security-review sobre el diff
/review-bugbot    → subagente bugbot (bugs + calidad general)
```

### 2.1 Reglas de PR (obligatorias tier B/C)

Antes de merge a `main`:

| Condición del diff | Acción obligatoria |
|---|---|
| Toca `**/auth/**`, `**/routes/**`, `**/plugins/authenticate*`, JWT, sesiones | `/review-security` |
| Toca `prisma/schema.prisma`, migraciones, queries sensibles | `/review-security` |
| Toca `.github/workflows/**` o permisos elevados en Actions | `/review-security` + `agentic-actions-auditor` si hay agentes IA |
| Uploads, pagos, webhooks | `/review-security` + `sharp-edges` ya aplicado en diseño |
| PR general hacia release / prod | `/review-security` **o** `codeql` en la ventana pre-prod |
| Cualquier PR sustancial | `/review-bugbot` recomendado (calidad; no sustituye security) |

**Cadencia mínima:** al menos **un** `/review-security` en la rama antes de deploy a prod.

**Opcional:** skill `differential-review` en PRs grandes tras codeql.

---

## 3. Skills de revisión Cursor (built-in)

En `C:\Users\emanu\.cursor\skills-cursor\`

| Skill | Comando | Qué hace |
|---|---|---|
| **review-security** | `/review-security` | Lanza subagente `security-review` sobre cambios locales o branch |
| **review-bugbot** | `/review-bugbot` | Lanza subagente `bugbot` para bugs y calidad de código |

**Cuándo usar en escenario empresa:** ver **§2.1 Reglas de PR**; siempre antes de deploy a producción.

---

## 4. Paquetes de seguridad en el backend (Node + Fastify)

Instalar en `apps/backend` de cada proyecto:

| Paquete | Uso |
|---|---|
| `@fastify/helmet` | Headers HTTP de seguridad (CSP, HSTS, X-Frame-Options) |
| `@fastify/rate-limit` | Límite de peticiones (especialmente en `/login`) |
| `@fastify/cors` | CORS restrictivo (solo dominios del cliente) |
| `bcrypt` o `argon2` | Hash de contraseñas |
| `jsonwebtoken` | JWT access + refresh tokens |

### Configuración mínima Fastify

```typescript
import helmet from '@fastify/helmet';
import rateLimit from '@fastify/rate-limit';
import cors from '@fastify/cors';

await app.register(helmet);
await app.register(cors, { origin: process.env.CORS_ORIGIN });
await app.register(rateLimit, {
  max: 100,
  timeWindow: '1 minute',
});
```

---

## 5. Seguridad de infraestructura

| Capa | Herramienta | Configuración |
|---|---|---|
| Borde | **Cloudflare** | Proxy naranja, SSL Full (strict), HTTPS forzado |
| VPS | **UFW** | Solo puertos 22, 80, 443 |
| Proxy | **Caddy** | TLS automático, headers de seguridad |
| Secretos | `.env` | Nunca en Git; `.env.example` sin valores reales |
| Monitoreo | **Sentry** | Errores FE/BE en producción |
| Disponibilidad | **UptimeRobot** | Ping cada 5 min a `/health` |
| Backups | Script cron | DB diaria + restore probado |

Ver detalle operativo en [reference-operaciones.md](reference-operaciones.md).

---

## 6. Reglas de aplicación (checklist)

### Autenticación
- [ ] Contraseñas hasheadas (nunca plain text)
- [ ] JWT con expiración corta (15 min access, 7 días refresh)
- [ ] Refresh token rotado en cada uso
- [ ] Rate limit en `/login` (máx 5 intentos / minuto por IP)
- [ ] Roles verificados en **backend** (no solo en frontend)

### Datos
- [ ] Validación Zod en todos los endpoints
- [ ] Prisma parametrizado (nunca SQL crudo con input del usuario)
- [ ] Soft delete donde aplique (no borrar datos sensibles sin auditoría)

### Frontend
- [ ] Tokens en `httpOnly` cookie o `localStorage` con refresh automático
- [ ] No exponer secretos en `VITE_*` (solo URLs públicas)
- [ ] CSP configurado vía Helmet

### Deploy
- [ ] Audit de librerías en cero avisos altos/críticos, y lockfile actualizado (§1.1)
- [ ] `npm audit --audit-level=high` pasa en CI (o el audit del ecosistema real)
- [ ] Semgrep sin hallazgos críticos abiertos
- [ ] Dependabot activo
- [ ] `.env` de prod con secrets únicos (no reutilizar dev)
- [ ] `/review-security` ejecutado en rama de release (evidencia en PR o notas)
- [ ] OWASP ASVS nivel documentado y cubierto en `SECURITY-ISO.md` (tier B/C)

---

## 7. Matriz: skill → momento del proyecto

| Momento | Skill / herramienta |
|---|---|
| Día 1 — scaffolding | `supply-chain-risk-auditor` |
| Semana 1 — auth | `sharp-edges` en diseño de JWT/roles |
| Cada módulo CRUD | `semgrep` en archivos nuevos |
| Antes de staging | `/review-security` |
| Antes de prod | `codeql` + `semgrep` + checklist sección 6 |
| Cada PR | CI (lint + tsc + test + npm audit) + reglas §2.1 |
| PR con auth/routes/prisma/workflows | `/review-security` obligatorio |
| Post-incidente | `sarif-parsing` + runbook cliente |

---

## 8. Skills NO aplicables al stack empresa estándar

Estas existen en el entorno pero solo si el proyecto lo requiere:

| Skill | Solo si... |
|---|---|
| `entry-point-analyzer` | Hay smart contracts (Solidity, Solana, etc.) |
| Skills de fuzzing (libfuzzer, cargo-fuzz) | Hay código C/Rust crítico |
| Skills de blockchain scanners | Hay contratos on-chain |

Para sistemas de empresa típicos (React + Node + PostgreSQL), las skills de las
secciones 1–3 son las relevantes.

---

## 9. ISO/IEC 27000 — resumen operativo

| Fase skill | Norma | Control clave |
|---|---|---|
| Fase 1 Diseño | 27034 + **29134/27701 si aplica** | Requisitos, roles, clasificación, disparadores privacidad |
| Fase 1 Diseño | **OWASP ASVS** (B/C) | Nivel 1–2 documentado → mapa a semgrep/reviews |
| Fase 2 Scaffolding | 27002 8.27 | Arquitectura segura, secretos, supply chain |
| Fase 3 Implementación | 27002 **8.28** | Codificación segura (Zod, Prisma, JWT, Helmet) |
| Fase 4 Deploy | 27002 8.29–8.34 | SAST, entornos separados, backups, evidencias |

Checklist ISO pre-prod, complementos y diagnóstico: [reference-iso27000.md](reference-iso27000.md)
