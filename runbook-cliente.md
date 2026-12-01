# Runbook de Operación — [NOMBRE DEL SISTEMA]

> Plantilla de entrega al cliente. Completar antes de la capacitación final.
> Mantener este documento actualizado en cada release mayor.

---

## Información general

| Campo | Valor |
|---|---|
| **Sistema** | |
| **Cliente** | |
| **Dominio producción** | https://empresa.com |
| **Dominio staging** | https://staging.empresa.com |
| **Proveedor VPS** | Hostinger KVM |
| **Fecha de entrega** | |
| **Contacto soporte DevIA** | |

---

## Accesos entregados

| Servicio | URL / acceso | Notas |
|---|---|---|
| Aplicación | https://empresa.com | |
| Panel admin | https://empresa.com/login | |
| GitHub (repo) | | Solo si el cliente lo solicita |
| Hostinger VPS | | Credenciales entregadas por canal seguro |
| Cloudflare | | DNS gestionado por DevIA o cliente |
| UptimeRobot | | Monitoreo activo |
| Sentry | | Errores monitoreados |

**Usuario admin inicial:**
- Email: `admin@empresa.com`
- Contraseña: *(entregada por canal seguro, cambiar en primer login)*

---

## Servicios Docker en producción

```bash
# Ver estado de todos los servicios
docker compose -f /opt/proyecto/infra/docker/docker-compose.prod.yml ps

# Servicios esperados:
# caddy     → proxy + SSL (puertos 80/443)
# api       → backend Node.js + Fastify
# postgres  → PostgreSQL 16
```

---

## Operaciones frecuentes

### Reiniciar un servicio

```bash
cd /opt/proyecto/infra/docker
docker compose -f docker-compose.prod.yml restart api
docker compose -f docker-compose.prod.yml restart caddy
```

### Ver logs en tiempo real

```bash
docker compose -f docker-compose.prod.yml logs -f api
docker compose -f docker-compose.prod.yml logs -f caddy --tail=100
```

### Verificar salud del sistema

```bash
curl https://empresa.com/health
# Respuesta esperada: {"status":"ok"}
```

---

## Backups

| Qué | Frecuencia | Ubicación | Retención |
|---|---|---|---|
| Base de datos PostgreSQL | Diario (automático) | `/opt/backups/db/` | 30 días |
| Volúmenes Docker | Semanal | `/opt/backups/volumes/` | 14 días |

### Restaurar base de datos

```bash
# 1. Detener API para evitar escrituras
docker compose -f docker-compose.prod.yml stop api

# 2. Restaurar backup
gunzip -c /opt/backups/db/backup_YYYYMMDD.sql.gz | \
  docker compose -f docker-compose.prod.yml exec -T postgres \
  psql -U $POSTGRES_USER -d $POSTGRES_DB

# 3. Reiniciar API
docker compose -f docker-compose.prod.yml start api
```

---

## Deploy de actualizaciones

Las actualizaciones las gestiona DevIA vía GitHub Actions. El cliente no necesita ejecutar deploys manualmente.

Si se requiere deploy manual de emergencia:

```bash
cd /opt/proyecto
git pull origin main
docker compose -f infra/docker/docker-compose.prod.yml up -d --build
curl https://empresa.com/health
```

---

## Incidentes comunes

| Síntoma | Causa probable | Solución |
|---|---|---|
| Sitio no carga (502/503) | API caída | `docker compose restart api` |
| Error de certificado SSL | Cloudflare en modo incorrecto | Verificar SSL = Full (strict) |
| Login no funciona | Token expirado / DB caída | Verificar logs API + estado postgres |
| Datos no actualizan | Cache del navegador | Ctrl+Shift+R o limpiar caché |
| Disco lleno | Logs sin rotar | `docker system prune` + revisar logs |

---

## Contacto de soporte

| Nivel | Contacto | Tiempo de respuesta |
|---|---|---|
| **Crítico** (sistema caído) | [teléfono / WhatsApp DevIA] | < 2 horas hábiles |
| **Alto** (función rota) | [email soporte] | < 8 horas hábiles |
| **Normal** (mejora / consulta) | [email soporte] | < 48 horas hábiles |

---

## Historial de releases

| Versión | Fecha | Cambios principales |
|---|---|---|
| 1.0.0 | | Entrega inicial |

---

*Documento generado con la skill `agente-dev-empresa`*
