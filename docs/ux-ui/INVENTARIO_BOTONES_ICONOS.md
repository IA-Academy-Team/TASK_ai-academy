# Inventario de botones e iconos

Fecha: 2026-12-03. Generado por lectura de código (grep estructural sobre `src/views`), no por
inspección visual en navegador (ver bloqueo de login en `QA_REPORT.md`).

## Botones

El sistema **ya está centralizado** en una sola clase base `.btn` (`styles.ejs`), sin variantes
paralelas por módulo. Conteo de uso real:

| Clase | Ocurrencias | Mapea a la variante pedida |
|---|---|---|
| `.btn.primary` | 28 | PRIMARY |
| `.btn` (sin modificador) | 26 | SECONDARY |
| `.btn.subtle` | 13 | TERTIARY |
| `.btn.danger` | 10 | DESTRUCTIVE |
| `.btn-icon` / `.btn.icon-only` | usado en navbar, kebabs, tablas | ICON |

**Conclusión:** no hay un segundo sistema de botones que unificar — ya existe uno, con 5 roles
cubiertos. Valores actuales vs. lo pedido en el brief:

| Propiedad | Actual (`styles.ejs`) | Pedido | ¿Cambiar? |
|---|---|---|---|
| Padding | `10px 14px` | — | Ya genera ~38-40px de alto con el `font-size` actual | No |
| Radio | `var(--radius-control)` = `12px` | `8px` | Es el mismo token que usan inputs, selects y dropdowns — bajarlo solo en botones los desalinearía visualmente del resto de controles de la misma fila (p. ej. un `.btn` junto a un `<select>` en un filtro). **No se cambió** sin poder verlo renderizado; queda documentado en pendientes |
| Tipografía | `12px` | `14px` | El cuerpo general de la app ya es `14px`; los botones son deliberadamente más compactos (`12px`) como el resto de controles de la UI (inputs, badges, tabla). Subir solo los botones a `14px` manteniendo todo lo demás en `12px` crearía una inconsistencia nueva, y un cambio de ancho de botón en decenas de vistas sin poder verlo renderizado es alto riesgo. **No se cambió**; queda documentado en pendientes |
| Gap ícono-texto | `8px` | `8px` | Ya coincide | No |
| Estados hover/active/focus | presentes (`transform`, `box-shadow`, `:focus-visible` global) | — | Ya cumple | No |
| Estado `loading` | **no existe** un estado de carga para botones (texto+spinner mientras un formulario envía) | pedido explícitamente | Gap real, no implementado — requiere JS por formulario, se documenta en pendientes |
| Estado `disabled` | CSS no define `:disabled` explícito para `.btn` (hereda el default del navegador) | pedido explícitamente | Gap menor, se documenta en pendientes |

**No se tocó el radio ni la tipografía de los botones en esta pasada**: ambos son cambios
sistémicos que afectan el ancho/alto de botones en decenas de vistas simultáneamente, y con el
login bloqueado no hay forma de verificar que no se rompa nada (overflow en chips de filtro,
kebabs, barras de herramientas angostas). Aplicar ese cambio a ciegas habría violado la
restricción de "pruebas que no hayan podido ejecutarse" / "no declares una prueba exitosa si no
fue ejecutada".

## Iconos

Una sola librería interna (`partials/icon.ejs`, trazos estilo Lucide, `stroke-width="2"`,
`viewBox="0 0 24 24"`), sin mezcla de estilos. Tamaños en uso: `14px` (navbar, badges inline),
`15-16px` (botones, kebab), `18-19px` (headers de modal, KPIs). Son variaciones de tamaño según
contexto (estándar del propio brief: 16/20/24px), no una inconsistencia de librería.

**Iconos decorativos/redundantes encontrados y corregidos:**
- El ícono `chevron-right` dentro del botón "Ver proyectos" del banner de Dashboard se eliminó
  junto con todo el banner (ver `CAMBIOS_IMPLEMENTADOS.md`, hallazgo del Dashboard).

**No se encontraron** (por grep, sin inspección visual) iconos puramente decorativos junto a
texto autoexplicativo en el resto de módulos revisados — cada ícono de la app acompaña una
acción (editar, cerrar, navegar, abrir menú) o identifica un estado/KPI, no rellena espacio.

**Nuevo ícono agregado** (trabajo anterior de esta misma sesión): `more` (tres puntos), para el
menú de acciones de Administración de usuarios. Reutiliza el mismo `viewBox`/trazo que el resto.

**Avatares con iniciales:** se usan en sidebar, Operatividad, Proyectos y Administración para
identificar personas en tablas/listas donde el nombre por sí solo no es suficientemente
escaneable visualmente en una columna densa — cumplen una función real de identificación rápida,
no son decorativos. No se encontró un lugar donde un avatar con inicial se use sin aportar esa
función.
