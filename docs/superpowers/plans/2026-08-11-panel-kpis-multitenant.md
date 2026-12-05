# Plan B — KPIs por cliente en panel.sbflows.com

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Requiere el plan A ejecutado** (`2026-08-11-analytics-umami-medicion.md`): sin Umami midiendo y sin los website IDs, este plan no tiene de dónde leer.

**Goal:** Que `panel.sbflows.com` muestre las métricas de cada sitio de cliente con marca propia, leyéndolas de la API de Umami — y que un cliente pueda entrar a ver **solo el suyo**, sin llegar nunca a los datos financieros de la agencia.

**Architecture:** El backend suma un cliente de la API de Umami (login con usuario/contraseña porque el open source **no tiene API keys**, con el token cacheado en memoria) y una tabla local `sitios_cliente` que mapea cliente → website ID. La autorización pasa a **default-deny**: `requireAuth` deja de significar "logueado" y empieza a significar "logueado y admin", así que los ~35 endpoints existentes quedan cerrados a clientes **sin tocarlos uno por uno**. Las dos rutas nuevas de analytics usan un guard aparte que valida acceso por sitio.

**Tech Stack:** Node 22 + Express 4 · Postgres 17 (SQL a mano, sin ORM) · `fetch` nativo · React 18 + Vite + Recharts · `node:test` para los tests (viene con Node 22, cero dependencias nuevas).

---

## ✅ TAREAS 1 A 5 EJECUTADAS — 11-ago-2026, rama `feat/kpis-clientes`

**El blindaje está hecho y verificado. Falta desplegarlo** (ver el final de este bloque).

| Commit | Qué |
|---|---|
| `0716790` | `permisos.js` + 12 tests. El backend **no tenía ningún test**: ahora `npm test` existe. |
| `b4b1a13` | `016_sitios_cliente.sql` — los 3 sitios con sus website IDs reales. |
| `e8fe4e3` | `017_roles.sql` — `users.rol` + CHECK + `usuario_sitios`. |
| `6d934b5` | `auth.js` default-deny + `api.js`. **La tarea crítica.** |
| `312cd4c` | `seed-users.js` con rol y sitios, en transacción. |

**La matriz de aislamiento pasó completa: 22 requests.** Un cliente recibe **403 en los 15 endpoints
financieros** probados y 200 solo en `/api/me`; un admin recibe 200 en todos. Los usuarios de prueba se
crearon y se borraron en la base local; `franco` quedó intacto con `rol = admin`.

### Lo que la ejecución le corrigió al plan

1. **Faltaba un guard.** `/api/me` estaba bajo `requireAuth`, así que un cliente no podía ni preguntar
   quién es → el modo cliente de la Task 9 era **imposible** sin volver a tocar auth. Se agregó
   `requireSesion` para `/me` y `/logout-todo`, y `/me` ahora devuelve el `rol`. Detalle en la Task 4.
2. **`requireCliente` tenía un bug de doble respuesta** — habría tirado *"Cannot set headers after they
   are sent"*. Corregido a la forma de callback. Detalle en la Task 4.
3. **El paso de verificación pedía la contraseña real de Franco** por `read -rsp`. Se reemplazó por dos
   usuarios de prueba locales. Detalle en las Tasks 4 y 5.
4. **Nombres de endpoints inventados**: no existe `GET /api/facturas` (es POST) y los proyectos están en
   `/api/projects`, no `/api/proyectos`. La matriz usa los reales.
5. **El seed generaba una contraseña al azar y no la guardaba**, con lo cual el paso siguiente no tenía
   con qué loguearse.
6. **La ciudad de Umami no sirve en Argentina** → prohibido mostrarla. Ver la nota en *Hechos verificados*.
7. Eran **12 tests, no 13** (`node --test` cuenta los `describe` como suites aparte).

### Verificado, además

- **El orden de deploy es seguro**: `server.js` hace `await migrate()` **antes** de escuchar, así que
  cuando el guard nuevo atienda el primer request la columna `rol` ya existe. No hay ventana en la que
  los dueños se queden afuera de su propio panel.
- **`seed-users.js` pisa contraseña y rol** de un usuario que ya exista (`ON CONFLICT DO UPDATE`).
  Correrlo sin el argumento de rol sobre un cliente lo **convertiría en admin**. Hay un comentario en el
  archivo; tenerlo presente al crear el usuario real del cliente.
- El barrido de rutas da **38 endpoints, 3 sin guard**: `/login`, `/logout` y `/health`. Correcto.

### 📊 Ampliación pedida el 11-ago: mostrar TODO lo que Umami tiene

El alcance original mostraba 4 tiles + serie + 3 listas. Franco lo revisó y lo marcó como corto —
con razón. **Lo que faltaba no era una decisión de diseño, era alcance no cuestionado**, y el caso más
flaco era el **desglose de eventos**: el dato ya viajaba hasta la pantalla y se descartaba, mostrando
solo el total de leads.

Se sumó: desglose de eventos con nombres en castellano, tiempo promedio en el sitio (`totaltime/visits`,
que Umami mandaba y se tiraba), navegador, sistema operativo, país, idioma, resolución, títulos de página
y el detalle de sesiones individuales (`/sessions`, que estaba sin usar).

**Lo único que sigue deliberadamente afuera es ciudad y provincia** (CGNAT, ver arriba). Vale también
para la tabla de sesiones, aunque la respuesta las traiga.

**Eventos instrumentados en los 3 sitios** (para el mapa de nombres legibles del front — si se agrega uno
nuevo allá, se agrega acá): `wsp_click`, `pedido_enviado`, `contacto_enviado`, `lote_consulta`,
`unidad_consulta`, `pedido_agregar`, `maps_click`, `tel_click`, `mail_click`, `carta_ver`,
`page_navigation`. Los **5 primeros cuentan como lead**.

> **Ojo con la expectativa:** que la pantalla se vea pobre hoy tiene **dos causas distintas** y solo una
> era de código. La otra es que hay **1 visita** en cdmc y 1 en liniers, y **cero eventos**. Ninguna
> cantidad de métricas arregla la falta de datos.

### ⏸ Lo que NO se hizo, a propósito

**No se desplegó a producción.** Hoy no hay ningún usuario cliente, así que el blindaje no cambia nada
funcionalmente, y desplegar un cambio de autorización sin necesidad inmediata es riesgo sin beneficio.
La rama queda lista para salir junto con el resto, en la Task 10. **Decisión de Franco** si prefiere
adelantarlo para validarlo temprano en producción.

**Las tareas 6 a 10 siguen pendientes** y conviene esperar a tener ~una semana de tráfico real: sin
datos no se puede verificar que los números que muestre el panel sean correctos.

---

## ⚠️ Lo que hace peligroso este plan, y cómo se neutraliza

**`panel.sbflows.com` es el panel financiero de la agencia.** Sus tablas son `invoices` (facturas emitidas), `expenses` (gastos), `projects` (cotizado y cobrado por proyecto), `payment_milestones`, `fees`, `subscriptions`. Hoy tiene **2 usuarios (Franco y Toto) y cero concepto de rol**: `users` no tiene columna de rol y `req.user` solo lleva `{ sub, username, jti }`. Todos ven todo.

Meter un login de cliente ahí sin más es exponer la facturación de la agencia a un tercero.

**Por eso la autorización se invierte antes de crear el primer usuario cliente:**

1. `requireAuth` pasa a exigir `rol = 'admin'`. Los ~35 endpoints que ya lo usan quedan cerrados **sin editarlos** — no hay riesgo de olvidarse uno.
2. Las rutas de analytics usan `requireCliente`, un guard nuevo que valida acceso al sitio pedido.
3. El primer usuario cliente **no se crea** hasta que la Task 5 verifique en vivo que un cliente recibe `403` en `/api/kpis`, `/api/facturas` y `/api/gastos`.

**El orden de las tareas no es negociable por eso**: primero los permisos y su verificación, después el usuario del cliente.

---

## Hechos verificados (11-ago-2026)

| Hecho | Consecuencia para el diseño |
|---|---|
| **No hay API keys en el Umami open source** | El panel guarda usuario+contraseña de un usuario de Umami y hace `POST /api/auth/login` para el Bearer. |
| **La cuenta del panel es de SOLO LECTURA** (11-ago) | `panel-sbflows`: rol global `view-only` + `team-view-only` en el team *Clientes*. Lee los 3 sitios; **no puede crear, borrar, renombrar ni tocar usuarios**. Ver el bloque de abajo. |

