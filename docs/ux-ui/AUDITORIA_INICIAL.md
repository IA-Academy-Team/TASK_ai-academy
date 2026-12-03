# Auditoría inicial — Task by AI Academy

Fecha: 2026-12-03

## Diagnóstico general

La app **ya tiene** un sistema de diseño centralizado y maduro, no se partió de cero:

- Design tokens en `src/views/partials/styles.ejs` (`:root` + `[data-theme="dark"]`): color,
  radio, sombra, duración/easing, todos como variables CSS.
- Tema claro/oscuro con persistencia (`localStorage`) y sin parpadeo (`theme-init.ejs`).
- Sidebar expandible/contraída con persistencia, tooltips en modo compacto, drawer móvil.
- Breakpoints responsivos ya presentes en casi todas las vistas (750px, 900-1100px, 480-650px).
- Modal de confirmación propio (reemplaza `window.confirm()`), toasts, kanban drag&drop,
  componente de tabla con sombra de scroll sin JS.

Por lo tanto el alcance real de esta intervención es **auditoría dirigida + correcciones
puntuales verificadas**, no una reconstrucción. Inventar hallazgos sin evidencia de código
o de navegador habría violado la restricción de no fabricar datos.

## Stack identificado

Express 5 · TypeScript · EJS (server-rendered) · PostgreSQL 17 · Drizzle ORM · better-auth ·
Zod · Vitest + Supertest · Playwright. Ver `CLAUDE.md` del proyecto para la arquitectura completa.

## Inventario de pantallas

Login, Dashboard (`inicio.ejs`), Proyectos (lista/nuevo/detalle/configuración/importar),
Plan semanal, Mis tareas, Tareas (nueva/editar/detalle/entrega/horas-apoyo/auditoría),
Operatividad (`equipo.ejs`), Productividad, Solicitudes de apoyo, Notificaciones, Perfil,
Administración de usuarios, cambio de contraseña, error.

## Línea base funcional (verificada, no asumida)

| Comprobación | Resultado |
|---|---|
| `pnpm lint` | ✅ sin hallazgos |
| `pnpm typecheck` | ✅ sin errores |
| `pnpm test` (Vitest) | ✅ 241/241 pasan, 37 archivos |
| Servidor de desarrollo | ✅ levanta en `localhost:3000` |
| Login en navegador (Chrome/Claude Browser) | ❌ **bloqueado** — ver abajo |

## Bloqueo de auditoría visual en vivo

El login devuelve 403 (`Invalid origin: http://localhost:3000` en los logs de better-auth).
Causa probable: `BETTER_AUTH_URL` no coincide con el origen real, o una variable de entorno
del shell del operador pisa el valor de `.env` (Node `--env-file` no sobrescribe una variable
ya presente en `process.env`). `.env` está fuera del alcance de lectura/edición de este agente
por política de permisos del proyecto, y `src/lib/auth.ts` está fuera de alcance de esta tarea
(restricción explícita: no tocar autenticación). Se le pidió al operador verificar
`env | grep BETTER_AUTH_URL` en su propia terminal; sin esa corrección, **no se pudo completar
la auditoría visual en navegador** para las pantallas autenticadas.

Por esta razón, la matriz de hallazgos de abajo es de **lectura de código** (vistas + estilos +
rutas), no de renderizado real. Todo hallazgo está marcado como verificado contra el código
fuente; ninguno es una suposición de "cómo se vería".

## Matriz de hallazgos

