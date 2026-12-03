# Segunda pasada UX/UI — informe (2026-12-03)

Responde al brief "REFACTORING UX/UI Y OPTIMIZACIÓN OPERATIVA". Complementa (no reemplaza) los
documentos de la primera pasada: `AUDITORIA_INICIAL.md`, `DESIGN_SYSTEM.md`,
`CAMBIOS_IMPLEMENTADOS.md`, `QA_REPORT.md`, `PENDIENTES_Y_RECOMENDACIONES.md`, y
`INVENTARIO_BOTONES_ICONOS.md` (nuevo, esta pasada).

**Método:** lectura de código (`src/views/**`), sin sesión de navegador autenticada — login
sigue bloqueado por el error de origen de better-auth ya documentado en `QA_REPORT.md`
(`[Better Auth]: Invalid origin: http://localhost:3000`), reproducido otra vez al reintentar en
esta pasada. Ningún cambio visual/responsivo se verificó renderizado; solo por lectura +
`pnpm lint && pnpm typecheck && pnpm test`.

## 1. Matriz de textos — eliminados y conservados

| Texto | Vista | Acción | Motivo |
|---|---|---|---|
| Subtítulo "Proyectos, tareas, responsables..." bajo el `<h1>` de Dashboard | `inicio.ejs` | **Eliminado** | Repetía el propósito ya obvio por el título + las secciones debajo |
| Banner `.control-hero` completo ("Planificá, entregá y validá con claridad" + texto + CTA "Ver proyectos") | `inicio.ejs` | **Eliminado** | Triplicaba el dato "Proyectos activos" (ya está como KPI arriba) y el link a `/proyectos` (ya está en el sidebar) — puro relleno decorativo sin dato ni acción nueva |
| "Carga de tareas que vencen hoy/esta semana/este mes" (subtítulo bajo el selector de período) | `equipo.ejs` | **Conservado** | Es contextual, cambia según el filtro activo — explica qué mide el período elegido, no es decorativo |
| "Consulta responsables, tareas asignadas, esfuerzo estimado y horas confirmadas sin confundir..." | `equipo.ejs` | **Conservado, con nota** | Es la advertencia de interpretación de datos más importante del módulo (brief exige exactamente esto: no confundir horas presupuestadas con ocupación real) — no es relleno, es una restricción de lectura de métricas. No se tocó |
| `team-load-note` ("La carga pendiente suma... no se interpreta directamente como ocupación semanal...") | `equipo.ejs` | **Conservado** | Mismo motivo — es la aclaración de semántica temporal que el brief pide explícitamente que exista |
| Etiquetas de columna de tabla, badges de estado, valores de KPI, fechas de vencimiento | todas | **Conservado** | Información necesaria para interpretar la fila/métrica — nunca se tocan por regla del brief |

No se encontraron, en el resto de vistas revisadas (`mis-tareas.ejs`, `proyectos/detalle.ejs`,
`admin/usuarios.ejs`), subtítulos redundantes adicionales ni textos permanentes de instrucción
que debieran convertirse en ayuda contextual — ya usan `title`/`placeholder` para eso donde
aplica.

## 2. Inventario de componentes unificados

Ya cubierto en detalle por `DESIGN_SYSTEM.md` (sección "Componentes y dónde viven"). Resumen de
lo verificado en esta pasada, por tipo de componente del brief:

| Tipo | Estado |
|---|---|
| Botones | Un solo sistema, 5 roles — ver `INVENTARIO_BOTONES_ICONOS.md` |
| Inputs/selects/checkboxes | Clases únicas en `styles.ejs`, sin variante paralela por vista |
| Tabs | Patrón `.filters a.on` reusado igual en `equipo.ejs`, `mis-tareas.ejs`, `proyectos/index.ejs` |
| Badges | Una clase `.badge.<estado>` para todos los estados/prioridades/roles |
| Tooltips | `title` nativo del navegador en botones ícono — no hay tooltip custom paralelo |
| Dropdowns | Dos patrones, ambos documentados y reusables: `.notif-dropdown` (navbar) y `.row-menu` (filas de tabla, nuevo esta sesión en `admin/usuarios.ejs`) |
| Modales/drawers | `.modal`/`.drawer` únicos, foco/Escape centralizados en `sidebar.ejs` |
| Tablas | `.table`/`.table-wrap` únicos; `empty-state.ejs` para vacío en todas |
| Tarjetas | `.card` única |
| Headers de página | `.topbar`/`.page-title` únicos |

No se encontró un segundo sistema paralelo en ningún componente — coincide con la conclusión de
la primera pasada.

## 3. Informe de optimización — Operatividad (`equipo.ejs`)

Comparación contra las 5 secciones del brief:

