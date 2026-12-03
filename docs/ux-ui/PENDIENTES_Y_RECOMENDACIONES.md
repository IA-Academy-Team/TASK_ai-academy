# Pendientes y recomendaciones

Fecha: 2026-12-03.

## Bloqueante para cerrar esta tarea

**Login local no funciona** (`Invalid origin: http://localhost:3000`, 403 en
`/api/auth/sign-in/email`). Hipótesis: una variable de entorno `BETTER_AUTH_URL` ya exportada en
el shell del operador pisa el valor de `.env` (Node `--env-file` no sobrescribe una variable que
ya existe en `process.env`). Acción sugerida para el operador:

```bash
env | grep BETTER_AUTH_URL
```

Si imprime algo, quitar ese export (perfil de shell) o anularlo antes de levantar la sesión, y
reiniciar. Una vez resuelto, repetir la auditoría visual en navegador (Fases 2, 14, 19 del brief
original) sobre los cambios ya hechos, antes de dar por buena esta intervención.

## Mejoras funcionales fuera de alcance (no implementadas aquí)

- **Reactivar usuario:** no existe ruta `/admin/usuarios/:id/activar`. Un usuario desactivado no
  tiene forma de volver a activarse desde la UI. Es un gap funcional, no visual — requiere un
  endpoint nuevo en `src/routes/admin.ts` (+ función en `src/db/users-repo.ts`), fuera del
  alcance de una tarea que explícitamente prohíbe tocar endpoints sin autorización puntual.
- **Búsqueda/filtros en Administración de usuarios:** el brief la permite como mejora opcional
  de presentación. No se implementó para mantener el cambio de esta vuelta acotado; es una buena
  siguiente tarea, chica y aislada.

## Riesgos de seguridad detectados (sin revelar secretos)

- `GENERIC_PASSWORD` (`src/schemas/admin.ts`) es una constante fija en el código usada para altas
  de usuario y restablecimientos de contraseña; el usuario está forzado a cambiarla en el primer
  login (`mustChangePassword`). Esto ya es una mitigación razonable, pero al ser un literal fijo
  en el repositorio, cualquiera con acceso de lectura al código la conoce. Vale la pena evaluar
  generarla aleatoriamente por operación en vez de un valor constante — es una decisión de
  seguridad, no visual, así que no se tocó acá.
- No se encontró ningún rol privilegiado preseleccionado por defecto en el formulario de "Crear
  usuario" (el `<select>` de rol no fuerza ningún `<option>` como seleccionado más allá del orden
  en que `ROLES` los declara) — se deja constancia de que se revisó, sin hallazgo.

## Deuda técnica observada (no corregida, fuera de alcance visual)

- El patrón `.row-menu` (CSS) existía en `styles.ejs` sin ningún uso real en el código antes de
  este trabajo — quedó de alguna iteración anterior. Ahora tiene un primer uso real en
  `admin/usuarios.ejs`; si aparecen más tablas con muchas acciones por fila, reusar ese mismo
  patrón (`aiacademyToggleRowMenu` / `closeAllRowMenus`) en vez de crear uno nuevo por vista.
- El atributo `title` como único nombre accesible para las acciones dinámicas del navbar
  (`partials/navbar.ejs`) es válido pero más frágil que `aria-label` en algunos lectores de
  pantalla/navegadores. No es un hallazgo (cumple accesibilidad básica), pero si se toca ese
  partial a futuro, preferir `aria-label`.

## Recomendaciones futuras

1. Fijar `BETTER_AUTH_URL` explícitamente en el script de arranque de desarrollo (documentado en
   `.env.example`, ya sincronizado) para evitar que una variable de shell heredada rompa el login
   local — esto es una recomendación de DX, no un cambio de código de esta tarea.
2. Una vez desbloqueado el login, correr el checklist de responsividad del brief (11
   resoluciones + zoom 125/150/200%) y capturar evidencia antes de considerar cerrado el audit
   visual completo.
3. Considerar Playwright (ya está en el stack, `pnpm test:e2e`) para un smoke test de "abrir cada
   modal, Escape lo cierra, el foco vuelve al botón que lo abrió" — cubriría el cambio de este
   trabajo con una prueba automatizada en vez de solo lectura de código.
