# Frontend — Agente Dev Empresa

## Complementos obligatorios

| Complemento | Uso |
|---|---|
| **TanStack Query** | Cache, loading, errores y re-fetch de datos del API |
| **Lucide React** | Iconos |
| **Prettier** | Formato automático de código |

## Complementos recomendados

| Complemento | Cuándo |
|---|---|
| **shadcn/ui** | Tablas, modales, forms, dialogs (estilizados con tokens Adrian) |
| **Prisma seed** | Datos de prueba en dev (admin, roles) |

---

## Regla de diseño: identidad unificada (Adrian en todo el sistema)

El proyecto de empresa usa **un solo registro visual** en todo el frontend.
Adrian define la identidad; Impeccable asegura calidad y accesibilidad encima.

| Skill | Alcance | Responsabilidad |
|---|---|---|
| **Adrian** | Landing, login, dashboard, CRUD, formularios, tablas, modales | Paleta, tipografía, efectos, arquetipo, componentes visuales |
| **Impeccable** | Las mismas superficies | Contraste WCAG, responsive, edge cases, polish, harden |

### Qué significa “diseño unificado”

- Misma paleta, tipografía y tokens en `/`, `/login` y `/app/*`
- Mismos patrones visuales: spotlight cards, bento, dark tech, etc. adaptados a cada contexto
- Componentes compartidos en `components/design-system/` derivados del arquetipo Adrian
- La landing y el panel admin deben sentirse como **el mismo producto**

### Orden de aplicación

1. **Adrian primero** — elegir arquetipo, paleta, efectos base (`reference/02-archetypes.md`, `03-effects-catalog.md`)
2. **Portar a React + Tailwind** — componentes reutilizables para todo el frontend
3. **Impeccable después** — `audit`, `polish`, `harden` sobre el mismo sistema visual

### Prohibido (anti-patrón de armonía)

- Aplicar Adrian **solo** en login, landing o “pantalla demo” y dejar `/app/*` con Tailwind genérico
- Crear estilos inline o clases sueltas en una página **sin** pasar por `design-system/` o tokens
- Usar Impeccable `bolder` / `colorize` / rediseño total **sin** brief explícito del usuario (escenario empresa: `polish`, `harden`, `audit`)
- Generar un subproyecto HTML estático Adrian **aparte** del React del sistema
- Cerrar un módulo CRUD sin que use al menos un primitivo Adrian (card, layout, tipografía tokenizada)

### Entregables mínimos antes de módulos `/app/*`

| Artefacto | Contenido |
|---|---|
| `PRODUCT.md` | Qué es el producto, usuarios, flujos (Impeccable `init` si falta) |
| `DESIGN.md` | Arquetipo Adrian **uno solo**, paleta, tipografía, reglas de motion |
| `components/design-system/` | `tokens` + mínimo: layout auth, layout app (`AppShell`), 1–2 primitivos (p. ej. `SpotlightCard`) |
| `index.css` / tokens | Variables compartidas; **ninguna** pantalla define paleta propia |

Sin estos cuatro, **no** implementar CRUD ni dashboard “provisional”.

### Checklist de superficies (Adrian + Impeccable en todas)

Marcar cada ruta/componente al entregar. Tier A omite filas que no existan.

| Superficie | Adrian (tokens + primitivos) | Impeccable (mínimo) |
|---|---|---|
| `/` landing (si existe) | Hero/CTA con design-system | `audit`, `polish` |
| `/login`, `/register` | `AuthLayout` + identidad | `audit`, `harden` |
| Shell app (nav, header, sidebar) | Mismo fondo/tipo/card que auth | `audit`, `adapt` |
| Dashboard `/app` o home app | Métricas/cards del design-system | `craft` o `polish` |
| Cada módulo `/app/*` (listado, form, detalle) | Tablas/forms con tokens | `craft`, `harden` |
| Modales, toasts, banners (PWA, etc.) | Variantes del design-system | `clarify`, `polish` |
| Vacío / loading / error / 404 | Mismo lenguaje visual | `harden`, `onboard` |

**Apps sin landing (tier B, solo auth + app):** Adrian e Impeccable igual en auth + shell + todos los flujos; no hace falta `/` Persuade.

---

## Relación con las fases 0–4 del agente

La skill **Agente Dev Empresa** avanza por fases; el frontend **no va por otro cronograma** — se engancha así:

| Fase agente | Frontend (Adrian + Impeccable) |
|---|---|
| **0 — Clasificación** | Decidir si hay landing (tier A/C) o solo auth+app (B). No codear UI aún. |
| **1 — Diseño** | Arquetipo Adrian; borrador `PRODUCT.md` + `DESIGN.md`; matriz roles×pantallas |
| **2 — Scaffolding** | `design-system/` + layouts; Impeccable `context.mjs` una vez; `shape` en navegación/auth |
| **3 — Implementación** | Cada pantalla compone design-system; por módulo: Adrian visual + Impeccable `craft`/`harden` |
| **4 — Seguridad y deploy** | Impeccable `audit` + `polish` en **todo** `apps/frontend`; checklist de superficies completo |

### Tres pasadas Impeccable (obligatorias)

1. **Tras layout base (fin fase 2):** `audit` en `apps/frontend` — shell, auth, tokens, responsive base
2. **Tras cada módulo principal (fase 3):** `craft` o `harden` en ese módulo (CRUD, dashboard clave)
3. **Pre-prod (fase 4):** `audit` + `polish` global; verificar `prefers-reduced-motion` y contraste WCAG