### 🔑 Cómo quedó el acceso del panel a Umami (verificado a fuerza de probarlo)

Umami **no tiene "admin de un solo sitio"**: el rol `admin` es global y puede borrar cualquier cosa. Para
que la cuenta del panel solo lea, hay **una sola** combinación que funciona, y se llegó a ella probando:

| Intento | Resultado |
|---|---|
| Rol global `view-only` o `user`, sin team | Ve **0 sitios**, 401 en las métricas. |
| En el team, pero los sitios **conservan `user_id`** | Lista los sitios por `/api/teams/:id/websites`, pero **401 en `/stats`**. |
| **En el team + sitios con `user_id = NULL`** | ✅ **200** en stats/pageviews/metrics de los 3. |

**Lo aplicado:** los 3 websites pasaron a `user_id = NULL` + `team_id` del team *Clientes*; la cuenta es
`view-only` global + `team-view-only`.

> **🔴 La trampa que costó, y hay que recordar.** *"Franco los sigue viendo por ser admin global"* era
> **falso**. Apenas se aplicó, reportó: *"No veo los sitios, tampoco veo los equipos"*. Ser admin da
> permiso, pero **la UI muestra lo tuyo y lo de tus teams**: al sacarles el `user_id` y meterlos en un
> team del que él no era miembro, los sitios desaparecieron de su pantalla. Los datos nunca se tocaron.
> **Arreglo:** meter al admin en el team como `team-owner`.
> ```sql
> INSERT INTO team_user (team_user_id, team_id, user_id, role)
> SELECT gen_random_uuid(), '<team>', user_id, 'team-owner' FROM "user" WHERE username='admin';
> ```
> **Regla para la próxima:** mover websites a un team **incluye** agregar a los humanos que los miran.
> Y verificarlo con los ojos del dueño, no razonando sobre la tabla de permisos.

**Probado que NO puede hacer daño:** crear sitio `401` · borrar cdmc `401` · renombrar `401` · crear
usuario `400` · borrar el team `401`.

**⚠ Ojo con el rol global `user`:** ese **sí puede crear sitios** (probado: devolvió 200 y creó uno, que
se borró). Por eso la cuenta va en `view-only`, no en `user`.

**Revertir todo esto** (si alguna vez hace falta):
```sql
UPDATE website SET user_id = '41e2b680-648e-4b09-bcd7-3e2b10c06264', team_id = NULL;
DELETE FROM team_user WHERE team_id = '11111111-1111-1111-1111-111111111111';
DELETE FROM team WHERE team_id = '11111111-1111-1111-1111-111111111111';
DELETE FROM "user" WHERE username = 'panel-sbflows';
```
| El token de Umami lleva `pwd: hash(user.password)` | **Si se cambia esa contraseña en Umami, el panel deja de leer** hasta que se actualice el `.env`. Va documentado en el README. |
| `projects` es un espejo volátil de Notion | `snapshot.js:28` hace `DELETE FROM … WHERE NOT (notion_id = ANY($1))` en cada sync: **prohibido colgarle una FK**. `sitios_cliente` es tabla local, como `users`/`sessions`/`fx_rates`. |
| Las migraciones corren **todas** en cada arranque | Tienen que ser idempotentes (`IF NOT EXISTS`). No hay tabla de control de versiones. |
| Ya existe `/api/kpis` (financiero, `getKpis()`) | Las rutas nuevas van bajo **`/api/analytics/*`** para no colisionar ni confundir. |
| El front no tiene router ni state manager | Agregar una sección son **6 ediciones manuales**; el detalle exacto está en la Task 8. |
| Endpoints de métricas de Umami | `/stats`, `/pageviews`, `/metrics?type=…`, `/events/series`. Rango: `startAt`+`endAt` en **epoch milisegundos**. |
| **La ciudad que reporta Umami no es confiable en Argentina** | **Prohibido mostrar ciudad en el panel.** País sí. Ver la nota de abajo. |

### ⛔ Nada de ciudad en los KPIs (verificado el 11-ago-2026)

Umami geolocaliza con una **GeoLite2-City de MaxMind** que viene dentro de la imagen (66 MB, fechada
24-jun-2026). Una visita hecha **desde Mendoza** quedó registrada como `AR / AR-C / Buenos Aires`.
No es un error de configuración: los ISP argentinos salen por **CGNAT** —muchos clientes detrás de
pocas IP públicas—, así que MaxMind mapea la IP al centroide del bloque del proveedor, que para casi
todos es CABA. Actualizar la base **no lo arregla**: el problema es el CGNAT.

Consecuencia de diseño: **el país se puede mostrar, la ciudad no.** Y pega justo donde más importa —
cdmc tiene sucursales en Mendoza, y "tus visitas vienen de Buenos Aires" es exactamente el número que
un cliente miraría para decidir algo. Un número lindo y falso es peor que no tenerlo.

---

## File Structure

### Backend — `/home/karim/Documentos/Sardi/sbflows/backend/`
| Archivo | Responsabilidad |
|---|---|
| Create `src/permisos.js` | **Decisiones de autorización, puras.** Único lugar donde se decide quién ve qué |
| Create `src/__tests__/permisos.test.js` | Tests con `node:test` |
| Create `migrations/016_sitios_cliente.sql` | Tabla local sitio↔website ID + semilla de los 3 |
| Create `migrations/017_roles.sql` | `users.rol` + `usuario_sitios` |
| Create `src/umami.js` | Cliente HTTP: login, token cacheado, GETs crudos |
| Create `src/analytics.js` | Normaliza las respuestas de Umami a los KPIs del panel |
| Create `src/__tests__/analytics.test.js` | Tests del normalizador y del cálculo de leads |
| Modify `src/auth.js` | `requireAuth` → admin; nuevo `requireCliente` |
| Modify `src/routes/api.js` | 3 rutas nuevas bajo `/api/analytics` |
| Modify `src/config.js` | `umami{}` + `umamiHabilitado()` |
| Modify `src/scripts/seed-users.js` | Alta de usuario con rol y sitios |

### Frontend — `/home/karim/Documentos/Sardi/sbflows/frontend/src/`
| Archivo | Responsabilidad |
|---|---|
| Create `components/Analytics.jsx` | La sección: selector de sitio + rango + tiles + gráfico + tablas |
| Modify `api.js` | 2 métodos nuevos |
| Modify `App.jsx` | Import, `RUTAS`, `PATHS`, rama del ternario, **y el modo cliente** |
| Modify `components/Nav.jsx` | Entrada en `SECCIONES` + path SVG en `ICONS` |
| Modify `tutoriales.js` | Ayuda contextual |
| Modify `styles.css` | Clases propias al final |

### Infra
| Archivo | Responsabilidad |
|---|---|
| Modify `docker-compose.yml` | Pasar las 3 vars nuevas al container |
| Modify `.env.example` | Los nombres, sin valores |

---

## Task 1: Módulo de permisos (puro, con tests)

**Files:**
- Create: `backend/src/permisos.js`
- Test: `backend/src/__tests__/permisos.test.js`

Toda decisión de autorización vive acá para que sea testeable sin HTTP y auditable de un vistazo.

- [ ] **Step 1: Escribir el test que falla**

```js
import { test, describe } from "node:test";
import assert from "node:assert/strict";
import { esAdmin, puedeVerSitio, ROLES } from "../permisos.js";

describe("esAdmin", () => {
  test("admin es admin", () => assert.equal(esAdmin({ rol: "admin" }), true));
  test("cliente no es admin", () => assert.equal(esAdmin({ rol: "cliente" }), false));
  test("sin usuario no es admin", () => assert.equal(esAdmin(undefined), false));
  test("sin rol NO es admin (default-deny)", () => assert.equal(esAdmin({}), false));
  test("un rol desconocido no es admin", () => assert.equal(esAdmin({ rol: "otro" }), false));
});

describe("puedeVerSitio", () => {
  test("el admin ve cualquier sitio", () => {
    assert.equal(puedeVerSitio({ rol: "admin" }, "cdmc", []), true);
  });
  test("el cliente ve el sitio que tiene asignado", () => {
    assert.equal(puedeVerSitio({ rol: "cliente" }, "cdmc", ["cdmc"]), true);
  });
  test("el cliente NO ve un sitio ajeno", () => {
    assert.equal(puedeVerSitio({ rol: "cliente" }, "liniers", ["cdmc"]), false);
  });
  test("cliente sin sitios asignados no ve nada", () => {
    assert.equal(puedeVerSitio({ rol: "cliente" }, "cdmc", []), false);
  });
  test("sin usuario no ve nada", () => {
    assert.equal(puedeVerSitio(undefined, "cdmc", ["cdmc"]), false);
  });
  test("sin slug no ve nada", () => {
    assert.equal(puedeVerSitio({ rol: "cliente" }, undefined, ["cdmc"]), false);
  });
});

describe("ROLES", () => {
  test("solo existen admin y cliente", () => {
    assert.deepEqual(Object.values(ROLES).sort(), ["admin", "cliente"]);
  });
});
```

