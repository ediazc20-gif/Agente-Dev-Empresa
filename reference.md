# Referencia — Agente Dev Empresa

Stack **tier C** (VPS dedicado). Tiers A/B: ver tabla en `SKILL.md`; no exigir esta arquitectura completa si el tier es menor.

## Arquitectura (tier C)

```text
Usuario
  ↓
Cloudflare (DNS + WAF básico + HTTPS)
  ↓
Hostinger VPS
  Docker Compose
    ├── caddy        (reverse proxy + TLS)
    ├── frontend     (nginx — build React estático)
    ├── backend      (Node.js + TypeScript + Fastify)
    └── postgres     (PostgreSQL 16)
```

---

## Stack completo por sección

### 1. Frontend
- React 19
- TypeScript
- Tailwind CSS 4
- Vite 6
- React Router 7
- Lucide React (iconos)
- React Hook Form + Zod (formularios)

**Extensiones:** `.tsx` (UI), `.ts` (utilidades), `.css` (globales)

### 2. Backend
- Node.js (runtime)
- TypeScript (lenguaje)
- Fastify (framework HTTP)
- Prisma (ORM)
- Zod (validación)
- JWT + refresh tokens
- bcrypt o argon2
- Pino (logs)

**Alternativa Fastify:** Hono solo con justificación documentada.

### 3. Base de datos
- PostgreSQL 16 (obligatorio)
- Prisma Migrate
- Backups diarios automatizados

**Excepciones:** MySQL/SQL Server solo si el cliente lo exige por legado.

### 4. Infraestructura
- Hostinger VPS KVM 1 (4 GB) → escalar a KVM 2 si hay >20 clientes o servicios extra
- Docker + Docker Compose
- Caddy (SSL automático con Let's Encrypt)
- Dominio en Hostinger
- Cloudflare (proxy activado)

### 5. Seguridad
- HTTPS obligatorio
- Secrets en variables de entorno
- Rate limiting en API pública
- Helmet o equivalente (headers de seguridad)
- CORS restrictivo (solo dominios del cliente)
- Roles y permisos por endpoint
- 2FA en GitHub, Hostinger, Cloudflare
- Opcional: Cloudflare Tunnel (sin exponer puertos internos)

### 6. DevOps
- GitHub (repo)
- GitHub Actions: lint → tsc → test → build → deploy SSH
- ESLint + Prettier
- Vitest (backend y frontend según módulo)

### 7. Observabilidad
- Sentry (errores FE/BE)
- UptimeRobot (ping cada 5 min)
- Healthchecks Docker
- Logs JSON con Pino

### 8. Integraciones opcionales
| Necesidad | Tecnología |
|---|---|
| Pagos Guatemala | Recurrente, QPayPro |
| Email | Resend, SMTP empresarial |
| Archivos | MinIO en VPS o storage del servidor |
| Automatización | n8n (contenedor adicional) |
| IA | Gemini Flash + GPT-4o mini fallback |

---

## Variables de entorno mínimas

### Backend (`apps/backend/.env`)
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://user:pass@postgres:5432/app_db
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=7d
CORS_ORIGIN=http://localhost:5173
```

### Frontend (`apps/frontend/.env`)
```env
VITE_API_URL=http://localhost:3000/api/v1
```

### Producción (`.env` en VPS, no en Git)
```env
DOMAIN=empresa.com
DATABASE_URL=postgresql://...
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
CORS_ORIGIN=https://empresa.com
```

---

## Docker Compose — nombres de servicios (obligatorio)

Evitar nombres genéricos `api` / `web` solos: en Docker Desktop aparecen como `api-1`, `web-1` y confunden.

| Servicio Compose | Rol | Nombre visible recomendado (`container_name`) |
|---|---|---|
| `postgres` | PostgreSQL 16 | `{slug}-postgres` |
| `backend` | Fastify / Node API | `{slug}-backend` |
| `frontend` | nginx sirviendo `dist` | `{slug}-frontend` |
| `caddy` | Proxy TLS (tier C prod) | `{slug}-caddy` |

- **`name:`** en la raíz del compose = slug del proyecto (ej. `control-financiero`).
- **`container_name:`** en cada servicio = `{slug}-postgres`, etc. (sin sufijo `-1` en Desktop).
- **Red interna:** Caddyfile usa hostnames de servicio: `reverse_proxy backend:3000`, `reverse_proxy frontend:80`.
- Variante sin contenedor frontend: Caddy monta `dist` en `/srv`; el servicio DB/API sigue llamándose `postgres` / `backend`.

`{slug}` = kebab-case corto del proyecto (`mi-empresa-erp`, `control-financiero`).

## docker-compose.yml (esqueleto tier C)

```yaml
name: mi-proyecto-slug

services:
  postgres:
    container_name: mi-proyecto-slug-postgres
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    container_name: mi-proyecto-slug-backend
    build:
      context: ../..
      dockerfile: apps/backend/Dockerfile
    restart: unless-stopped
    env_file: .env
    depends_on:
      postgres:
        condition: service_healthy

  frontend:
    container_name: mi-proyecto-slug-frontend
    build:
      context: ../..
      dockerfile: apps/frontend/Dockerfile
      args:
        VITE_API_URL: ${VITE_API_URL}
    restart: unless-stopped
    depends_on:
      backend:
        condition: service_healthy

  caddy:
    container_name: mi-proyecto-slug-caddy
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    depends_on:
      - backend
      - frontend

volumes:
  pg_data:
  caddy_data:
```

---

## Checklist pre-producción

### Código
- [ ] `npm run lint` sin errores
- [ ] `npx tsc -b` sin errores
- [ ] `npm test` pasa
- [ ] `npm run build` exitoso
- [ ] `.env.example` actualizado

### Seguridad
- [ ] Secrets fuera del repo
- [ ] HTTPS activo
- [ ] CORS solo dominios permitidos
- [ ] Rate limit en login y endpoints públicos
- [ ] Contraseñas hasheadas (nunca plain text)
- [ ] Roles verificados en backend (no solo en frontend)

### Base de datos
- [ ] Migraciones aplicadas en prod
- [ ] Backup automático configurado
- [ ] Restore probado al menos una vez

### Infra
- [ ] Cloudflare proxy activo
- [ ] Healthcheck `/health` responde 200
- [ ] Logs rotando (no llenar disco)
- [ ] UptimeRobot configurado
- [ ] Sentry recibiendo errores de prueba

### Entrega cliente
- [ ] Credenciales admin entregadas de forma segura
- [ ] Manual básico de uso
- [ ] Runbook de operación (reinicio, backup, restore)

---

## Plan de implementación típico (4 semanas)

| Semana | Entregable |
|---|---|
| 1 | Scaffolding, Docker, auth, modelo DB |
| 2 | Módulos core CRUD + permisos |
| 3 | Reportes, integraciones, pulido UI |
| 4 | QA, seguridad, deploy prod, capacitación |

---

## Anti-patrones

- Lógica de negocio solo en frontend
- Confianza en validación solo del cliente
- SQL crudo sin necesidad (usar Prisma)
- Un contenedor monolítico sin separar API y DB
- Deploy copiando archivos a mano por FTP
- Mezclar entornos dev/prod en la misma DB
