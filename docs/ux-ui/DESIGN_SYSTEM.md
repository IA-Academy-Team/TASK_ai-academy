# Sistema de diseño — Task by AI Academy

Este documento **registra** el sistema de diseño ya existente (no lo reinventa) y señala las
reglas de uso. Fuente única de verdad: `src/views/partials/styles.ejs`.

## Paleta (tokens CSS, `:root` / `[data-theme="dark"]`)

| Token | Claro | Oscuro | Uso |
|---|---|---|---|
| `--primary` / `--accent` | `#7346CC` | `#9636FF` | Acciones primarias, estado activo, foco de marca |
| `--primary-dark` | `#5A37A5` | `#AD5CFF` | Hover de botón primario |
| `--primary-text` | `#FFFFFF` | `#FFFFFF` | Texto sobre superficies primarias |
| `--nav` / `--navlight` | `#1D1930` / `#302844` | igual | Sidebar |
| `--lav` | `#F0EBFB` | `#F1E9FF` | Fondos sutiles de acento, hover |
| `--bg` | `#F7F8FC` | `#F2EFF8` | Fondo de página |
| `--paper` | `#FFF` | `#FFFFFF` | Superficies (tarjetas, modales) |
| `--ink` | `#252138` | `#201C2E` | Texto principal |
| `--text` | `#5A566B` | `#56516B` | Texto secundario |
| `--muted` | `#898699` | `#847FA0` | Texto terciario / placeholders |
| `--line` / `--border` | `#E9E8F0` | `#E6E1F0` | Bordes, divisores |
| `--green` / `--greenlight` | `#178168` / `#E7F6F0` | — | Éxito, prioridad baja |
| `--orange` / `--orangelight` | `#AB702B` / `#FFF1DE` | — | Revisión, prioridad alta |
| `--red` / `--redlight` | `#BD4565` / `#FCEBF0` | — | Bloqueada, prioridad crítica, destructivo |
| `--blue` / `--bluelight` | `#486FA8` / `#EAF1FC` | — | Prioridad media, info |
| `--focus-ring` | `#C3AAF9` | igual | `:focus-visible` |

**Regla:** ningún hex nuevo en un `.ejs`. Si una vista necesita un color dinámico (p. ej. el
color elegido por un usuario para su avatar), el *fallback* cuando no hay valor es siempre un
token (`var(--primary)`), nunca un literal — ver hallazgo H1 de `AUDITORIA_INICIAL.md`.

## Tipografía

`Poppins` / `Segoe UI` / Arial, cuerpo base `14px` (identidad de marca existente, no se cambia).
Escala en uso: título de página `25px/800`, sección `14-15px/780`, tarjeta `15-18px`, KPI
`24-28px/800-820` con `font-variant-numeric: tabular-nums`.

## Espaciado y radio

- Radio: `--radius-control: 12px` (botones/inputs), `--radius-card: 18px` (tarjetas/modales).
- Sombra: `--shadow-1` (reposo), `--shadow-2` (elevado/hover).
- Duración/easing: `--duration-fast` (150ms), `--duration-normal` (250ms),
  `--ease-standard: cubic-bezier(.2,.8,.2,1)`.

## Breakpoints en uso

`480px`, `540-650px`, `700-900px`, `750px` (sidebar/contenido), `1000-1100px`,
`1020-1050px` (layouts de dos columnas que colapsan a una). Cada vista define los suyos junto
a su propio bloque `<style>` — no hay un set único fijo, pero todos derivan de los tokens.

## Z-index (valores reales en `styles.ejs`)

| Capa | z-index |
|---|---|
| Sidebar | 85 (55 en modo drawer móvil, 50 su backdrop) |
| Navbar / breadcrumb | 30 (sticky) |
| Tooltip de sidebar compacta | 90 |
| Dropdown de notificaciones | 90 |
| Drawer | 70 |
| Modal | 80 |
| Row-menu / kebab | 5 (dentro de su `.kebab` relativo) |
| Toast stack | 200 |

## Accesibilidad — reglas activas

