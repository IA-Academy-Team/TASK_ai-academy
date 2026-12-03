# QA Report

Fecha: 2026-12-03.

## Pruebas ejecutadas y resultado

| Prueba | Comando | Resultado |
|---|---|---|
| Lint | `pnpm lint` (Biome) | ✅ 108 archivos, sin hallazgos |
| Typecheck | `pnpm typecheck` (`tsc --noEmit`) | ✅ sin errores |
| Unitarias + integración | `pnpm test` (Vitest) | ✅ 241/241 tests, 37 archivos |
| Servidor de desarrollo | `pnpm dev` vía Postgres local (`pnpm db:up`, puerto 5433) | ✅ levanta en `localhost:3000` |
| Migraciones | `pnpm db:migrate` | ✅ aplicadas sin error |

Estas cinco corridas se ejecutaron **antes** de cualquier cambio (línea base) y **después** de
cada cambio (lint/typecheck/test se corrieron de nuevo tras los 4 cambios de
`CAMBIOS_IMPLEMENTADOS.md`) — mismos resultados en ambos momentos.

## Bloqueo: auditoría visual en navegador

**No se pudo completar.** El login devuelve `403 Forbidden` en
`POST /api/auth/sign-in/email`, con `[Better Auth]: Invalid origin: http://localhost:3000` en
los logs del servidor. Se intentó:

1. Restablecer la contraseña del usuario admin semilla vía el propio repositorio de la app
   (`resetUserPassword` en `src/db/users-repo.ts`, mismo mecanismo que usa la función de
   "restablecer contraseña" de Administración de usuarios) — esto funcionó, la contraseña quedó
   bien seteada.
2. Pedir al operador ajustar `BETTER_AUTH_URL` en `.env` — se ajustó, pero el error de origen
   persistió incluso después de reiniciar el servidor dos veces.
3. Diagnóstico: `.env` está fuera de mi alcance de lectura (regla de permisos del proyecto) y
   `src/lib/auth.ts` está fuera del alcance de esta tarea (restricción explícita de no tocar
   autenticación). La hipótesis más probable es una variable `BETTER_AUTH_URL` ya exportada en
   el shell del operador, que `node --env-file=.env` no sobrescribe. Se le pidió verificar con
   `env | grep BETTER_AUTH_URL` en su propia terminal.

**Consecuencia:** no se pudieron capturar evidencias visuales (antes/después) de ninguna pantalla
autenticada, ni verificar en navegador real: responsividad en las resoluciones del brief,
contraste medido, estados de foco renderizados, overflow real, ni probar el nuevo menú de
acciones de Administración de usuarios o el cierre con Escape de los modales.

## Lo que SÍ se verificó para cada cambio (sin navegador)

| Cambio | Verificación realizada |
|---|---|
| Fix de color de avatar (H1) | Lectura de `styles.ejs`: `--primary` difiere entre temas; el token reemplaza correctamente el literal en los 5 archivos (grep confirma 0 ocurrencias restantes de `#7346CC` en vistas, fuera de `pwa.ejs` que es intencional) |
| Escape + foco en modales (H2) | Lectura de código: el `MutationObserver` cubre `document.body` con `subtree:true`, por lo que también alcanza el modal de confirmación creado dinámicamente (`aiacademyConfirmModal`). Lint/typecheck/test en verde |
| Menú de acciones en Usuarios (H3, H4) | Lectura de `src/routes/admin.ts`: las condiciones de visibilidad de cada acción en la vista nueva coinciden exactamente con las guardas del servidor (`id !== req.user.id` en las 3 rutas que lo requieren). Ningún `<form action="...">` cambió |
| Toasts con `aria-live` (H5) | Lectura de código; atributo estándar, sin lógica adicional |

## Resoluciones a probar (del brief) — estado

Ninguna de las 11 resoluciones listadas en el brief (320×568 hasta 2560×1440) pudo probarse en
navegador por el bloqueo de login. **No se declara ninguna como "aprobada"** — sería una
afirmación no verificada.

## Errores pendientes / no verificados

- Responsividad real en ninguna resolución.
- Contraste de color medido (los tokens existentes no se tocaron, así que el contraste no
  debería haber cambiado, pero no se midió).
- Navegación por teclado end-to-end (el código del fix de foco se revisó línea por línea, no se
  probó con un teclado real).
- Comportamiento de n8n y sus contenedores Docker: no se tocaron en ningún momento (no eran
  parte de esta tarea).

## No se ejecutaron operaciones destructivas

No se borró ni modificó ningún dato real. La única escritura en base de datos fue el reset de
contraseña del usuario semilla `admin@aiacademy.local` en la base de **desarrollo local**
(Postgres en Docker, puerto 5433, volumen local), usando el mecanismo propio de la app. No se
tocó ninguna base de datos de producción ni del VPS.