- [ ] **Step 2: Correr el test y ver que falla**

Run: `cd ~/Documentos/Sardi/sbflows/backend && node --test src/__tests__/`
Expected: FAIL — `Cannot find module '../permisos.js'`.

- [ ] **Step 3: Escribir el módulo**

```js
// Único lugar donde se decide quién ve qué. Todo default-deny: si falta el dato,
// la respuesta es NO.
//
// Por qué importa: este panel tiene la facturación de la agencia (invoices, expenses,
// projects). Un cliente logueado NUNCA puede llegar ahí.

export const ROLES = { admin: "admin", cliente: "cliente" };

export function esAdmin(user) {
  return user?.rol === ROLES.admin;
}

// slugsPermitidos: los sitios asignados al usuario (de usuario_sitios).
export function puedeVerSitio(user, slug, slugsPermitidos) {
  if (!user || !slug) return false;
  if (esAdmin(user)) return true;
  if (user.rol !== ROLES.cliente) return false;
  return Array.isArray(slugsPermitidos) && slugsPermitidos.includes(slug);
}
```

- [ ] **Step 4: Correr el test y ver que pasa**

Run: `cd ~/Documentos/Sardi/sbflows/backend && node --test src/__tests__/`
Expected: PASS, 12 tests (`node --test` cuenta los 3 `describe` como *suites*, aparte de los tests).

- [ ] **Step 5: Cablear `node --test` a npm**

En `backend/package.json`, dentro de `scripts`:

```json
    "test": "node --test src/__tests__/"
```

Run: `cd ~/Documentos/Sardi/sbflows/backend && npm test`
Expected: PASS, 12 tests (`node --test` cuenta los 3 `describe` como *suites*, aparte de los tests).