### Modos Impeccable por superficie

| Superficie | Modo Impeccable | Comandos típicos |
|---|---|---|
| Landing `/` | **Persuade** | `shape` → Adrian → `audit`, `polish` |
| Auth, `/app/*`, herramientas | **Operate** | Adrian → `audit`, `craft`, `harden` |
| Docs/help embebida | **Read** | `shape`, `distill`, `polish` |

Adrian no tiene “modos” por pantalla: **un arquetipo** para todo; Impeccable adapta el **tipo de revisión**, no la identidad visual.

---

## Skill 1 — Adrian (`adrian-saenz-hostinger-premium-website`)

### Alcance: TODO el frontend

Adrian se aplica a **cada pantalla** del proyecto:

| Superficie | Qué aporta Adrian |
|---|---|
| `/` landing | Hero, bento, ticker, CTA |
| `/login` | Misma identidad visual, spotlight o fondo atmosférico |
| `/app` dashboard | Bento grid de métricas, cards con glow |
| `/app/[módulo]` CRUD | Tablas y formularios con el mismo lenguaje visual |
| Modales, toasts, estados vacío | Variantes del design system Adrian |

**Archetype recomendado:** Dark Tech / Maker Lab (sistemas de software).

**Efectos adaptables a React/Tailwind** (`reference/03-effects-catalog.md`):
- Spotlight card (cursor radial glow)
- Bento grid con métricas
- Tech ticker / marquee
- Fondos atmosféricos, micro-interacciones

### Adaptación técnica

Los efectos de Adrian son HTML/CSS/JS vanilla. En proyectos con esta skill se portan a
componentes React + Tailwind **reutilizables en todo el proyecto**.
No generar HTML estático ni un subproyecto separado para la landing.

### Design system compartido

```text
apps/frontend/src/
├── components/
│   ├── design-system/     # Tokens y primitivos Adrian (todo el app)
│   │   ├── SpotlightCard.tsx
│   │   ├── BentoGrid.tsx
│   │   ├── TechTicker.tsx
│   │   └── tokens.css     # Paleta, tipografía, sombras
│   ├── layout/            # Sidebar, Header (estilo Adrian)
│   └── features/          # Por módulo
├── pages/
│   ├── landing/
│   ├── auth/
│   └── app/
```

---

## Skill 2 — Impeccable (`impeccable`)

### Alcance: TODO el frontend (capa de calidad)

Impeccable trabaja **sobre** el diseño Adrian ya definido. No reemplaza la identidad visual.

| Paso | Acción |
|---|---|
| 1 | `node <impeccable-dir>/scripts/context.mjs --target apps/frontend` (**una vez por sesión**) |
| 2 | Asegurar `PRODUCT.md` y `DESIGN.md` en la raíz del frontend o del monorepo |
| 3 | Tres pasadas: layout (audit) → cada módulo (craft/harden) → pre-prod (audit + polish) |

**Reglas clave (sin anular Adrian):**
- Contraste WCAG ≥ 4.5:1 — ajustar tonos Adrian si hace falta, no cambiar el registro
- `prefers-reduced-motion` en toda animación
- Edge cases: sin datos, error de red, sesión expirada
- Comandos: `$impeccable audit`, `$impeccable polish`, `$impeccable harden`

---

## Matriz de decisión rápida

| Pantalla | Adrian | Impeccable |
|---|---|---|
| `/` landing | Identidad + efectos | audit / polish |
| `/login` | Identidad + efectos | audit / harden |
| `/app` dashboard | Identidad + bento/métricas | craft / polish |
| `/app/[módulo]` CRUD | Tablas/forms con tokens Adrian | craft / harden |
| Modales / toasts | Variantes del design system | clarify / polish |

---

## Flujo de diseño por fase (detalle frontend)

Alineado con **fases 1–4** del agente (ver tabla arriba). No saltar fase 1 de identidad.

### Fase 1 agente — Identidad global (Adrian)
- Elegir arquetipo y paleta; documentar en `DESIGN.md`
- Crear `components/design-system/` con tokens y primitivos
- Definir layouts auth + app (aún sin CRUD completo)

### Fase 2 agente — Estructura (Impeccable `shape` + Adrian)
- Navegación por módulos y roles
- Login/registro con `AuthLayout` e identidad Adrian
- **Pasada Impeccable 1:** `audit` en frontend tras shell usable

### Fase 3 agente — Módulos (Adrian + Impeccable `craft`/`harden`)
- Landing en `/` si el tier la incluye
- CRUD, tablas, formularios **solo** con design-system
- **Pasada Impeccable 2:** por cada módulo entregado

### Fase 4 agente — Calidad (Impeccable `polish` + `harden`)
- **Pasada Impeccable 3:** `audit` + `polish` en todo `apps/frontend`
- Checklist de superficies completo
- Contraste, móvil, `prefers-reduced-motion`

---

## TanStack Query — patrón estándar

```typescript
// apps/frontend/src/lib/api.ts
const API_URL = import.meta.env.VITE_API_URL;

export async function apiFetch<T>(
  path: string,
  options?: RequestInit
): Promise<T> {
  const token = localStorage.getItem('access_token');
  const res = await fetch(`${API_URL}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options?.headers,
    },
  });
  if (!res.ok) throw new Error(await res.text());
  return res.json();
}
```

Provider en `main.tsx`:
```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
const queryClient = new QueryClient();
```

---

## Prisma seed (dev)

`apps/backend/prisma/seed.ts` — usuario admin de prueba.
Ejecutar: `npx prisma db seed`
