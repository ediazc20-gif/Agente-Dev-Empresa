# ISO/IEC 27000 — Seguridad en el SDLC (Agente Dev Empresa)

Marco normativo de referencia para proyectos con la skill `agente-dev-empresa`. No sustituye
certificación ISO 27001; define **controles mínimos de programación segura**
alineados al stack (React + Node + PostgreSQL + Docker) y a las herramientas
ya configuradas en la skill.

---

## Normas aplicables

| Norma | Qué aporta al proyecto |
|---|---|
| **ISO/IEC 27001** | Sistema de gestión de seguridad (SGSI) — alcance, riesgos, evidencias |
| **ISO/IEC 27002:2022** | Controles concretos — especialmente capítulo **8.25–8.34** (desarrollo seguro) |
| **ISO/IEC 27034** | Seguridad en aplicaciones — integrar seguridad en **todo el ciclo de vida** (SDLC) |

### Normas complementarias (activar en Fase 1 según el brief)

No reemplazan 27002/27034; se **añaden** cuando el proyecto lo exige. Documentar en
`docs/SECURITY-ISO.md` qué normas aplican y por qué.

| Norma / marco | Activar si… | Qué exige en la práctica |
|---|---|---|
| **ISO/IEC 29134:2017** | PII, finanzas personales, salud, identidad, datos de menores | Minimización de datos, retención definida, logs sin PII (refuerza 8.34), decisiones de diseño de privacidad en Fase 1 |
| **ISO/IEC 27701** | Cliente con DPA, cláusulas tipo GDPR, tratamiento formal de datos personales | Inventario de tratamientos, roles responsable/encargado (documental), alineado a evidencias del runbook |
| **ISO/IEC 27017** | Uso relevante de IaaS/PaaS compartido además del VPS | Controles cloud en documentación de operaciones (tier C o híbrido) |
| **ISO/IEC 27018** | PII en nube pública multi-tenant | Solo si el despliegue lo implica; si no, marcar `n/a` |
| **OWASP ASVS v4** (niv. 1–2) | Siempre en tier **B/C** con backend | Checklist verificable que enlaza 8.28–8.29 con semgrep/codeql (ver abajo) |

### Disparadores Fase 1 (obligatorio inferir del texto del cliente)

```yaml
normas_extra:
  iso_29134: false   # true → finanzas, PII, salud, etc.
  iso_27701: false   # true → contrato/DPA/privacidad formal
  iso_27017: false   # true → cloud compartido relevante
  iso_27018: false   # true → PII en nube multi-tenant
  owasp_asvs_nivel: 1  # 1 = app estándar; 2 = auth fuerte, datos sensibles, pagos
```

| Señal en el brief | Acción |
|---|---|
| “Datos personales”, nómina, CRM con clientes, app financiera | `iso_29134: true`, ASVS nivel **2** |
| Contrato con anexo de protección de datos / GDPR | `iso_27701: true` + evidencias en entrega |
| Solo CRUD interno, datos poco sensibles | Mantener **27002 + 27034**; ASVS nivel **1** |
| Pagos, roles admin, multi-tenant | ASVS nivel **2** + `sharp-edges` + semgrep obligatorio |

### OWASP ASVS — puente operativo (27002 8.28 / 8.29)

ASVS **no sustituye** ISO; traduce requisitos a comprobaciones con el stack:

| Área ASVS (nivel 1–2) | Implementación | Verificación |
|---|---|---|
| V2 Autenticación | JWT, bcrypt/argon2, rate-limit login | semgrep auth + `/review-security` en PRs de auth |
| V4 Control de acceso | RBAC en backend | tests + review-security en `routes/*` |
| V5 Validación / sanitización | Zod + Prisma | semgrep en endpoints nuevos |
| V7 Errores y logging | Pino, sin PII en logs | checklist 8.34 |
| V14 Config / dependencias | `.env`, Dependabot, npm audit | supply-chain + CI |

**Entregable opcional:** tabla en `docs/SECURITY-ISO.md` “ASVS niv. X → control → evidencia (CI, scan, PR)”.

### Controles 27002 más relevantes para este stack