- [ ] **Step 6: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add backend/src/permisos.js backend/src/__tests__/permisos.test.js backend/package.json
git commit -m "feat(permisos): autorizacion default-deny testeable"
```

---

## Task 2: Migración de `sitios_cliente`

**Files:**
- Create: `backend/migrations/016_sitios_cliente.sql`

- [ ] **Step 1: Escribir la migración**

Tabla **local**, no sincronizada. Nada de FK a `projects`: el sync de Notion borra sus filas.

```sql
-- Sitios de clientes medidos con Umami. Tabla LOCAL (como users/sessions/fx_rates):
-- NO la toca snapshot.js. Prohibido ponerle FK a projects: ese espejo de Notion
-- se borra y reescribe en cada sync (snapshot.js:28).
CREATE TABLE IF NOT EXISTS sitios_cliente (
  id                SERIAL PRIMARY KEY,
  slug              TEXT UNIQUE NOT NULL,
  nombre            TEXT NOT NULL,
  cliente           TEXT NOT NULL,
  url               TEXT NOT NULL,
  umami_website_id  TEXT NOT NULL,
  activo            BOOLEAN NOT NULL DEFAULT TRUE,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Semilla de los 3 sitios. Los website IDs salen del README de umami-infra
-- (Task 5 del plan A). Son públicos: viajan en el HTML de cada sitio.
INSERT INTO sitios_cliente (slug, nombre, cliente, url, umami_website_id) VALUES
  ('cdmc',      'Carnes de Mi Campo',   'Carnes de mi Campo', 'https://cdmc.sbflows.com',      '<WEBSITE ID cdmc>'),
  ('liniers',   'Liniers Green Market', 'Liniers Market',     'https://liniers.sbflows.com',   '<WEBSITE ID liniers>'),
  ('terrandes', 'Terrandes',            'Terrandes',          'https://terrandes.sbflows.com', '<WEBSITE ID terrandes>')
ON CONFLICT (slug) DO NOTHING;
```

Reemplazar los 3 `<WEBSITE ID …>` por los UUID reales antes de correrla.

- [ ] **Step 2: Aplicarla en local y verificar**

```bash
cd ~/Documentos/Sardi/sbflows/backend && npm run migrate
psql "$DATABASE_URL" -c "SELECT slug, cliente, umami_website_id FROM sitios_cliente ORDER BY slug;"
```
Expected: 3 filas, con UUID reales (no el placeholder).

- [ ] **Step 3: Verificar que es idempotente**

Run: `cd ~/Documentos/Sardi/sbflows/backend && npm run migrate && psql "$DATABASE_URL" -c "SELECT count(*) FROM sitios_cliente;"`
Expected: `3`. Las migraciones corren todas en cada arranque: si no fuera idempotente, el segundo boot fallaría.

- [ ] **Step 4: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add backend/migrations/016_sitios_cliente.sql
git commit -m "feat(db): tabla local sitios_cliente con los 3 sitios"
```

---

## Task 3: Migración de roles y acceso por sitio

**Files:**
- Create: `backend/migrations/017_roles.sql`

- [ ] **Step 1: Escribir la migración**

El `DEFAULT 'admin'` es a propósito: los 2 usuarios que ya existen son Franco y Toto, y tienen que seguir viendo todo.

```sql
-- Roles. Los 2 usuarios existentes (Franco y Toto) quedan admin por el DEFAULT:
-- sin esto, el cambio de requireAuth los dejaria afuera de su propio panel.
ALTER TABLE users ADD COLUMN IF NOT EXISTS rol TEXT NOT NULL DEFAULT 'admin';

-- Cinturón a nivel base: la app no puede escribir un rol que no exista.
DO $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_constraint WHERE conname = 'users_rol_valido') THEN
    ALTER TABLE users ADD CONSTRAINT users_rol_valido CHECK (rol IN ('admin', 'cliente'));
  END IF;
END $$;

-- Qué sitios ve cada usuario cliente. Un admin no necesita filas acá.
CREATE TABLE IF NOT EXISTS usuario_sitios (
  user_id  INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  sitio_id INTEGER NOT NULL REFERENCES sitios_cliente(id) ON DELETE CASCADE,
  PRIMARY KEY (user_id, sitio_id)
);
```

- [ ] **Step 2: Aplicar y verificar que los usuarios existentes quedaron admin**

```bash
cd ~/Documentos/Sardi/sbflows/backend && npm run migrate
psql "$DATABASE_URL" -c "SELECT username, rol FROM users ORDER BY id;"
```
Expected: los usuarios existentes con `rol = admin`. **Si alguno quedó en otro valor, parar**: al cambiar `requireAuth` se quedan sin panel.

- [ ] **Step 3: Verificar que el CHECK rechaza un rol inventado**

Run: `psql "$DATABASE_URL" -c "UPDATE users SET rol='root' WHERE id=1;"`
Expected: error `new row for relation "users" violates check constraint "users_rol_valido"`.

- [ ] **Step 4: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add backend/migrations/017_roles.sql
git commit -m "feat(db): rol de usuario y acceso por sitio"
```

---

## Task 4: Invertir la autorización a default-deny

**Files:**
- Modify: `backend/src/auth.js:57` (`requireAuth`)
- Modify: `backend/src/auth.js` (agregar `requireCliente`)

Esta es la tarea crítica. Cuando termine, **los ~35 endpoints existentes quedan cerrados a clientes sin haberlos tocado**.

- [ ] **Step 1: Leer `auth.js` completo antes de editar**

Run: `cd ~/Documentos/Sardi/sbflows/backend && cat src/auth.js`

Hay que ver cómo se arma `req.user` (hoy `{ sub, username, jti }`, sin `rol`) y cómo `requireAuth` valida el `jti` contra `sessions`.

- [ ] **Step 2: Que el guard cargue el rol desde la base, no desde el token**

El rol **no** puede salir del JWT: un token emitido antes de un cambio de rol seguiría diciendo el rol viejo por 30 días. Se lee de `users` en cada request, en el mismo lugar donde ya se valida el `jti`.

En `requireAuth`, la consulta que hoy valida la sesión pasa a traer también el rol:

```js
  const { rows } = await query(
    `SELECT s.user_id, u.username, u.rol
       FROM sessions s
       JOIN users u ON u.id = s.user_id
      WHERE s.jti = $1 AND s.expires_at > now()`,
    [payload.jti],
  );
  if (!rows.length) return res.status(401).json({ error: "sesion invalida" });
  req.user = { sub: rows[0].user_id, username: rows[0].username, rol: rows[0].rol, jti: payload.jti };
```

Ajustar los nombres de columna a lo que tenga el archivo real (`sessions.jti`, `sessions.user_id`, `sessions.expires_at` según `migrations/015_sesiones.sql:5`).

- [ ] **Step 3: `requireAuth` ahora exige admin**

Al final de `requireAuth`, después de armar `req.user` y antes del `next()`:

```js
  // DEFAULT-DENY. requireAuth ya no significa "logueado" sino "logueado Y admin".
  // Los ~35 endpoints que lo usan sirven datos financieros de la agencia
  // (invoices, expenses, projects): un cliente no puede llegar a ninguno.
  // Las rutas de analytics usan requireCliente, que es el único camino de un cliente.
  if (!esAdmin(req.user)) return res.status(403).json({ error: "sin permiso" });
  next();
```

con el import arriba:

```js
import { esAdmin, puedeVerSitio } from "./permisos.js";
```

- [ ] **Step 4: Agregar `requireCliente`**

```js
// Guard de las rutas de analytics: admin ve cualquier sitio, cliente solo los suyos.
// El slug viaja en req.params.slug.
export async function requireCliente(req, res, next) {
  try {
    await new Promise((resolve, reject) => {
      autenticar(req, res, (err) => (err ? reject(err) : resolve()));
    });
  } catch {
    return res.status(401).json({ error: "sesion invalida" });
  }
  if (!req.user) return res.status(401).json({ error: "sesion invalida" });

  const slug = req.params.slug;
  const { rows } = await query(
    `SELECT sc.slug FROM usuario_sitios us
       JOIN sitios_cliente sc ON sc.id = us.sitio_id
      WHERE us.user_id = $1`,
    [req.user.sub],
  );
  const permitidos = rows.map((r) => r.slug);
  if (!puedeVerSitio(req.user, slug, permitidos)) {
    return res.status(403).json({ error: "sin permiso" });
  }
  req.sitiosPermitidos = permitidos;
  next();
}
```

**Esto obliga a refactorizar `requireAuth`**: hoy hace autenticación *y* autorización en una función. Separarlo en `autenticar(req, res, next)` (verifica firma + `jti` + arma `req.user`, sin decidir nada) y dejar que `requireAuth` y `requireCliente` lo llamen. Hacer ese split primero y **volver a correr los tests** antes de seguir.

> **⚠ Corrección incorporada el 11-ago-2026, al ejecutar.** El código de arriba envuelve `autenticar`
> en una promesa y responde 401 en el `catch`. **Eso rompe**: cuando `autenticar` falla, ya escribió la
> respuesta, y el segundo `res.status()` tira *"Cannot set headers after they are sent"*. La forma
> correcta es pasarle el resto como callback — si falla, nunca lo llama:
> `autenticar(req, res, async () => { …decidir permisos… })`, con su propio `try/catch` adentro porque
> Express 4 no captura rechazos de un middleware async.

- [ ] **Step 4-bis: Un tercer guard para lo que un cliente SÍ necesita**

`requireAuth` = admin cierra de más: hay dos endpoints que **cualquier usuario autenticado** tiene que
poder usar, o el modo cliente de la Task 9 es imposible sin volver a tocar auth.

| Endpoint | Guard | Por qué |
|---|---|---|
| `GET /api/me` (`api.js:64`) | `requireSesion` | El front necesita saber **quién sos y con qué rol** para decidir qué dibujar. Solo devuelve tus propios datos: no hay nada de la agencia ahí. |
| `POST /api/logout-todo` (`api.js:58`) | `requireSesion` | Cerrar tus propias sesiones. Usa `req.user.sub`, así que solo toca las tuyas. |

```js
// Solo exige sesión válida, sin mirar el rol. Para /me y /logout-todo: lo que un
// usuario necesita sobre SÍ MISMO. Todo lo demás pasa por requireAuth (admin).
export function requireSesion(req, res, next) {
  autenticar(req, res, next);
}
```

Y `/me` pasa a devolver el rol, que es el dato que el front va a mirar:

```js
api.get('/me', requireSesion, (req, res) =>
  res.json({ user: { username: req.user.username, rol: req.user.rol } }))
```

**Los otros 32 endpoints con `requireAuth` no se tocan**: quedan admin-only, que es el objetivo.

- [ ] **Step 5: Verificar que el server arranca y cierra lo que tiene que cerrar**

> **⚠ Corregido el 11-ago-2026, al ejecutar.** Este paso pedía loguearse con la contraseña real de
> Franco vía `read -rsp`. **No se hace.** El `CLAUDE.md` global es explícito: un `read -s -p` es
> justamente la trampa que ya quemó dos tokens — el texto entre comillas es el *prompt*, y es facilísimo
> pegar el secreto ahí. Todo lo que se tipea queda en el transcript. La verificación con usuarios
> (admin → 200, cliente → 403) da exactamente lo mismo con **usuarios de prueba locales creados al
> vuelo**, y vive en la Task 5.

```bash
cd ~/Documentos/Sardi/sbflows/backend
npm run dev > /tmp/sbflows-dev.log 2>&1 &
sleep 6
curl -s -o /dev/null -w "health: %{http_code}\n"          http://localhost:3210/api/health
curl -s -o /dev/null -w "kpis sin cookie: %{http_code}\n" http://localhost:3210/api/kpis
curl -s -o /dev/null -w "me sin cookie: %{http_code}\n"   http://localhost:3210/api/me
kill %1
```
Expected: `health: 200`, `kpis sin cookie: 401`, `me sin cookie: 401`.

- [ ] **Step 6: Correr los tests**

Run: `cd ~/Documentos/Sardi/sbflows/backend && npm test`
Expected: los 13 tests en verde.

- [ ] **Step 7: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add backend/src/auth.js
git commit -m "feat(auth): default-deny — requireAuth exige admin, nuevo requireCliente"
```

---

## Task 5: Verificar el aislamiento ANTES de crear ningún cliente

**Files:**
- Modify: `backend/src/scripts/seed-users.js`

Esta tarea existe para no confiar en el diseño: se prueba con un usuario cliente **de prueba, en la base local**, y se borra al final.

- [ ] **Step 1: Extender `seed-users.js` para aceptar rol y sitios**

Leer primero `backend/src/scripts/seed-users.js:15` (hoy: `npm run seed:users -- user "Nombre" clave`) y sumar dos argumentos opcionales: `rol` y una lista de slugs separada por comas. Con `rol = cliente`, inserta también en `usuario_sitios` resolviendo los slugs contra `sitios_cliente`. Si un slug no existe, **fallar con error**, no insertar a medias.

- [ ] **Step 2: Crear DOS usuarios de prueba EN LOCAL**

> **⚠ Corregido el 11-ago-2026.** La versión original creaba un solo cliente con una contraseña al azar
> que **no guardaba en ningún lado** — con lo cual el paso siguiente no tenía cómo loguearse. Van dos
> usuarios (uno de cada rol), con las contraseñas en variables de shell que nunca se imprimen y se
> borran al final. El admin de prueba es lo que permite verificar el lado positivo de la matriz **sin
> tocar la contraseña real de nadie**.

```bash
cd ~/Documentos/Sardi/sbflows/backend
# Nunca se imprimen: viven en el shell y mueren en el Step 5.
PA=$(openssl rand -base64 24); PC=$(openssl rand -base64 24)
npm run seed:users -- pruebaadmin  "Prueba Admin"  "$PA" admin
npm run seed:users -- pruebacliente "Prueba Cliente" "$PC" cliente cdmc
psql "$DATABASE_URL" -c "SELECT u.username, u.rol, sc.slug FROM users u LEFT JOIN usuario_sitios us ON us.user_id=u.id LEFT JOIN sitios_cliente sc ON sc.id=us.sitio_id WHERE u.username LIKE 'prueba%' ORDER BY u.username;"
```
Expected: `pruebaadmin / admin / (null)` y `pruebacliente / cliente / cdmc`.

- [ ] **Step 3: Probar la matriz de aislamiento**

Login de cada uno guardando su cookie, y después la matriz. **La contraseña va por variable, nunca literal.**

Los nombres son los **reales** del archivo de rutas (verificados el 11-ago): no existe `GET /facturas`
—`/facturas` es POST— y los proyectos están en `/projects`, en inglés.

| Request | Como `pruebaadmin` | Como `pruebacliente` |
|---|---|---|
| `GET /api/me` | 200 | **200** (con `rol: cliente`) |
| `GET /api/kpis` | 200 | **403** |
| `GET /api/projects` | 200 | **403** |
| `GET /api/gastos` | 200 | **403** |
| `GET /api/ventas` | 200 | **403** |
| `GET /api/growth?meses=6` | 200 | **403** |
| `GET /api/analytics/sitios/cdmc` | 200 | 200 — *después de la Task 7* |
| `GET /api/analytics/sitios/liniers` | 200 | **403** — *después de la Task 7* |

Todo lo que no diga "después de la Task 7" se prueba **ahora**.

**Dos formas de fallar, y las dos frenan el plan acá:**
- **Un 200 donde dice 403** → ese endpoint no pasa por `requireAuth`. Auditar el archivo de rutas entero.
- **Un 403 donde dice 200** (columna admin) → el rol no se está leyendo bien de la base, y al desplegar
  esto **los dueños se quedan afuera de su propio panel**. Es el escenario más caro de los dos.

**El script que corrió el 11-ago** (pasó 22/22). Guardarlo y **volver a correrlo antes de crear el
usuario real del cliente**: es la única prueba de que el aislamiento sigue en pie después de la Task 7.

```bash
#!/usr/bin/env bash
# Crea dos usuarios de prueba LOCALES, verifica qué ve cada rol, y los borra.
# Las contraseñas se generan acá y nunca se imprimen.
set -uo pipefail
BACK=~/Documentos/Sardi/sbflows/backend
cd "$BACK" || exit 1
set -a; . ./.env; set +a

PA=$(openssl rand -base64 24); PC=$(openssl rand -base64 24)
npm run seed:users --silent -- pruebaadmin   "Prueba Admin"   "$PA" admin        || exit 1
npm run seed:users --silent -- pruebacliente "Prueba Cliente" "$PC" cliente cdmc || exit 1

# Sin --watch: `kill` sobre `npm run dev` deja huérfano el hijo `node --watch`.
node src/server.js > /tmp/sbflows-verif.log 2>&1 &
SRV=$!
until curl -sf -o /dev/null http://localhost:3210/api/health; do sleep 1; done

login() {
  curl -s -c "$3" -X POST http://localhost:3210/api/login -H 'Content-Type: application/json' \
    --data-binary "$(printf '{"username":"%s","password":"%s"}' "$1" "$2")" -o /dev/null -w "%{http_code}"
}
probar() {
  local code; code=$(curl -s -b "$2" -o /dev/null -w "%{http_code}" "http://localhost:3210$3")
  [ "$code" = "$4" ] && echo "  OK   $1 $3 -> $code" || echo "  FALLA $1 $3 -> $code (esperado $4)"
}

CKA=$(mktemp); CKC=$(mktemp)
echo "login admin: $(login pruebaadmin "$PA" "$CKA") · cliente: $(login pruebacliente "$PC" "$CKC")"

for r in /api/me /api/kpis /api/projects /api/gastos /api/ventas "/api/growth?meses=6"; do
  probar admin "$CKA" "$r" 200
done
probar cliente "$CKC" /api/me 200
for r in /api/kpis /api/projects /api/gastos /api/ventas "/api/growth?meses=6" /api/reintegros \
         /api/suscripciones /api/tareas /api/ideas /api/alertas /api/cotizacion /api/calendario \
         /api/recurrentes /api/reclamos /api/recordatorios; do
  probar cliente "$CKC" "$r" 403
done

kill $SRV 2>/dev/null; wait $SRV 2>/dev/null
psql "$DATABASE_URL" -q -c "DELETE FROM users WHERE username LIKE 'prueba%';"
psql "$DATABASE_URL" -t -A -F' ' -c "SELECT username, rol FROM users ORDER BY id;"
shred -u "$CKA" "$CKC" 2>/dev/null; unset PA PC
```

- [ ] **Step 4: Barrer el archivo de rutas buscando endpoints sin guard**

```bash
cd ~/Documentos/Sardi/sbflows/backend
grep -nE "^api\.(get|post|put|patch|delete)" src/routes/api.js | grep -v "requireAuth\|requireApiKey\|requireCliente"
```
Expected: **solo** `/login`, `/logout` y `/health`. Cualquier otra línea es un endpoint sin guard: cerrarlo antes de seguir.

- [ ] **Step 5: Borrar el usuario de prueba**

Línea base #10: cero usuarios de prueba, y esto es solo local, pero igual se limpia.

```bash
psql "$DATABASE_URL" -c "DELETE FROM users WHERE username='pruebacliente';"
psql "$DATABASE_URL" -c "SELECT count(*) FROM users WHERE username='pruebacliente';"
```
Expected: `0` (el `ON DELETE CASCADE` se lleva sus filas de `usuario_sitios` y `sessions`).

- [ ] **Step 6: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add backend/src/scripts/seed-users.js
git commit -m "feat(seed): alta de usuario con rol y sitios asignados"
```

---

## Task 6: Cliente de la API de Umami

**Files:**
- Modify: `backend/src/config.js`
- Create: `backend/src/umami.js`

- [ ] **Step 1: Registrar la forma REAL de las respuestas antes de escribir el normalizador**

No asumir la forma del JSON. Franco corre esto en su terminal con `!` y se pega la salida al plan:

```bash
read -rsp "usuario umami: " U && echo && read -rsp "clave umami: " P && echo && \
TOKEN=$(curl -s -X POST https://stats.sbflows.com/api/auth/login \
  -H 'Content-Type: application/json' -d "{\"username\":\"$U\",\"password\":\"$P\"}" \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])') && \
ID="<WEBSITE ID cdmc>" && DESDE=$(( ($(date +%s) - 7*86400) * 1000 )) && HASTA=$(( $(date +%s) * 1000 )) && \
echo "--- stats ---" && curl -s "https://stats.sbflows.com/api/websites/$ID/stats?startAt=$DESDE&endAt=$HASTA" -H "Authorization: Bearer $TOKEN" && \
echo && echo "--- metrics type=event ---" && curl -s "https://stats.sbflows.com/api/websites/$ID/metrics?type=event&startAt=$DESDE&endAt=$HASTA" -H "Authorization: Bearer $TOKEN" && \
unset U P TOKEN
```

> **✅ YA CAPTURADO el 11-ago-2026 — no hace falta correr nada de lo de arriba.** Se hizo con la cuenta
> de servicio de solo lectura, así que no intervino ninguna contraseña de persona. Esto es lo que
> devuelve **Umami 3.2.0 en producción**, y es lo que tienen que asumir los tests de la Task 7:

```jsonc
// GET /api/websites/:id/stats  → PLANO, con `comparison`. NO es el {value,change} de v2.
{"pageviews":1,"visitors":1,"visits":1,"bounces":1,"totaltime":0,
 "comparison":{"pageviews":0,"visitors":0,"visits":0,"bounces":0,"totaltime":0}}