- `:focus-visible { outline: 3px solid var(--focus-ring) }` global.
- `@media (prefers-reduced-motion: reduce)` desactiva animaciones/transiciones global.
- **Nuevo (este trabajo):** todo `.modal`/`.drawer` recibe `role="dialog"` + `aria-modal="true"`
  al abrirse, el foco se mueve al primer control y queda atrapado (`Tab`/`Shift+Tab`) mientras
  esté abierto, `Escape` lo cierra y el foco vuelve al disparador — implementado una sola vez en
  `src/views/partials/sidebar.ejs` (incluido en toda página autenticada), no por vista.
- **Nuevo:** el contenedor de toasts (`#toast-stack`) tiene `role="status" aria-live="polite"`.

## Componentes y dónde viven

| Componente | Clase CSS | Patrón de apertura/cierre |
|---|---|---|
| Modal | `.modal` / `.modal-panel` (`.modal-panel-wide` para ancho mayor) | `classList.toggle('open')` en el contenedor `.modal` |
| Drawer | `.drawer` / `.drawer-panel` | igual que modal |
| Dropdown de notificaciones | `.notif-dropdown` dentro de `.kebab.notif-kebab` | `aiacademyToggleNotifDropdown()` en `navbar.ejs` |
| Menú de fila (kebab) | `.row-menu` dentro de `.kebab` | `aiacademyToggleRowMenu()` / `closeAllRowMenus()` — patrón nuevo, usado primero en `admin/usuarios.ejs`; **reusar este mismo patrón en cualquier tabla futura con acciones agrupadas** |
| Confirmación destructiva | `aiacademyConfirmModal(message, onConfirm, opts)` | Singleton en `sidebar.ejs`, reemplaza `window.confirm()` |
| Badge de estado/prioridad/rol | `.badge.<estado>` | Ver clases en `styles.ejs` líneas 160-176 |
| Ícono inline | `partials/icon.ejs` (`kind: '...'`) | Agregar un nuevo `kind` ahí, nunca un SVG suelto en una vista |

## Reglas de uso (no negociables de esta intervención)

1. Ningún hex nuevo en un `.ejs` — usar el token.
2. Un `.modal`/`.drawer` nuevo hereda el manejo de foco/Escape automáticamente con solo usar
   las clases `.modal`/`.drawer`/`.modal-panel`/`.drawer-panel` existentes — no reimplementar.
3. Una tabla con más de 2-3 acciones por fila agrupa las secundarias en `.row-menu`, siguiendo
   el patrón de `admin/usuarios.ejs`.
4. Toda acción representada solo por ícono lleva `aria-label` (o `title`, ya cubierto en
   `navbar.ejs` para acciones dinámicas).
5. Toda fila de tabla clickeable (`<tr onclick="...">`) lleva `tabindex="0"` y es activable con
   Enter/Espacio — manejador único en `sidebar.ejs`, mismo patrón que foco/Escape de modales.

## Addendum — segunda pasada (2026-12-03)

Brief nuevo pidió variantes de botón (PRIMARY/SECONDARY/TERTIARY/ICON/DESTRUCTIVE), radio `8px` y
tipografía `14px` para botones. Verificado: el sistema de 5 roles **ya existe**
(`.btn.primary`/`.btn`/`.btn.subtle`/`.btn.danger`/`.btn-icon`) — no hay nada que centralizar de
nuevo. Los dos valores numéricos (radio `12px→8px`, fuente `12px→14px`) **no se tocaron**: ver
`INVENTARIO_BOTONES_ICONOS.md` para el porqué (token de radio compartido con inputs/selects;
cambio de tamaño de botón en decenas de vistas sin poder verificarlo renderizado). Quedan en
`PENDIENTES_Y_RECOMENDACIONES.md` como cambio futuro, a aplicar con sesión de navegador
funcionando.

Gaps reales encontrados en esta pasada (no existían antes, sí lo pedía el brief):
- Estado `loading` de botón (spinner mientras un formulario envía) — no existe, no se agregó.
- Estado `:disabled` explícito en CSS de `.btn` — no existe, no se agregó.

Ambos quedan documentados en `PENDIENTES_Y_RECOMENDACIONES.md`, no implementados a ciegas.
