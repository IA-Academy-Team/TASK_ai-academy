# Cambios implementados

Fecha: 2026-12-03. Todos los cambios son visuales/accesibilidad, aditivos y reversibles — ninguno
toca esquema de base de datos, rutas, autorización, reglas de negocio, cálculos ni variables de
entorno.

## 1. Fix de color de avatar en modo oscuro (H1)

**Archivos:** `src/views/partials/sidebar.ejs`, `src/views/proyectos/index.ejs`,
`src/views/proyectos/detalle.ejs` (2 lugares), `src/views/equipo.ejs`.

**Qué:** el fallback de color de avatar (cuando el usuario no eligió uno propio) era el literal
`#7346CC`, que es el `--primary` del tema **claro**. En tema oscuro `--primary` es `#9636FF`, así
que el avatar quedaba con el morado equivocado.

**Cambio:** `u.color || '#7346CC'` → `u.color || 'var(--primary)'` (y `color:#fff` →
`color:var(--primary-text)`), en los 5 puntos donde aparecía.

**Justificación técnica:** respeta la regla del proyecto ("ningún hex nuevo en un `.ejs`") y
hace que el avatar siga el tema activo igual que el resto de la UI.

**Riesgo:** ninguno — `var(--primary)` es un valor CSS válido en `background`, ya usado en todo
el resto de la app.

## 2. Cierre con Escape + manejo de foco para modales y drawers (H2)

**Archivo:** `src/views/partials/sidebar.ejs` (incluido en toda página autenticada — un solo
lugar para toda la app).

**Qué:** ningún modal/drawer se cerraba con `Escape`, el foco no se movía al abrir ni se
restauraba al cerrar, y faltaban `role="dialog"`/`aria-modal`.

**Cambio:** un `MutationObserver` sobre `document.body` detecta cuándo cualquier `.modal` o
`.drawer` gana/pierde la clase `open` (la misma clase que ya usa toda la app para abrir/cerrar).
Al abrir: guarda el elemento con foco, setea `role="dialog"` + `aria-modal="true"` en el panel,
mueve el foco al primer control enfocable. Mientras está abierto: `Tab`/`Shift+Tab` quedan
atrapados dentro del panel. `Escape` cierra el overlay abierto más "arriba" (modal > drawer >
row-menu/dropdown > sidebar móvil) y, al cerrar, el foco vuelve a quien lo abrió.

**Por qué este enfoque:** es completamente genérico y no requiere tocar ninguna de las ~15
vistas que abren modales con su propio `onclick` inline — solo depende de la clase `open` que
ya comparten todas.

**Riesgo:** bajo. Es aditivo (nuevo bloque `<script>`), no reemplaza ninguna función existente.
Verificado: `pnpm lint`, `pnpm typecheck`, `pnpm test` (241/241) siguen en verde después del
cambio. **No verificado en navegador** — ver `QA_REPORT.md`.

## 3. Administración de usuarios: menú de acciones agrupado + fix de fila propia (H3, H4)

**Archivo:** `src/views/admin/usuarios.ejs`, `src/views/partials/icon.ejs` (nuevo ícono `more`).

**Qué:**
- La tabla pasó de 5 columnas (Nombre, Email, Rol, Estado, Acciones) a 4 (Usuario, Rol, Estado,
  Acciones), fusionando nombre + email en una celda con avatar (mismo patrón `chip-avatar` que
  ya usan `equipo.ejs` y `proyectos/detalle.ejs`).
- Las hasta 4 acciones por fila (cambiar rol, desactivar, restablecer contraseña, eliminar) se
  agruparon en un menú contextual de tres puntos (`.row-menu`, clase CSS que ya existía en
  `styles.ejs` pero no se usaba en ningún lado — confirmado por grep antes del cambio).
- La fila del propio admin ya no muestra ningún botón de acción: antes mostraba "Desactivar"
  aunque el servidor siempre lo rechaza con "No podés desactivar tu propia cuenta" (bug real,
  no cosmético).

**Qué NO cambió:** ninguna ruta, ningún permiso, ninguna validación de `src/routes/admin.ts`.
Las mismas 4 acciones, con las mismas condiciones de visibilidad (`u.id !== user.id` para rol/
restablecer/eliminar, `u.isActive` para desactivar), solo que ahora agrupadas y sin el caso de
la fila propia. Los `<form method="post" action="...">` originales se mantienen intactos, solo
cambió el elemento `<button>` dentro de cada uno (de `.btn` a `.row-menu-item`).

**Riesgo:** bajo. Cambio de presentación sobre la misma tabla; la confirmación de eliminar sigue
pasando por el mismo modal `#confirm-delete-modal`.

## 4. Toasts anunciados por lector de pantalla (H5)

**Archivo:** `src/views/partials/sidebar.ejs`.

**Qué:** el contenedor de toasts (errores, solicitudes de apoyo) se crea dinámicamente por JS
sin ningún atributo ARIA — un lector de pantalla nunca los anuncia.

**Cambio:** `role="status" aria-live="polite"` en `#toast-stack` al crearse.

**Riesgo:** ninguno.

## Gate ejecutado después de cada cambio

```
pnpm lint       → ✅ sin hallazgos (108 archivos)
pnpm typecheck  → ✅ sin errores
pnpm test       → ✅ 241/241 tests, 37 archivos
```

## Lo que se decidió NO tocar (y por qué)

- **Reescritura del layout global, sidebar o navbar:** ya cumplen lo que el brief pedía
  (expandible/contraída, drawer móvil, tooltips, persistencia, z-index documentado).
- **Tokens de color/espaciado/radio:** ya existen y son consistentes; no se introdujo un segundo
  sistema de diseño en paralelo al existente.
- **Dashboard, Proyectos, Plan semanal, Mis tareas, Operatividad, Solicitudes:** se revisó el
  código (estilos, breakpoints, estructura) y no se encontró una violación concreta y verificable
  del sistema de diseño existente — ver "Hipótesis no verificadas" en `AUDITORIA_INICIAL.md`.
  Inventar cambios sin evidencia habría sido una reescritura especulativa, prohibida por el
  propio alcance del trabajo.
- **Búsqueda/filtros en Administración de usuarios:** el brief lo marca como mejora opcional
  "solo si no existen". No se implementó esta vez para mantener el cambio acotado y verificable;
  queda en `PENDIENTES_Y_RECOMENDACIONES.md`.