// GET /api/websites/:id/pageviews?unit=day&timezone=…
{"pageviews":[{"x":"2026-08-11 00:00:00","y":1}],
 "sessions": [{"x":"2026-08-11 00:00:00","y":1}]}

// GET /api/websites/:id/metrics?type=…  → array PLANO de {x,y}
[{"x":"/","y":1}]
```

**Tres correcciones que esto le hace al plan:**

1. **`type=url` NO existe: es `type=path`.** Probados los 15 tipos contra producción — válidos: `path`,
   `event`, `referrer`, `browser`, `os`, `device`, `country`, `region`, `city`, `title`, `query`,
   `language`, `screen`. Devuelven **400**: `url` y `host`.
2. **El `x` de `/pageviews` es `YYYY-MM-DD HH:MM:SS`, no `YYYY-MM-DD`.** El test de `serieDiaria` de la
   Task 7 asume `"2026-08-09"` y **fallaría contra datos reales**: hay que cortar el timestamp por el
   espacio antes de agrupar.
3. `/stats` es plano: `normalizarStats` lee `s.pageviews` directo, y el % de cambio se calcula contra
   `s.comparison.pageviews` (que es el valor del período anterior, no un porcentaje ya hecho).

- [ ] **Step 2: Sumar la config con degradación**

En `backend/src/config.js`, junto al resto del objeto `config`, siguiendo el patrón de `calendarHabilitado()`:

```js
  umami: {
    url: process.env.UMAMI_URL || "",
    usuario: process.env.UMAMI_USER || "",
    password: process.env.UMAMI_PASSWORD || "",
  },
