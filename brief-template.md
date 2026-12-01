# Brief — Agente Dev Empresa

Copia y completa este bloque al iniciar un proyecto con la skill `agente-dev-empresa`.

```yaml
tier: A | B | C
tier_justificacion: ""
proyecto: ""
cliente: ""
descripcion: ""
dominio: ""

usuarios:
  - admin
  - operador

roles:
  admin: "Acceso total"
  operador: "Solo módulos asignados"

modulos:
  - nombre: ""
    descripcion: ""
    prioridad: alta | media | baja

entidades:
  - nombre: ""
    campos: []
    relaciones: []

integraciones:
  - email
  # - pagos
  # - whatsapp

requiere_pagos: false
pasarela_pago: ""  # Recurrente / QPayPro si aplica

requisitos_no_funcionales:
  usuarios_concurrentes: 50
  disponibilidad: "99%"
  retencion_logs_dias: 30

# Fase 1 — normas complementarias (ver reference-iso27000.md)
normas_extra:
  iso_29134: false   # true: PII, finanzas, salud, identidad
  iso_27701: false   # true: DPA / privacidad contractual
  iso_27017: false
  iso_27018: false
  owasp_asvs_nivel: 1  # 2 si auth fuerte, datos sensibles o pagos

infra:
  vps: "Hostinger KVM 1"
  db: "PostgreSQL 16"
  proxy: "Caddy"
  dns: "Cloudflare"

plazo_semanas: 4
contacto_cliente: ""
```

## Ejemplo

```yaml
proyecto: "Sistema de Citas Clínica"
cliente: "Clínica Ejemplo"
descripcion: "Agenda médica con roles admin, recepción y doctor"
dominio: "citas-clinica.com"

usuarios:
  - admin
  - recepcion
  - doctor

roles:
  admin: "Configuración y reportes"
  recepcion: "Agendar y reprogramar citas"
  doctor: "Ver agenda propia"

modulos:
  - nombre: "Pacientes"
    descripcion: "CRUD de pacientes"
    prioridad: alta
  - nombre: "Citas"
    descripcion: "Calendario y estados de cita"
    prioridad: alta
  - nombre: "Reportes"
    descripcion: "Citas por doctor y por mes"
    prioridad: media

entidades:
  - nombre: "Patient"
    campos: [full_name, phone, email, birth_date]
    relaciones: [appointments]
  - nombre: "Appointment"
    campos: [patient_id, doctor_id, starts_at, status]
    relaciones: [patient, doctor]

integraciones:
  - email

requiere_pagos: false

infra:
  vps: "Hostinger KVM 1"
  db: "PostgreSQL 16"
  proxy: "Caddy"
  dns: "Cloudflare"

plazo_semanas: 4
```