| Sección pedida | Estado actual | Gap |
|---|---|---|
| 1. KPIs globales (personas activas, pendientes, en ejecución, horas presupuestadas abiertas) | **Ya existe** — `team-kpis`, 4 tarjetas | Ninguno |
| 2. Distribución de tareas por colaborador (principal vs. apoyo), visualización comparativa | Columna "Principal/apoyo" en la tabla (`r.owned / r.support`) existe, pero **sin gráfico comparativo** | Falta visualización — no se agregó a ciegas sin poder ver el render |
| 3. Carga por colaborador (presupuestadas abiertas, registradas, confirmadas, capacidad ref.) | **Ya existe**, columnas separadas y con nota explícita de no-conflación | Ninguno — este es el punto que el brief más exige y ya está bien resuelto |
| 4. Alertas de atención prioritaria (revisión pendiente, vencidas, concentración) | **No existe** una sección separada de alertas | Gap real |
| 5. Tabla completa de colaboradores | **Ya existe** | Ninguno |
| Filtros: colaborador/proyecto/estado/tipo-responsabilidad/período | Solo filtro de **período** (día/semana/mes) existe | Faltan 4 filtros |
| Orden por tareas-pendientes/horas-presupuestadas/registradas/confirmadas | Tabla **no es ordenable** por columna | Gap real |
| Detalle de colaborador sin perder contexto de tabla | **Ya existe** — modal (`aiacademyOpenPersonModal`) sobre la misma página, la tabla sigue debajo | Ninguno |
| No tratar horas presupuestadas como ocupación real | **Ya cumplido** — nota explícita en la UI | Ninguno |
| No auto-clasificar sobrecarga sin datos comparables | **Ya cumplido** — `threshold-*` es visual (color de barra), no una etiqueta "sobrecargado" automática sin period match | Ninguno |

**Decisión de esta pasada:** no se implementaron los 3 gaps (gráfico comparativo, sección de
alertas, filtros/orden adicionales). Razón: son componentes nuevos de UI con lógica de
agregación propia (qué cuenta como "revisión pendiente" vs. "vencida" vs. "concentración de
responsabilidades" debe definirse con cuidado para no inventar un cálculo que no esté ya en el
backend — el brief prohíbe explícitamente inventar métricas), y no hay forma de verificarlos
renderizados con el login bloqueado. Quedan en `PENDIENTES_Y_RECOMENDACIONES.md` como trabajo de
seguimiento, con el detalle de qué dato ya existe en el repo para cada uno (de donde ya salen
`owned`/`support`/`pending`/`openHours` por fila, una sección de alertas podría derivarse sin
nueva query — pero construir esa derivación sin verla en pantalla es alto riesgo).

## 4. Archivos modificados (esta pasada, sin commitear aún)

| Archivo | Cambio |
|---|---|
| `src/views/inicio.ejs` | Eliminado subtítulo redundante y banner `.control-hero` completo (+ su CSS, incl. fragmento de `@media`) |
| `src/views/mis-tareas.ejs` | `tabindex="0"` en 3 filas de tabla clickeables |
| `src/views/equipo.ejs` | `tabindex="0"` en la fila de colaborador clickeable |
| `src/views/proyectos/detalle.ejs` | `tabindex="0"` en la fila de tarea clickeable |
| `src/views/partials/sidebar.ejs` | Nuevo manejador global Enter/Espacio para `tr[tabindex="0"]` |
| `docs/ux-ui/INVENTARIO_BOTONES_ICONOS.md` | Nuevo |
| `docs/ux-ui/DESIGN_SYSTEM.md` | Addendum de esta pasada |
| `docs/ux-ui/SEGUNDA_PASADA_2026-12-03.md` | Este archivo |

Nada en `src/db/**`, `src/routes/**`, `src/lib/auth.ts`, esquemas, migraciones, ni `.env*` —
cumple la restricción de la sección 8 del brief.

## 5. Informe de pruebas

```
pnpm lint       → biome check . → Checked 108 files. No fixes applied.
pnpm typecheck  → tsc --noEmit → sin errores
pnpm test       → 37 test files, 241 tests — todos pasan
```

**No ejecutado / no verificable esta pasada:** pruebas visuales, responsive real, navegación por
teclado real en navegador, Playwright E2E (requiere login, mismo bloqueo de origen de
better-auth). El fix de `tabindex`/Enter/Espacio se verificó solo por lectura de código (el
manejador intercepta `keydown`, busca `e.target.closest('tr[tabindex="0"]')`, llama
`row.click()`) — no se vio actuar en un navegador real.

## 6. Pendientes y riesgos (nuevos de esta pasada)

Se agregan a los ya listados en `PENDIENTES_Y_RECOMENDACIONES.md` (ese documento no se reescribe
aquí, solo se referencian los nuevos):

1. **Radio (`12px→8px`) y tipografía (`12px→14px`) de botones** — no aplicado, requiere
   verificación visual primero (ver addendum en `DESIGN_SYSTEM.md`).
2. **Estado `loading`/`:disabled` de botón** — no existe, no se agregó sin poder probarlo.
3. **Operatividad: gráfico comparativo, sección de alertas, filtros/orden adicionales** — no
   implementados, ver sección 3 arriba para el detalle de qué dato ya existe para cada uno.
4. **Login/better-auth sigue bloqueado** — mismo hallazgo de `QA_REPORT.md`, reproducido otra vez;
   toda verificación visual de ambas pasadas queda pendiente hasta resolverlo.