```

y exportar:

```js
// Si falta cualquiera de las 3, la sección de analytics se muestra apagada
// en vez de romper el panel (mismo patrón que calendarHabilitado()).
export function umamiHabilitado() {
  return Boolean(config.umami.url && config.umami.usuario && config.umami.password);
}
```

- [ ] **Step 3: Escribir el cliente**

```js
import { config } from "./config.js";

// Cliente de la API de Umami. El open source NO tiene API keys: hay que loguearse
// con usuario y contraseña y usar el JWT que devuelve.
//
// OJO: el token de Umami incluye el hash de la contraseña del usuario. Si alguien
// cambia esa contraseña en Umami, este panel deja de leer hasta que se actualice
// UMAMI_PASSWORD en el .env. No es un bug: es cómo funciona su auth.

// Token en memoria, con margen de expiración (mismo patrón que calendar.js:61).
let token = null;

async function pedirToken() {
  const res = await fetch(`${config.umami.url}/api/auth/login`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ username: config.umami.usuario, password: config.umami.password }),
    signal: AbortSignal.timeout(10_000),
  });
  if (!res.ok) throw new Error(`umami login ${res.status}`);
  const { token: t } = await res.json();
  // El JWT no trae exp explícito confiable: se renueva cada 30 min.
  token = { valor: t, expira: Date.now() + 30 * 60_000 };
  return token.valor;
}

async function autorizacion() {
  if (token && token.expira > Date.now() + 60_000) return token.valor;
  return pedirToken();
}

// GET crudo contra la API. `params` son query params ya listos.
export async function umamiGet(ruta, params = {}) {
  const url = new URL(`${config.umami.url}/api${ruta}`);
  for (const [k, v] of Object.entries(params)) {
    if (v !== undefined && v !== null) url.searchParams.set(k, String(v));
  }
  let res = await fetch(url, {
    headers: { Authorization: `Bearer ${await autorizacion()}` },
    signal: AbortSignal.timeout(15_000),
  });
  // Un 401 significa token vencido o contraseña cambiada: se reintenta UNA vez.
  if (res.status === 401) {
    token = null;
    res = await fetch(url, {
      headers: { Authorization: `Bearer ${await autorizacion()}` },
      signal: AbortSignal.timeout(15_000),
    });
  }
  if (!res.ok) throw new Error(`umami ${ruta} ${res.status}`);
  return res.json();
}

// Solo para los tests: permite forzar la renovación.
export function _resetToken() {
  token = null;
}
```

- [ ] **Step 4: Probar contra el Umami real**

```bash
cd ~/Documentos/Sardi/sbflows/backend
node --input-type=module -e '
import { umamiGet } from "./src/umami.js";
const id = process.env.WID;
const hasta = Date.now(), desde = hasta - 7*86400*1000;
console.log(JSON.stringify(await umamiGet(`/websites/${id}/stats`, { startAt: desde, endAt: hasta })));
'
```
(con `UMAMI_URL`, `UMAMI_USER`, `UMAMI_PASSWORD` y `WID` en el `.env` local)
Expected: un JSON con las métricas. Si da `umami login 401`, la contraseña del `.env` no es la del usuario de Umami.

- [ ] **Step 5: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add backend/src/umami.js backend/src/config.js
git commit -m "feat(umami): cliente con token cacheado y reintento en 401"
```

---

## Task 7: Normalizador de KPIs (con tests) y rutas

**Files:**
- Create: `backend/src/analytics.js`
- Test: `backend/src/__tests__/analytics.test.js`
- Modify: `backend/src/routes/api.js`

- [ ] **Step 1: Escribir el test que falla**

`EVENTOS_LEAD` tiene que ser **exactamente** la lista de eventos de conversión del plan A: si no coincide, los leads salen en cero y nadie se da cuenta.

```js
import { test, describe } from "node:test";
import assert from "node:assert/strict";
import { contarLeads, EVENTOS_LEAD, serieDiaria } from "../analytics.js";

describe("EVENTOS_LEAD", () => {
  test("son los eventos de conversión del plan A", () => {
    assert.deepEqual([...EVENTOS_LEAD].sort(), [
      "contacto_enviado", "lote_consulta", "pedido_enviado", "unidad_consulta", "wsp_click",
    ]);
  });
});

describe("contarLeads", () => {
  test("suma solo los eventos de conversión", () => {
    const metrics = [
      { x: "wsp_click", y: 12 },
      { x: "pedido_enviado", y: 3 },
      { x: "pedido_agregar", y: 40 },   // intención, NO lead
      { x: "maps_click", y: 7 },        // NO lead
    ];
    assert.equal(contarLeads(metrics), 15);
  });
  test("lista vacía da 0", () => assert.equal(contarLeads([]), 0));
  test("undefined da 0, no explota", () => assert.equal(contarLeads(undefined), 0));
  test("ignora un evento desconocido", () => {
    assert.equal(contarLeads([{ x: "evento_raro", y: 99 }]), 0);
  });
});

describe("serieDiaria", () => {
  test("junta pageviews y sessions por fecha", () => {
    const r = serieDiaria(
      [{ x: "2026-08-09", y: 10 }, { x: "2026-08-10", y: 20 }],
      [{ x: "2026-08-09", y: 4 },  { x: "2026-08-10", y: 9 }],
    );
    assert.deepEqual(r, [
      { fecha: "2026-08-09", visitas: 10, visitantes: 4 },
      { fecha: "2026-08-10", visitas: 20, visitantes: 9 },
    ]);
  });
  test("un día con visitas y sin sesiones da visitantes 0", () => {
    assert.deepEqual(serieDiaria([{ x: "2026-08-09", y: 5 }], []), [
      { fecha: "2026-08-09", visitas: 5, visitantes: 0 },
    ]);
  });
  test("ordena por fecha aunque lleguen desordenadas", () => {
    const r = serieDiaria([{ x: "2026-08-10", y: 1 }, { x: "2026-08-09", y: 2 }], []);
    assert.deepEqual(r.map((d) => d.fecha), ["2026-08-09", "2026-08-10"]);
  });
});
```

- [ ] **Step 2: Correr y ver que falla**

Run: `cd ~/Documentos/Sardi/sbflows/backend && npm test`
Expected: FAIL — `Cannot find module '../analytics.js'`.

- [ ] **Step 3: Escribir el normalizador**

**Antes:** pegar arriba del archivo, como comentario, la forma real de `stats` registrada en la Task 6 Step 1, y ajustar `normalizarStats` a esa forma.

```js
import { umamiGet } from "./umami.js";
import { query } from "./db.js";

// Eventos que cuentan como LEAD. Tienen que coincidir exactamente con la taxonomía
// del plan A (2026-08-11-analytics-umami-medicion.md). Si se agrega un evento de
// conversión allá, se agrega acá o los leads quedan subcontados en silencio.
export const EVENTOS_LEAD = new Set([
  "wsp_click",
  "pedido_enviado",
  "contacto_enviado",
  "lote_consulta",
  "unidad_consulta",
]);

// metrics: respuesta de /metrics?type=event → [{ x: nombre, y: conteo }]
export function contarLeads(metrics) {
  if (!Array.isArray(metrics)) return 0;
  return metrics.reduce((acc, m) => (EVENTOS_LEAD.has(m.x) ? acc + Number(m.y || 0) : acc), 0);
}

// pageviews: [{x: fecha, y: n}] · sessions: [{x: fecha, y: n}]
export function serieDiaria(pageviews = [], sessions = []) {
  const porFecha = new Map();
  for (const p of pageviews) {
    porFecha.set(p.x, { fecha: p.x, visitas: Number(p.y || 0), visitantes: 0 });
  }
  for (const s of sessions) {
    const prev = porFecha.get(s.x) ?? { fecha: s.x, visitas: 0, visitantes: 0 };
    prev.visitantes = Number(s.y || 0);
    porFecha.set(s.x, prev);
  }
  return [...porFecha.values()].sort((a, b) => a.fecha.localeCompare(b.fecha));
}

export async function getSitios() {
  const { rows } = await query(
    `SELECT slug, nombre, cliente, url FROM sitios_cliente WHERE activo ORDER BY nombre`,
  );
  return rows;
}

export async function getKpisSitio(slug, desde, hasta) {
  const { rows } = await query(
    `SELECT umami_website_id, nombre, url FROM sitios_cliente WHERE slug = $1 AND activo`,
    [slug],
  );
  if (!rows.length) return null;
  const { umami_website_id: id, nombre, url } = rows[0];
  const rango = { startAt: desde, endAt: hasta };

  const [stats, pv, eventos, paginas, fuentes, dispositivos] = await Promise.all([
    umamiGet(`/websites/${id}/stats`, rango),
    umamiGet(`/websites/${id}/pageviews`, { ...rango, unit: "day", timezone: "America/Argentina/Mendoza" }),
    umamiGet(`/websites/${id}/metrics`, { ...rango, type: "event" }),
    umamiGet(`/websites/${id}/metrics`, { ...rango, type: "path" }),
    umamiGet(`/websites/${id}/metrics`, { ...rango, type: "referrer" }),
    umamiGet(`/websites/${id}/metrics`, { ...rango, type: "device" }),
  ]);

  return {
    sitio: { slug, nombre, url },
    resumen: normalizarStats(stats),
    leads: contarLeads(eventos),
    serie: serieDiaria(pv?.pageviews, pv?.sessions),
    eventos,
    paginas: (paginas ?? []).slice(0, 10),
    fuentes: (fuentes ?? []).slice(0, 10),
    dispositivos: dispositivos ?? [],
  };
}
```

