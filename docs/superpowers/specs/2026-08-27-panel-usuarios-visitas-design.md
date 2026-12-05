# Panel de usuarios (roles dueño/editor) + Visitas — cdmc-web

**Fecha:** 27-ago-2026 · **Repo de implementación:** `Sardi/liniersWebs/cdmc-web` (este spec vive en
`CarnesDeMiCampo` por convención del proyecto — ver `2026-08-18-orden-catalogo-por-popularidad-design.md`).

## Contexto y problema

Franco pidió un usuario "dueño" que desde un solo login pueda: (1) ver las visitas del sitio y
(2) crear/borrar usuarios y resetearles la contraseña. Hoy son dos sistemas separados:

- `panel.sbflows.com` (repo `sbflows`) ya tiene un cliente `carnesdemicampo` con acceso de solo
  lectura a Umami (sección "Visitas"), aislado por rol `cliente` + tabla `usuario_sitios`.
- `cdmc.sbflows.com/admin` (repo `cdmc-web`, better-auth) tiene ABM de productos/cortes/ofertas
  pero **un solo usuario de prueba**, sin gestión de usuarios ni concepto de rol —
  `requireAdmin()` hoy es literalmente "¿hay sesión?".

## Decisión: un solo login, dentro de cdmc-web

En vez de conectar los dos sistemas de auth (Express+JWT propio de sbflows vs. better-auth de
cdmc-web — stacks distintos, sin nada en común), se **replica dentro de cdmc-web** el acceso de
solo lectura a Umami que ya funciona en sbflows. Motivo: mismo resultado para el usuario final
(un solo login), muchísimo menos trabajo, y el riesgo queda contenido a este proyecto — no se
toca el panel de la agencia, que también maneja facturación y otros clientes (bonanno, liniers).

Alternativas descartadas:
- **SSO real entre sbflows y cdmc-web:** mucho más trabajo (dos stacks de auth sin nada en
  común), mayor superficie de riesgo sobre un sistema compartido con otros clientes.
- **Dos logins separados:** descartado explícitamente por Franco — quiere un solo login.

**Fuera de alcance de este spec** (decisión de la agencia, no de este proyecto): qué hacer con el
login `carnesdemicampo` en `panel.sbflows.com` una vez que `/admin/visitas` esté andando en
cdmc-web (probablemente queda redundante).

## 1. Roles y modelo de datos

- Se activa el plugin oficial `admin` de better-auth (ya viene empaquetado con la librería, no
  es una dependencia nueva) en `src/lib/auth.ts`.
- El plugin agrega a la tabla `user`: `role` (usamos dos valores propios: `"dueño"` / `"editor"`,
  default `"editor"`) + campos de ban (`banned`, `banReason`, `banExpires`) que trae el plugin —
  no se usan en este spec, pero forman parte del schema del plugin.
- Migración de Drizzle nueva sobre `cdmc-db` (DDL en producción → la corre Franco con `!`, mismo
  patrón que migraciones anteriores 0007/0009/etc.). El usuario `admin@cdmc.test` existente pasa
  a `role = 'dueño'` como parte de la misma migración/script de aplicación.
- `src/lib/auth-guard.ts`: `requireAdmin()` se reemplaza por:
  - `requireSesion()` — cualquier usuario logueado (dueño o editor). Se usa donde hoy usa
    `requireAdmin()` para Productos/Cortes/Ofertas: **sin cambio de acceso** ahí.
  - `requireDueño()` — exige `session.user.role === "dueño"`, si no `redirect`/403. Se usa en las
    dos rutas nuevas.
- Guard adicional: un `dueño` no puede borrarse ni cambiarse el rol a sí mismo a `editor` (evita
  quedar sin ningún dueño activo).

## 2. `/admin/usuarios` (solo `dueño`)

