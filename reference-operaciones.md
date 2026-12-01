# Operaciones — Agente Dev Empresa (tier C)

## Entornos: dev / staging / prod

| Entorno | Dónde corre | Base de datos | Propósito |
|---|---|---|---|
| **dev** | Local (Docker + Vite) | PostgreSQL local o contenedor | Desarrollo diario |
| **staging** | VPS o subdominio `staging.empresa.com` | DB separada de prod | QA, demos al cliente |
| **prod** | VPS `empresa.com` | PostgreSQL prod | Usuarios reales |

**Reglas:**
- Nunca probar migraciones Prisma directo en prod
- Flujo: `prisma migrate dev` (local) → `prisma migrate deploy` (staging) → validar → prod
- Cada entorno tiene su propio `.env` (nunca compartir `DATABASE_URL` entre entornos)
- Staging debe ser réplica funcional de prod (mismos servicios Docker)

### Variables por entorno

```env
# dev
NODE_ENV=development
CORS_ORIGIN=http://localhost:5173

# staging
NODE_ENV=staging
CORS_ORIGIN=https://staging.empresa.com

# prod
NODE_ENV=production
CORS_ORIGIN=https://empresa.com
```

---

## Monorepo con npm workspaces

`package.json` raíz:

```json
{
  "name": "proyecto-empresa",
  "private": true,
  "workspaces": ["apps/frontend", "apps/backend"],
  "scripts": {
    "dev": "npm run dev -w apps/backend & npm run dev -w apps/frontend",
    "dev:fe": "npm run dev -w apps/frontend",
    "dev:be": "npm run dev -w apps/backend",
    "build": "npm run build -w apps/backend && npm run build -w apps/frontend",
    "lint": "npm run lint -w apps/frontend && npm run lint -w apps/backend",
    "test": "npm run test -w apps/backend && npm run test -w apps/frontend",
    "typecheck": "npm run typecheck -w apps/frontend && npm run typecheck -w apps/backend"
  }
}
```

---

## Zona horaria: America/Guatemala

Configurar en todos los servicios:

| Servicio | Configuración |
|---|---|
| Node.js | `process.env.TZ = 'America/Guatemala'` o variable `TZ` en Docker |
| PostgreSQL | `TZ=America/Guatemala` en contenedor |
| Docker Compose | `environment: TZ=America/Guatemala` en cada servicio |
| Logs | Timestamps en hora local GT para reportes y auditoría |

---

## Cloudflare SSL: Full (strict)

1. En Cloudflare → SSL/TLS → modo **Full (strict)**
2. En Caddy: certificado válido en el origen (Let's Encrypt automático)
3. Activar **Always Use HTTPS**
4. Activar **Automatic HTTPS Rewrites**
5. Verificar que no haya bucles de redirección entre Cloudflare y Caddy

---

## Firewall del VPS (UFW)

Ejecutar una sola vez al configurar el VPS:

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp    # SSH — restringir a IP fija si es posible
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status
```

**No abrir:** puerto 5432 (PostgreSQL), 3000 (API), ni otros puertos internos.

---

## Estrategia de rollback en deploy

1. Cada deploy etiqueta la imagen Docker: `api:YYYYMMDD-HHMM`
2. Antes de deploy, backup automático de DB
3. Si falla healthcheck post-deploy:
   ```bash
   docker compose -f docker-compose.prod.yml down api
   docker tag api:previous api:latest
   docker compose -f docker-compose.prod.yml up -d api
   ```
4. Documentar incidente en runbook del cliente

---

## Enlace con otros escenarios

| Situación | Acción |
|---|---|
| Cliente empezó en Escenario 1 (MVP) | Migrar datos de Supabase a PostgreSQL con script ETL; mantener frontend React |
| Cliente necesita bots/WhatsApp | Agregar contenedor n8n (Escenario 3) como módulo aparte, no reemplazar API |
| Solo landing pública sin login | Página estática con skill Adrian; app corporativa en subdominio `app.empresa.com` |