`normalizarStats` se escribe contra la forma real registrada en la Task 6 y devuelve `{ visitas, visitantes, sesiones, rebote }` con números planos.

- [ ] **Step 4: Correr y ver que pasa**

Run: `cd ~/Documentos/Sardi/sbflows/backend && npm test`
Expected: PASS, 13 + 10 tests.

- [ ] **Step 5: Agregar las rutas**

En `backend/src/routes/api.js`, siguiendo el patrón del helper `wrap()` (línea 20):

```js
// Analytics de los sitios de clientes. Van bajo /api/analytics para no confundirse
// con /api/kpis, que es el KPI FINANCIERO de la agencia y es solo de admin.
api.get("/analytics/sitios", requireSesion, wrap((req) => getSitios(req.user)));

api.get("/analytics/sitios/:slug", requireCliente, wrap((req) => {
  const hasta = Number(req.query.hasta) || Date.now();
  const desde = Number(req.query.desde) || hasta - 30 * 86400 * 1000;
  return getKpisSitio(req.params.slug, desde, hasta);
}));

api.get("/analytics/habilitado", requireSesion, wrap(() => ({ habilitado: umamiHabilitado() })));
```

> **⚠ Corregido el 11-ago-2026, al ejecutar.** El plan ponía `requireCliente` en `/analytics/habilitado`
> y `requireAuth` en `/analytics/sitios`. **Las dos estaban mal:**
> - `requireCliente` valida `req.params.slug`, y esa ruta **no tiene slug** → `puedeVerSitio(user, undefined, …)`
>   devuelve `false` y quedaba en **403 permanente**, para todo el mundo.
> - `/analytics/sitios` con `requireAuth` (admin) dejaba al cliente **sin forma de saber cuál es su
>   propio sitio**: el front necesita esa lista para saber qué slug pedir.
>
> Solución: las dos van con `requireSesion`, y **`getSitios(user)` filtra** — un admin ve los 3, un
> cliente solo los suyos (JOIN contra `usuario_sitios`). El aislamiento se mantiene, ahora en la consulta.

Si `wrap()` no le pasa `req` al callback, adaptarlo o usar el patrón de las rutas que ya reciben `req` en ese archivo.

- [ ] **Step 6: Probar las 3 rutas**

Con sesión de admin: `GET /api/analytics/sitios` → 200 con 3 sitios · `GET /api/analytics/sitios/cdmc?desde=…&hasta=…` → 200 con `resumen` y `serie`.
Con sesión de cliente asignado a `cdmc`: `/cdmc` → 200 · `/liniers` → **403** · `/api/analytics/sitios` → **403**.