| ID | Módulo | Hallazgo | Evidencia | Gravedad | Causa técnica | Solución | Estado |
|---|---|---|---|---|---|---|---|
| H1 | Global (avatares) | Color de avatar hardcodeado `#7346CC` como fallback en 5 archivos — en tema oscuro `--primary` es `#9636FF`, así que un usuario sin color propio muestra el morado del tema claro en modo oscuro | `sidebar.ejs:36`, `proyectos/index.ejs:207`, `proyectos/detalle.ejs:131,198`, `equipo.ejs:55` (antes del fix) | Media | Hex literal en `.ejs` en vez de token `var(--primary)` | Reemplazar fallback por `var(--primary)` / `var(--primary-text)` | ✅ Corregido |
| H2 | Global (modales/drawers) | Ningún modal o drawer se cierra con `Escape`; el foco no se mueve al abrir ni se restaura al cerrar; faltan `role="dialog"`/`aria-modal` | Grep `Escape` en `src/views` → 0 resultados; inspección de `sidebar.ejs` (`aiacademyConfirmModal`) y de cada vista con `.modal`/`.drawer` | Alta | No había manejo de foco ni listener de teclado para overlays | Observer genérico en `sidebar.ejs` (compartido por toda página autenticada): Escape cierra el overlay abierto, Tab queda atrapado dentro, foco se restaura al cerrar, `role="dialog"`/`aria-modal="true"` se setean al abrir | ✅ Corregido |
| H3 | Admin → Usuarios | Fila de un admin viendo su propia cuenta muestra el botón "Desactivar" aunque el servidor siempre lo rechaza (`No podés desactivar tu propia cuenta`) — acción visible que garantiza error | `src/routes/admin.ts` línea ~108 vs. condición de la vista (antes del fix) | Media | La vista solo chequeaba `u.isActive`, no `u.id !== user.id`, para mostrar "Desactivar" | Ocultar toda la columna de acciones para la propia fila del admin | ✅ Corregido |
| H4 | Admin → Usuarios | Hasta 4 acciones visibles por fila (editar rol, desactivar, restablecer contraseña, eliminar) sin agrupar — exactamente la oportunidad que el propio brief marcó como "identificada preliminarmente" | `admin/usuarios.ejs` (antes del fix) | Media | Sin menú contextual; CSS `.row-menu` ya existía en `styles.ejs` pero **sin usar en ningún lado** (confirmado por grep) | Agrupar en un menú de tres puntos (ícono `more` nuevo en `icon.ejs`) con las 4 acciones; se unificaron columnas a Usuario (avatar+nombre+email)/Rol/Estado/Acciones | ✅ Corregido |
| H5 | Global (toasts) | Los toasts de error y de solicitud de apoyo se insertan dinámicamente sin `aria-live`/`role="status"` — un lector de pantalla nunca los anuncia | `getToastStack()` en `sidebar.ejs` (antes del fix) | Media | Contenedor de toasts sin atributos ARIA | `role="status" aria-live="polite"` en el contenedor | ✅ Corregido |
| H6 | Admin → Usuarios | No existe ruta de "reactivar" usuario (`/admin/usuarios/:id/activar`) — un usuario inactivo no tiene forma de volver a activarse desde la UI | `src/routes/admin.ts` (grep `activar` solo matchea `desactivar`) | Media (funcional, no visual) | Falta de endpoint — fuera del alcance de esta tarea (no se puede inventar un endpoint nuevo sin autorización) | No se implementa aquí; documentado en `PENDIENTES_Y_RECOMENDACIONES.md` | ⏳ Pendiente (fuera de alcance) |
| H7 | Global | Auditoría visual en navegador (responsividad real, estados hover/focus renderizados, contraste medido, overflow real) no se pudo ejecutar por el bloqueo de login | — | — | Bloqueo de entorno (`.env`/origin), no de la UI | Repetir este checklist con el navegador una vez resuelto el login | ⏳ Pendiente, documentado en `QA_REPORT.md` |

## Hipótesis no verificadas (explícitamente no tratadas como hallazgos)

Todo lo que el brief original listaba como posible problema (overflow horizontal, z-index,
contraste insuficiente, tablas que exceden el viewport, etc.) **no se reporta como hallazgo**
salvo lo de la tabla de arriba, porque no hay evidencia de código que lo confirme y la
verificación visual en navegador quedó bloqueada. Afirmar que existen sin verificarlos
violaría la regla de "diferenciar errores comprobados de hipótesis pendientes".