- **Lista:** email, nombre, rol, fecha de alta. Sin paginación (equipo chico, no hace falta).
- **Crear usuario:** formulario con email + nombre + rol. La contraseña **se genera sola**
  (`crypto.randomBytes`, 20+ caracteres, alfabeto seguro para no repetir el problema de
  contraseñas con caracteres raros que ya pasó con Postgres — ver biblia de Sardi) y se muestra
  **una sola vez** en pantalla con botón de copiar. El dueño se la pasa al empleado por fuera
  (WhatsApp, etc.). Nunca se loguea ni se guarda en texto plano en ningún lado más que la
  pantalla de esa sesión.
- **Resetear contraseña:** mismo mecanismo por fila de la lista — genera una nueva al azar, se
  muestra una vez, invalida la anterior.
- **Borrar usuario:** revoca también sus sesiones activas (usando la API del plugin admin).
- **Explícitamente fuera de alcance:** envío de mails (no hay infraestructura de email en el
  proyecto; no se suma como dependencia nueva sin certeza, según regla del CLAUDE.md del
  proyecto). Si más adelante se quiere que cada usuario resetee su propia contraseña por mail, es
  un spec aparte.

## 3. `/admin/visitas` (solo `dueño`)

- Un solo dashboard, sin selector de sitio (a diferencia de sbflows, acá es un solo sitio: cdmc).
- Métricas: pageviews/visitantes/rebote (con comparación al período anterior), serie temporal,
  páginas más vistas, referrers, dispositivo/navegador, y los eventos custom ya instrumentados en
  el sitio público (`wsp_click`, `pedido_enviado`, `contacto_enviado`, `tel_click`, `maps_click`).
- Implementación: se porta `umami.js` (login con usuario/contraseña de Umami + cache de token +
  reintento en 401) y las partes necesarias de `analytics.js` de `sbflows` a
  `src/lib/umami.ts` de cdmc-web, simplificado a un solo sitio (sin `sitios_cliente`/
  `usuario_sitios`, innecesarias acá).
- Credenciales: **mismas** `UMAMI_URL`/`UMAMI_USER`/`UMAMI_PASSWORD` que ya usa sbflows (la
  cuenta de Umami ya es de solo lectura, compartible sin riesgo) + `UMAMI_WEBSITE_ID` (el id del
  sitio de cdmc, ya conocido de la tabla `sitios_cliente` de sbflows). Las 4 son server-side
  puro — nunca `NEXT_PUBLIC_*` — así que no caen en el bug de build-time ya documentado en
  `PENDIENTES.md` para `NEXT_PUBLIC_ENV`.
- Si Umami no responde, la sección lo informa en vez de romper el resto del panel (mismo criterio
  fail-open que ya usa sbflows para "visitantes en vivo").

## 4. Seguridad

- Rate limit y `trustedProxies` de better-auth: ya activos, sin cambios.
- Contraseñas generadas: nunca se loguean ni persisten en texto plano fuera del hash que guarda
  better-auth.
- `ALLOW_SIGNUP` sigue cerrado — no se abre autoregistro nuevo.
- Cumple los puntos 8-12 de la línea base de seguridad de la biblia de Sardi (login con guard,
  cookies de sesión ya gestionadas por better-auth, sin usuarios de prueba nuevos en producción
  más allá de la migración del admin existente a `dueño`).

## 5. Testing (TDD)

Antes de UI, tests para lo que tiene lógica real:
- Generador de contraseñas (largo ≥20, alfabeto sin ambigüedades).
- Guards `requireSesion`/`requireDueño` (ambos roles + caso sin sesión).
- Cliente de Umami portado (cache de token, reintento en 401) — con `fetch` mockeado, mismo
  patrón que ya prueba comportamiento real sin pegarle a Umami de verdad.

## 6. Deploy

- Migración DDL (`role` en `user`) → Franco la corre con `!` en el VPS, igual que las anteriores.
- Env vars nuevas (`UMAMI_URL`/`USER`/`PASSWORD`/`WEBSITE_ID`) se agregan al `.env` de producción
  del VPS (no son `NEXT_PUBLIC_*`, no requieren build arg).
- Resto del código: deploy normal (`git pull` + `docker compose build` + `up`), sin DDL.