- [ ] **Step 7: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add backend/src/analytics.js backend/src/__tests__/analytics.test.js backend/src/routes/api.js
git commit -m "feat(analytics): KPIs por sitio con leads y serie diaria"
```

---

## Task 8: La sección en el panel

**Files:**
- Create: `frontend/src/components/Analytics.jsx`
- Modify: `frontend/src/api.js`, `frontend/src/App.jsx`, `frontend/src/components/Nav.jsx`, `frontend/src/tutoriales.js`, `frontend/src/styles.css`

Agregar una sección son 6 ediciones manuales. **El ejemplo a copiar es `Calendario`** (`components/Calendario.jsx:15`): hace su propio `useEffect` + fetch, que es el patrón para datos que no vienen del `Promise.all` global de `App.jsx`.

- [ ] **Step 1: Leer los archivos de referencia antes de escribir**

Run:
```bash
cd ~/Documentos/Sardi/sbflows/frontend/src
sed -n '1,60p' components/Calendario.jsx
grep -n "Chart" components/*.jsx | head
sed -n '1,40p' components/Nav.jsx
```

Interesa el patrón de fetch de `Calendario` y la forma de `ICONS`/`SECCIONES` en `Nav.jsx`.

> **⚠ Corregido el 11-ago-2026, al ejecutar. `Chart` NO se puede reusar.** Su firma real es
> `Chart({ serie, primerMes, rango, modo })` y espera una serie de `{ mes, margen }`: pinta un área
> **bicolor según el signo del margen**, con un gradiente cuyo corte se calcula sobre el cero. Nuestra
> serie es `{ fecha, visitas, visitantes }` y no tiene negativos — no hay nada que reusar.
> Se escribe con **Recharts directo** (ya está en el `package.json`), **mirando `Chart.jsx` para copiar
> el lenguaje visual** (mismo `ResponsiveContainer`, mismos ejes, mismo tooltip) para que parezca del
> mismo panel y no de otra app.

- [ ] **Step 2: Los 2 métodos en `api.js`**

```js
  sitiosAnalytics: () => req("/analytics/sitios"),
  kpisSitio: (slug, desde, hasta) =>
    req(`/analytics/sitios/${slug}?desde=${desde}&hasta=${hasta}`),
```

- [ ] **Step 3: Escribir `components/Analytics.jsx`**

Estructura, reusando las clases que ya existen (`.section`, `.section-head`, `.section-title`, `.rangos`, `.card`, `.empty`, `.skeleton`):

1. Selector de sitio (`.rangos`, igual que los toggles que ya usa el panel). Si el usuario es cliente con un solo sitio, no se muestra.
2. Selector de rango: 7 / 30 / 90 días, calculando `desde`/`hasta` en epoch ms.
3. Cuatro tiles: **Visitas · Visitantes · Leads · Conversión** (`leads / visitantes` en %, con `0` si `visitantes === 0` — nunca dividir por cero).
4. Gráfico de la serie diaria con la primitiva `Chart` existente.
5. Tres tablas cortas: páginas top, fuentes, dispositivos.
6. Estados: `.skeleton` mientras carga, `.empty` con "Todavía no hay datos de este período" si `visitas === 0`.

Y el caso de configuración faltante: si `/analytics/habilitado` devuelve `false`, mostrar un aviso de que falta configurar Umami en vez de tablas vacías (mismo patrón que `Calendario.jsx:25`).

- [ ] **Step 4: Las 4 ediciones de `App.jsx`**

Import: `import Analytics from "./components/Analytics";`
En `RUTAS` (línea ~28): `'/analytics': 'analytics',`
En `PATHS` (línea ~33): `analytics: '/analytics',`
En la cadena de ternarios (línea ~122): `: ruta.seccion === 'analytics' ? <Analytics />`

**Los dos mapas son espejo: si se toca solo uno, la navegación queda coja.**

- [ ] **Step 5: `Nav.jsx` — entrada + ícono**

En `SECCIONES` (línea ~11): `{ id: 'analytics', label: 'Analytics' }`
En `ICONS` (línea 1): un `path` SVG con la clave `analytics`. **Sin esta entrada sale un `<path d={undefined}>` vacío.**

Aviso del relevamiento: el nav mobile es una barra inferior con `flex: 1` por ítem y `font-size: 9px` "para que entren en 360px", y su comentario dice "seis secciones" cuando ya son 8. Ésta es la **novena**: revisar en 360 px que no se rompa, y si aprieta, acortar el label a `Visitas`.

- [ ] **Step 6: Ayuda contextual en `tutoriales.js`**

Agregar la clave `analytics` (`Tutorial.jsx:14` devuelve `null` si falta, así que no rompe, pero el resto de las secciones la tienen). Explicar qué es un lead y de dónde sale el número.

- [ ] **Step 7: Verificar el build**

Run: `cd ~/Documentos/Sardi/sbflows/frontend && npm run build`
Expected: exit 0.

- [ ] **Step 8: Verificar en el navegador con el backend local**

Levantar back y front, entrar como admin a `/analytics`: se ven los 3 sitios, cambiar de sitio y de rango recarga los datos, los tiles muestran números y el gráfico dibuja. Probar también un rango sin datos: debe salir el `.empty`, no un gráfico roto.

- [ ] **Step 9: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add frontend/src
git commit -m "feat(panel): seccion Analytics con KPIs por sitio"
```

---

## Task 9: Modo cliente en el frontend

**Files:**
- Modify: `frontend/src/App.jsx`, `frontend/src/components/Nav.jsx`

El backend ya devuelve 403, pero el frontend todavía dibujaría el nav completo y las secciones vacías. Un cliente tiene que ver **solo** su sección.

- [ ] **Step 1: Exponer el rol al frontend**

`GET /api/me` (o lo que ya use el panel para saber quién está logueado) tiene que devolver `rol` y los slugs permitidos. Si no existe esa ruta, agregarla con `requireCliente` sin `:slug`… **ojo**: `requireCliente` exige `req.params.slug`. Para este caso hace falta un tercer guard `soloAutenticado` que solo autentica y no autoriza — es el `autenticar()` que se extrajo en la Task 4, expuesto como middleware.

- [ ] **Step 2: Cortocircuitar el render para clientes**

En `App.jsx`, antes de la cadena de ternarios: si `rol === 'cliente'`, renderizar `<Analytics />` y nada más, ignorando la ruta. Y **no hacer el `Promise.all` global de datos financieros** — un cliente recibiría 403 en todos y llenaría la consola de errores.

- [ ] **Step 3: Nav reducido**

En `Nav.jsx`, si el rol es `cliente`, `SECCIONES` se filtra a solo `analytics`.

- [ ] **Step 4: Verificar en el navegador**

Crear un cliente de prueba **en local**, entrar con él y confirmar: solo se ve Analytics, el nav no muestra otras secciones, `/facturas` escrito a mano en la URL no muestra datos financieros, y la consola no tiene una cascada de 403. Borrar el usuario de prueba al terminar.

- [ ] **Step 5: Commit**

```bash
cd ~/Documentos/Sardi/sbflows
git add frontend/src backend/src
git commit -m "feat(panel): modo cliente — solo su analytics, sin datos de la agencia"
```

---

## Task 10: Deploy y cierre

**Files:**
- Modify: `docker-compose.yml`, `.env.example`

- [ ] **Step 1: Pasar las 3 vars nuevas al container**

En `docker-compose.yml`, en el servicio `api`, siguiendo el patrón `${VAR:-}` que ya usa `GOOGLE_SA_EMAIL`:

```yaml
      UMAMI_URL: ${UMAMI_URL:-}
      UMAMI_USER: ${UMAMI_USER:-}
      UMAMI_PASSWORD: ${UMAMI_PASSWORD:-}
```

**Sin esto no llegan al container** aunque estén en el `.env` del VPS.

Y en `.env.example`, los 3 nombres sin valores (línea base #5).

- [ ] **Step 2: Cargar los valores en el `.env` del VPS**

Franco lo edita con `nano` **en su terminal**, fuera de Claude Code, para que la contraseña no entre al transcript:

```
! ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 'nano /opt/sbflows/.env'
```

Después verificar sin ver los valores:
```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'grep -c "^UMAMI_" /opt/sbflows/.env; ls -l /opt/sbflows/.env'
```
Expected: `3` y permisos `-rw-------`.

- [ ] **Step 3: Deploy**

Run: `cd ~/Documentos/Sardi/sbflows && ./deploy.sh`
Expected: termina con `docker compose ps` mostrando `sbflows-api` y `sbflows-db` arriba.

**Verificar que el `backup.sh` sobrevivió** — el 10-ago un deploy se lo llevó porque vivía solo en el VPS:
```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 'ls -l /opt/sbflows/backup.sh'
```
Expected: el archivo presente y ejecutable.

- [ ] **Step 4: Verificar las migraciones en producción**

Corren solas al arrancar. Confirmar:
```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'docker exec sbflows-db psql -U sbflows sbflows -c "SELECT slug, cliente FROM sitios_cliente ORDER BY slug;" -c "SELECT username, rol FROM users ORDER BY id;"'
```
Expected: los 3 sitios, y los usuarios existentes con `rol = admin`.

- [ ] **Step 5: Verificar el panel en vivo**

```bash
curl -so /dev/null -w "panel %{http_code}\n" https://panel.sbflows.com
for h in liniers cdmc terrandes n8n panel demo stats; do curl -so /dev/null -w "$h %{http_code}\n" https://$h.sbflows.com; done
```
Expected: los 7 en `200`.

En el navegador, entrar como admin a `https://panel.sbflows.com/analytics` y confirmar que los 3 sitios muestran datos reales.

- [ ] **Step 6: Crear el usuario del cliente (recién ahora)**

Solo después de que la Task 5 haya verificado el aislamiento **y** el paso 5 muestre datos. Contraseña generada al azar (20+), directo a su gestor, nunca por chat:

```
! cd ~/Documentos/Sardi/sbflows/backend && npm run seed:users -- <usuario> "<Nombre>" "$(openssl rand -base64 24)" cliente cdmc
```

Y repetir la matriz de la Task 5 Step 3 **contra producción** antes de darle el acceso al cliente.

- [ ] **Step 7: Cerrar la documentación**

- `sbflows/CLAUDE.md`: que el panel ahora tiene **roles** (`admin` / `cliente`) y que **`requireAuth` significa admin** — es lo que más puede sorprender a un agente futuro. Sumar que `UMAMI_PASSWORD` desactualizada rompe la sección de analytics.
- `~/Documentos/Sardi/CLAUDE.md`: en la línea base, que el panel pasó a tener usuarios externos (puntos 8–12 aplican con más razón).
- `docs/PENDIENTES.md` de CarnesDeMiCampo: Fase 4 completa.
- `docs/SOP.md` de sbflows: 3 líneas de cómo se da de alta un cliente nuevo (crear website en Umami → fila en `sitios_cliente` → `seed:users` con rol y slug).

---

## Self-review

**Cobertura:** KPIs por sitio con marca propia (Tasks 6-8) ✅ · cada cliente ve solo el suyo (Tasks 3-5, 9) ✅ · sin tocar los 35 endpoints uno por uno (Task 4, default-deny) ✅ · degradación si falta configuración (Task 6) ✅ · la taxonomía de leads amarrada al plan A por un test (Task 7 Step 1) ✅.

**El riesgo principal y su mitigación:** el panel tiene la facturación de la agencia. Se neutraliza invirtiendo `requireAuth` a admin-only **antes** de que exista un solo usuario cliente, y verificándolo con una matriz de 6 requests (Task 5) que se repite contra producción (Task 10 Step 6). Si algo de eso falla, el plan se detiene: está escrito así en las dos tareas.

**Dependencias declaradas:** la forma real del JSON de `/stats` se registra en la Task 6 Step 1 y recién entonces se escribe `normalizarStats` (Task 7 Step 3). No se adivina.

**Consistencia de nombres:** `esAdmin`/`puedeVerSitio`/`ROLES` se definen en la Task 1 y se usan con esa firma en la Task 4 · `umamiGet` (Task 6) es la única puerta de salida a Umami y la usa `getKpisSitio` (Task 7) · `EVENTOS_LEAD` es la misma lista que la tabla de eventos del plan A · rutas siempre bajo `/api/analytics/*`, nunca `/api/kpis` (que es el financiero y ya existe).

**Lo que este plan NO hace:**
- **No le da al cliente acceso directo a Umami.** Es la alternativa (un team por cliente con rol `team-view-only`, un solo website por team porque no hay ACL por website), y sigue disponible como plan de contingencia si esto se demora: el cliente vería la marca *Umami* pero cero riesgo sobre los datos financieros.
- **No implementa el collector propio.** Sigue siendo la opción de la spec de julio para más adelante; con Umami midiendo, la decisión se puede tomar con datos en la mano.
- **No pone alertas ni informes por mail.** El panel ya tiene `digest.js` armando mails para n8n: cuando haya un mes de datos, ahí es donde se engancha un resumen mensual por cliente.