| Control | Título | Implementación (tier B/C) |
|---|---|---|
| **8.25** | Ciclo de vida de desarrollo seguro | 4 fases de la skill + CI/CD + revisiones |
| **8.26** | Requisitos de seguridad de aplicaciones | Brief + roles + clasificación de datos |
| **8.27** | Principios de arquitectura segura | VPS + Docker + Caddy + Cloudflare + capas |
| **8.28** | Codificación segura | TypeScript, Zod, Prisma, JWT, reglas abajo |
| **8.29** | Pruebas de seguridad | Vitest + semgrep + codeql + `/review-security` |
| **8.30** | Desarrollo externalizado | Runbook + documentación de entrega al cliente |
| **8.31** | Separación entornos | dev / staging / prod (ver `reference-operaciones.md`) |
| **8.32** | Gestión de cambios | GitHub, PRs, Dependabot, rollback documentado |
| **8.33** | Información de prueba | Prisma seed — nunca datos reales de clientes en dev |
| **8.34** | Protección en auditoría | Logs Pino + Sentry — sin PII en logs de debug |

---

## ISO 27034 — Seguridad en el SDLC (4 fases de la skill)

### Fase 1 — Diseño (27034: definir requisitos de seguridad)

Antes de codear, documentar:

```yaml
seguridad:
  clasificacion_datos:
    - publico       # landing, contenido marketing
    - interno       # métricas agregadas
    - confidencial  # credenciales, PII, datos de clientes
    - restringido   # tokens, hashes, secrets
  amenazas_prioritarias:
    - acceso no autorizado
    - inyección (SQL, XSS)
    - exposición de secretos
    - dependencias vulnerables
  roles_y_permisos:  # del brief
  retencion_logs_dias: 30
  normas_extra:      # ver disparadores arriba (29134, 27701, ASVS)
```

**Herramientas:** `sharp-edges` al diseñar auth, RBAC, uploads, pagos. Si `iso_29134: true`, documentar minimización y retención por entidad.

**Entregable:** matriz roles × módulos × permisos (CRUD).

---

### Fase 2 — Scaffolding (27034: arquitectura segura)

| Requisito ISO | Implementación |
|---|---|
| Separación de capas | `apps/frontend` / `apps/backend` / `infra/` |
| Secretos fuera del código | `.env.example` + `.env` en `.gitignore` |
| Dependencias conocidas | `supply-chain-risk-auditor` en día 1 |
| Infra reproducible | Docker Compose versionado |
| CI desde el inicio | `.github/workflows/ci.yml` + Dependabot |

**Prohibido en scaffolding:** secretos en repo, SQL crudo por defecto, puertos DB expuestos.

---

### Fase 3 — Implementación (27002: 8.28 Codificación segura)

#### Reglas obligatorias de codificación segura

| Área | Regla | Stack |
|---|---|---|
| Entrada | Validar **todo** input del usuario | Zod en API y React Hook Form |
| Salida | Escapar / no interpolar HTML sin sanitizar | React (JSX) + CSP vía Helmet |
| Autenticación | Hash fuerte, nunca plain text | bcrypt o argon2 |
| Sesiones | JWT corto + refresh rotado | 15 min / 7 días |
| Autorización | Verificar rol en **backend** | Middleware Fastify por ruta |
| Base de datos | Consultas parametrizadas | Prisma (nunca concatenar SQL) |
| Errores | Mensajes genéricos al cliente | No filtrar stack traces en prod |
| Logs | Sin contraseñas, tokens ni PII | Pino + niveles por entorno |
| Archivos | Validar tipo, tamaño, extensión | Whitelist MIME + límite MB |
| Dependencias | Sin paquetes abandonados | Dependabot + npm audit en CI |

#### Frontend seguro (React + Adrian + Impeccable)

| Control | Adrian | Impeccable |
|---|---|---|
| Identidad visual unificada | Design system | — |
| Contraste y legibilidad | Tokens base | `audit` WCAG ≥ 4.5:1 |
| Estados de error seguros | UI coherente | `harden` — no filtrar datos sensibles en UI |
| Motion accesible | Efectos | `prefers-reduced-motion` |
| Formularios | Componentes | Validación Zod + mensajes claros (`clarify`) |

#### Backend seguro (Node + Fastify + Prisma)

```typescript
// Patrón obligatorio por endpoint:
// 1. Validar body/params/query con Zod
// 2. Verificar JWT + rol
// 3. Ejecutar lógica con Prisma
// 4. Responder { data, error, meta } — sin filtrar internals
```

**Herramientas por módulo:** `semgrep` en auth, uploads, pagos.

---

### Fase 4 — Seguridad y deploy (27034: verificación y operación)

| Control ISO | Acción | Herramienta |
|---|---|---|
| 8.29 Pruebas de seguridad | SAST completo | `semgrep` + `codeql` |
| 8.29 Revisión de código | Diff de PR | `/review-security` |
| 8.31 Separación entornos | DB y secrets distintos | dev / staging / prod |
| 8.32 Gestión de cambios | Merge solo con CI verde | GitHub Actions |
| Operación | Monitoreo y backups | Sentry, UptimeRobot, cron backup |
| Entrega | Documentación operativa | `runbook-cliente.md` |

**Checklist pre-prod ISO (mínimo):**

- [ ] Requisitos de seguridad documentados (Fase 1)
- [ ] Matriz roles × permisos implementada y probada
- [ ] Zod en todos los endpoints públicos y autenticados
- [ ] `npm audit --audit-level=high` pasa
- [ ] Semgrep sin hallazgos críticos abiertos
- [ ] `/review-security` en branch de release
- [ ] HTTPS + Cloudflare Full (strict) + UFW
- [ ] Backups probados (restore al menos una vez)
- [ ] `.env` prod con secrets únicos
- [ ] Runbook entregado al cliente
- [ ] Normas complementarias activadas documentadas (29134/27701/ASVS) o marcadas `n/a`
- [ ] Si 29134 aplica: retención y minimización de PII reflejadas en modelo y logs

---

## Matriz: control ISO → herramienta/skill

| Control 27002 | Herramienta / skill |
|---|---|
| 8.25 SDLC seguro | 4 fases skill + GitHub Actions |
| 8.26 Requisitos app | Brief + `brief-template.md` |
| 8.27 Arquitectura segura | Docker + Caddy + Cloudflare + UFW |
| 8.28 Codificación segura | TypeScript, Zod, Prisma, Fastify plugins |
| 8.29 Pruebas seguridad | semgrep, codeql, vitest, `/review-security` |
| 8.31 Separación entornos | `reference-operaciones.md` |
| 8.32 Gestión cambios | Git, PRs, Dependabot, rollback |
| 8.33 Datos de prueba | Prisma seed (datos ficticios) |
| 8.34 Auditoría / logs | Pino, Sentry, retención configurada |
| Supply chain | `supply-chain-risk-auditor`, npm audit |
| APIs footgun | `sharp-edges` |
| CI con agentes IA | `agentic-actions-auditor` |
| UI segura | `impeccable` (`harden`, `audit`) |
| Evidencias SARIF | `sarif-parsing` |
| Privacidad by design | ISO 29134 (si aplica) → Fase 1 + 8.34 |
| Privacidad contractual | ISO 27701 (si aplica) → runbook + docs |
| Requisitos app verificables | OWASP ASVS → semgrep, codeql, PR reviews |

---

## Evidencias para cliente o auditoría (sin certificar)

Si el cliente pide “cumplimiento ISO” sin certificación formal, entregar:

| Evidencia | Dónde |
|---|---|
| Requisitos de seguridad | Brief + matriz roles |
| Arquitectura | Diagrama en README o doc de entrega |
| Codificación segura | PRs, CI verde, reportes Semgrep/CodeQL |
| Separación entornos | `.env.example` × 3 entornos |
| Gestión de vulnerabilidades | Dependabot + npm audit en CI |
| Operación | `runbook-cliente.md` completado |
| Backups | Log de restore probado |
| Privacidad (si aplica) | Sección 29134/27701 en `SECURITY-ISO.md` |
| ASVS (B/C) | Tabla requisito → evidencia (CI, SARIF, PR) |

**Nota:** esto demuestra **buenas prácticas alineadas a ISO 27002/27034**. La
certificación ISO 27001 requiere auditor externo, alcance formal y SGSI completo.

---

## Diagnóstico rápido (agente)

Al recibir texto del cliente + skill corporativa, incluir en Fase 1 un bloque:

```markdown
## Diagnóstico seguridad (ISO 27002 / 27034 + complementos)

| Área | Estado | Acción |
|---|---|---|
| Requisitos documentados | pendiente / ok | ... |
| Normas extra (29134 / 27701 / ASVS) | n/a / activas | ... |
| Roles y permisos | pendiente / ok | ... |
| Privacidad / minimización (29134) | n/a / pendiente / ok | ... |
| Codificación segura (8.28) | pendiente / ok | ... |
| SAST configurado | pendiente / ok | ... |
| Infra segura | pendiente / ok | ... |
```

Actualizar el diagnóstico al cerrar cada fase.
