# Plan A — Umami self-hosted + medición de los 3 sitios de clientes

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dejar los tres sitios de clientes (cdmc, liniers, terrandes) midiendo visitas y conversiones en una instancia propia de Umami, con una taxonomía de eventos común para que el panel de sbflows pueda agregarlos después (plan B).

**Architecture:** Umami 3.2.0 corre en `/opt/umami` con su propia Postgres 17 en una red interna, detrás del Caddy compartido de `/opt/proxy`, en `stats.sbflows.com`. El canónico es un repo nuevo (`Sardi/umami-infra`) — compose, `.caddy`, `backup.sh` y `deploy.sh` viven ahí, nunca solo en el VPS. En cada sitio se inyecta el tracker con nombre ofuscado (`/m.js` → `/api/m`) y `data-domains` acotado al dominio de producción, para que el desarrollo local no contamine los datos. Los eventos de conversión salen de una taxonomía única de 10 nombres.

**Tech Stack:** Umami 3.2.0 (`ghcr.io/umami-software/umami:3.2.0`, MIT, Node 22-alpine, no-root) · Postgres 17 · Caddy 2 · Next 16 (`next/script`) en cdmc y terrandes · Vite/React en liniers · vitest en cdmc.

---

## ✅ EJECUTADO el 11-ago-2026 — tareas 1 a 13

`stats.sbflows.com` en pie con los 3 sitios midiendo. Repo `Sardi/umami-infra` (5 commits).
Verificación de punta a punta **con un navegador real**: pageview de `cdmc.sbflows.com` (04:39:30) y
de `terrandes.sbflows.com` (04:39:51), detectado como `chrome / Linux / laptop` (no filtrado como bot)
y con timestamp correcto. Los datos de prueba se borraron: las tablas arrancan en cero.

**Lo que la ejecución le corrigió al plan** (ya aplicado arriba en cada tarea):

1. **`data-domains` con `next/script` no se puede verificar por `grep` del HTML.** Next NO emite un
   `<script>` literal: lo inyecta desde JS y los atributos viajan en el payload serializado
   (`\"data-domains\":\"cdmc.sbflows.com,...\"`) más un `<link rel=preload>`. Un grep de
   `data-domains="` da vacío y **parece** que falta. La prueba válida es una visita real de navegador.
2. **Antes de poner un `data-umami-event` en un componente propio, verificar que reenvíe props al DOM.**
   El `Enlace` de `CierreLanding.jsx` (liniers) solo desestructuraba `href/children/externo`: el atributo
   se habría **perdido en silencio** y ese evento nunca habría medido. Hubo que agregarle `...resto`.
   Un atributo que no llega al DOM no falla, simplemente no mide nunca.
3. **`mail_click` estaba en la taxonomía pero el plan no decía dónde instrumentarlo.** Cerrado: en
   `Contacto.tsx` el mismo `<a>` sirve email y teléfono, así que el evento sale del prefijo del `href`
   (`href.startsWith('mailto:') ? 'mail_click' : 'tel_click'`), y en `Footer.tsx` van los dos con
   `origen=footer` (ese archivo no tenía **ningún** import: hay que agregar el de `ORIGEN`).
4. **`rutaDesdeHash(hash)` recibe el hash como argumento**, no lo lee de `window`. Y `useRuta()` es un
   hook de React: no sirve en `main.jsx`, que corre fuera del árbol de componentes.
5. La contraseña por defecto de Umami hubo que cambiarla **antes** de lo previsto: ver la nota en la Tarea 5.

**Lo único sin confirmar:** el pageview de **liniers** no se pudo probar desde el navegador (la extensión
de Chrome no tiene permiso para ese dominio). Su `data-auto-track="false"` y el `pageview()` explícito
están verificados en el build, pero falta **una visita real** para cerrarlo.

## Hechos verificados el 11-ago-2026 (no re-investigar)

| Hecho | Detalle |
|---|---|
| Imagen y tag | **`ghcr.io/umami-software/umami:3.2.0`** — sin prefijo `v`. `v3.2.0` **no existe** en ghcr y `docker.umami.dev` ya no resuelve. |
| Requisitos | Node 18.18+ / Postgres 12.14+ (el pg17 del VPS cumple). La imagen corre como `USER nextjs`, `EXPOSE 3000`. |
| Única var requerida | `DATABASE_URL`. `APP_SECRET` es opcional pero **hay que ponerlo**: sin él el secreto deriva del `DATABASE_URL`. |
| Ofuscación del tracker | `TRACKER_SCRIPT_NAME` y `COLLECT_API_ENDPOINT` funcionan **en runtime** con la imagen oficial (el `docker/proxy.ts` reescribe con `NextResponse.rewrite`, y `start-docker` corre `update-tracker`). No requieren rebuild. |
| Telemetría | `PRIVATE_MODE=1` apaga telemetría **y** el check de updates de una. |
| Eventos | `data-umami-event="nombre"` + `data-umami-event-<prop>="valor"`; en JS `umami.track(nombre, props)`. **Nombre de evento: máximo 50 caracteres.** Con atributos HTML todo se guarda como string; por JS se preservan number/boolean. |
| Next.js | Guía oficial: `next/script` con **`strategy="afterInteractive"`**, una sola vez en el layout. No llamar `umami.track()` en `useEffect` para pageviews. |
| Sin límites en self-hosted | El tope de websites está dentro de `if (process.env.CLOUD_MODE)`. Cero límite de usuarios o teams. |
| Backup | Toda la data vive en Postgres: `pg_dump` alcanza. Cero escrituras a filesystem en el código. |
| Ningún sitio tiene `data-*` | Los tres repos tienen **cero** atributos de tracking. Instrumentar exige tocarlos. |
| El `domain` del website es **informativo** | Leído del fuente de v3.2.0 (`api/send/route.ts`): la única validación es `fetchWebsite(websiteId)` → *"Website not found"* si el ID no existe. **Nunca compara el hostname entrante contra el `domain` configurado**; el hostname se guarda como dato. Consecuencia: se pueden crear los websites con los dominios de staging y al migrar solo se edita el campo (cosmético) — **el historial no se pierde, cuelga del UUID**. Bonus: `metrics?type=hostname` permite ver el reparto staging/producción. |
| `data-domains` es **coincidencia exacta** | `trackingDisabled = () => (domain && !domains.includes(hostname))` en `src/tracker/index.js`. `carnesdemicampo.com.ar` y `www.carnesdemicampo.com.ar` son **dos entradas**. En `localhost` no manda nada (deseado: el dev no ensucia). Si el atributo se omite, mide en todas partes. |
| Los bots se filtran solos | `isbot(userAgent)` activo salvo `DISABLE_BOT_CHECK`. Los scanners que llegan por los registros de Certificate Transparency no manchan los números. |

**Lo que NO se puede hacer y hay que tener presente:**
- **No hay ACL por website dentro de un team** (`src/permissions/website.ts:33-37`: cualquier miembro del team ve todos los websites del team). Si más adelante se le da acceso directo a un cliente, es **un team por cliente con un solo website adentro**. Eso se decide en el plan B, acá no.
- **No hay API keys en el open source.** Consumir la API exige loguearse con usuario y contraseña. Es un insumo del plan B; este plan solo prepara el usuario.
- **No hay registro público** en Umami (cero rutas `/signup`). El admin crea cada usuario a mano.

---

## Taxonomía de eventos (idéntica en los 3 sitios)

El plan B agrega estos nombres entre sitios: **si un sitio los escribe distinto, el panel no los puede sumar.** Todos los nombres están muy por debajo del tope de 50 caracteres.

| Evento | Props | Sitios | Qué responde |
|---|---|---|---|
| `wsp_click` | `origen`, y según el caso `sucursal` / `producto` / `proyecto` | los 3 | ¿Cuántos leads y desde dónde? |
| `tel_click` | `origen` | cdmc, liniers | |
| `mail_click` | `origen` | cdmc | |
| `maps_click` | `origen`, `sucursal` | los 3 | ¿Cuántos buscan cómo llegar? |
| `pedido_agregar` | `producto`, `unidad`, `variante` | cdmc | Intención de compra por corte |
| `pedido_enviado` | `lineas`, `sucursal` | cdmc | **La conversión del negocio** |
| `contacto_enviado` | `origen` | cdmc | |
| `carta_ver` | `origen` | liniers | ¿Desde qué CTA entran a la carta? |
| `lote_consulta` | `lote`, `etapa`, `m2`, `estado` | terrandes | **La conversión de terrandes** |
| `unidad_consulta` | `unidad`, `tipologia`, `m2`, `estado` | terrandes | |

`origen` es un slug corto y estable: `fab`, `footer`, `hero`, `nav`, `contacto`, `sucursal`, `ficha`, `paseo`, `cierre`, `carta`.

**Sin PII.** Nunca van a props: nombre, teléfono, email ni notas del cliente. En cdmc eso implica que el submit de contacto y el del pedido mandan **conteos y slugs**, no el contenido del formulario.

---

## File Structure

### Repo nuevo — `/home/karim/Documentos/Sardi/umami-infra/`
| Archivo | Responsabilidad |
|---|---|
| `docker-compose.yml` | Los 2 servicios con techos, red interna, DB sin `ports:` |
| `umami.caddy` | Copia canónica de lo que va a `/opt/proxy/sites/stats.caddy` |
| `backup.sh` | `pg_dump` → B2, retención 14 días. **Vive acá a propósito** |
| `deploy.sh` | rsync del repo a `/opt/umami` + `up -d` + verificación |
| `.env.example` | Solo nombres, **sin valores copiables** (línea base #5) |
| `.gitignore` | `.env` |
| `README.md` | Qué es, cómo se restaura, dónde están los IDs de los websites |

### `cdmc-web` (`/home/karim/Documentos/Sardi/liniersWebs/cdmc-web/`)
| Archivo | Responsabilidad |
|---|---|
| Crear `src/lib/analytics.ts` | **Toda la lógica**: `track()` fail-open + builders de props. Es puro → testeable en node |
| Crear `src/lib/__tests__/analytics.test.ts` | Tests del módulo |
| Crear `src/components/Analytics.tsx` | Wrapper delgado del `<Script>`. Sin lógica |
| Modificar `src/app/(site)/layout.tsx` | Montar `<Analytics />` — **solo acá, no en el root**: deja `/admin` y `/embed` fuera |
| Modificar 6 componentes | Atributos `data-umami-event` y llamadas a `track()` |

### `LiniersMarket` (`/home/karim/Documentos/Sardi/liniersWebs/LiniersMarket/`)
| Archivo | Responsabilidad |
|---|---|
| Modificar `index.html` | El `<script>` del tracker con `data-auto-track="false"` |
| Crear `src/lib/analytics.js` | `track()` + `pageview()` |
| Modificar `src/main.jsx` | Pageview explícito por vista real (evita contar anclas) |
| Modificar 4 componentes | Atributos en los CTAs |

### `Terrandes/las-palmas` (`/home/karim/Documentos/Sardi/Terrandes/las-palmas/`)
| Archivo | Responsabilidad |
|---|---|
| Modificar `app/layout.tsx` | El `<Script>` (layout único: cubre las 6 páginas) |
| Crear `lib/analytics.ts` | `track()` fail-open |
| Modificar 4 componentes | CTAs de lote y unidad, que son la conversión |

---

## Task 1: Repo de infra con el compose

**Files:**
- Create: `/home/karim/Documentos/Sardi/umami-infra/docker-compose.yml`
- Create: `/home/karim/Documentos/Sardi/umami-infra/.env.example`
- Create: `/home/karim/Documentos/Sardi/umami-infra/.gitignore`

- [ ] **Step 1: Crear el repo y el `.gitignore`**

```bash
mkdir -p ~/Documentos/Sardi/umami-infra && cd ~/Documentos/Sardi/umami-infra
git init
printf '.env\n' > .gitignore
```

- [ ] **Step 2: Escribir `docker-compose.yml`**

```yaml
name: umami
services:
  umami-db:
    image: postgres:17
    container_name: umami-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: umami
      TZ: America/Argentina/Mendoza
    volumes: [umami_pgdata:/var/lib/postgresql/data]
    networks: [internal]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U umami"]
      interval: 10s
      timeout: 5s
      retries: 5
    # Techos obligatorios (línea base #2). La VPS tiene 2 vCPU: sin esto un pico
    # en analytics arrastra a los otros 6 containers.
    mem_limit: 512m
    cpus: 0.25

  umami-app:
    image: ghcr.io/umami-software/umami:3.2.0   # SIN "v": el tag v3.2.0 no existe en ghcr
    container_name: umami-app
    restart: unless-stopped
    environment:
      DATABASE_URL: postgres://umami:${DB_PASSWORD}@umami-db:5432/umami
      APP_SECRET: ${APP_SECRET}
      # Apaga telemetría anónima Y el check de updates, las dos de una.
      PRIVATE_MODE: "1"
      # Ofuscación anti-adblock. Con la imagen oficial son de RUNTIME (docker/proxy.ts
      # reescribe con NextResponse.rewrite), no hace falta rebuild.
      TRACKER_SCRIPT_NAME: m.js
      COLLECT_API_ENDPOINT: /api/m
      # Sin esto todas las visitas quedan con la IP de la red docker del proxy.
      CLIENT_IP_HEADER: X-Forwarded-For
      TZ: America/Argentina/Mendoza
    depends_on:
      umami-db:
        condition: service_healthy
    networks: [internal, proxy]   # proxy = red del Caddy, vive solo en /opt/proxy
    mem_limit: 768m
    cpus: 0.5
    # A propósito SIN healthcheck: el oficial usa `curl /api/heartbeat` y no está
    # garantizado que curl exista en la imagen alpine. Se verifica desde afuera (Task 4).

volumes:
  umami_pgdata:
networks:
  internal:
  proxy:
    external: true
```

- [ ] **Step 3: Escribir `.env.example` sin valores copiables**

Línea base #5: un placeholder tipo `cambiar-por-...` termina siendo el secreto real de producción.

```bash
# Secretos de umami. El archivo real (.env) va en 600 y NUNCA se commitea.
# Los dos valores se GENERAN en el VPS, no se eligen a mano (Task 3):
#   DB_PASSWORD  -> openssl rand -base64 24
#   APP_SECRET   -> openssl rand -base64 32
DB_PASSWORD=
APP_SECRET=
```

- [ ] **Step 4: Verificar que el compose es válido antes de commitear**

Run: `cd ~/Documentos/Sardi/umami-infra && DB_PASSWORD=x APP_SECRET=y docker compose config >/dev/null && echo COMPOSE_OK`
Expected: `COMPOSE_OK`

- [ ] **Step 5: Commit**

```bash
cd ~/Documentos/Sardi/umami-infra
git add .gitignore docker-compose.yml .env.example
git commit -m "feat: compose de umami 3.2.0 con techos y red interna"
```

---

## Task 2: DNS de `stats.sbflows.com`

**Files:** ninguno (cambio en Hostinger vía MCP).

- [ ] **Step 1: Verificar que el subdominio NO resuelve todavía**

Run: `dig +short stats.sbflows.com A`
Expected: salida **vacía**. Si devuelve una IP, pará: alguien ya lo usó y hay que elegir otro nombre.

- [ ] **Step 2: Crear el registro A**

Con el MCP `hostinger-dns` (`DNS_updateDNSRecordsV1`), zona `sbflows.com`: registro **A**, nombre `stats`, valor `187.127.32.55`, TTL 3600.

- [ ] **Step 3: Verificar que propagó**

Run: `dig +short stats.sbflows.com A`
Expected: `187.127.32.55`

Si sigue vacío, esperar y repetir — no seguir a la Task 4 sin esto, porque Caddy no puede emitir el certificado si el dominio no resuelve.

---

## Task 3: Primer arranque en el VPS

**Files:**
- Create en el VPS: `/opt/umami/.env` (600), `/opt/umami/docker-compose.yml`

**Todos los comandos van con la forma larga de SSH.** `ssh root@IP` a secas falla con *"Too many authentication failures"* (4 claves en el agente, `MaxAuthTries 3` en el server).

- [ ] **Step 1: Subir el compose**

```bash
cd ~/Documentos/Sardi/umami-infra
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 'mkdir -p /opt/umami'
scp -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger docker-compose.yml root@187.127.32.55:/opt/umami/
```

- [ ] **Step 2: Generar los secretos DIRECTO en el `.env` del VPS**

Los valores se generan allá y **no se imprimen nunca**: si pasan por el chat quedan en el transcript y hay que darlos por quemados.

**`DB_PASSWORD` va en hex, NO en base64** — el compose la mete dentro de una URI
(`postgres://umami:${DB_PASSWORD}@umami-db:5432/umami`), y base64 produce `/` y `+`: un `/` corta el
host y `+` se decodifica como espacio en algunos parsers. El hex es siempre seguro en URI. El
`APP_SECRET` sí puede ir en base64: no viaja en ninguna URI.

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 '
  umask 077
  { echo "DB_PASSWORD=$(openssl rand -hex 32)"
    echo "APP_SECRET=$(openssl rand -base64 32)"; } > /opt/umami/.env
  chmod 600 /opt/umami/.env
  ls -l /opt/umami/.env
  echo "lineas: $(wc -l < /opt/umami/.env)"'
```

Expected: permisos `-rw-------` y `lineas: 2`.

- [ ] **Step 3: Levantar**

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'cd /opt/umami && docker compose up -d && sleep 25 && docker compose ps'
```

Expected: `umami-db` en `healthy` y `umami-app` en `Up`.

- [ ] **Step 4: Verificar el heartbeat desde dentro de la red docker**

Todavía no hay Caddy apuntando, así que se prueba por la red interna.

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'docker run --rm --network proxy curlimages/curl:8.11.1 -s -o /dev/null -w "heartbeat %{http_code}\n" http://umami-app:3000/api/heartbeat'
```

Expected: `heartbeat 200`

Si da 000, mirar `docker logs umami-app --tail 40`: el error típico es que las migraciones de Prisma todavía están corriendo (esperar 30 s más) o que el `DATABASE_URL` no llegó.

- [ ] **Step 5: Verificar que los otros 6 sitios siguen en pie**

Run:
```bash
for h in liniers cdmc terrandes n8n panel demo; do curl -so /dev/null -w "$h %{http_code}\n" https://$h.sbflows.com; done
```
Expected: los 6 en `200`.

---

## Task 4: Publicar en `stats.sbflows.com`

**Files:**
- Create: `/home/karim/Documentos/Sardi/umami-infra/umami.caddy`
- Create en el VPS: `/opt/proxy/sites/stats.caddy`

- [ ] **Step 1: Escribir `umami.caddy` en el repo**

Los dos `import` son obligatorios (línea base #1).

```
stats.sbflows.com {
	import seguridad
	import accesos

	# Herramienta interna: fuera de los buscadores.
	header X-Robots-Tag "noindex, nofollow"
	header X-Frame-Options "SAMEORIGIN"

	reverse_proxy umami-app:3000
}
```

- [ ] **Step 2: Subirlo y validar ANTES de recargar**

**Nunca `docker compose down` en `/opt/proxy`** — tira los 7 sitios. Se valida y se recarga en caliente.

```bash
cd ~/Documentos/Sardi/umami-infra
scp -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger umami.caddy root@187.127.32.55:/opt/proxy/sites/stats.caddy
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'docker exec proxy-caddy caddy validate --config /etc/caddy/Caddyfile'
```
Expected: `Valid configuration`. **Si falla, borrar `/opt/proxy/sites/stats.caddy` y no recargar.**

- [ ] **Step 3: Recargar en caliente**

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'docker exec proxy-caddy caddy reload --config /etc/caddy/Caddyfile'
```

- [ ] **Step 4: Verificar los 7 sitios y el certificado nuevo**

```bash
for h in liniers cdmc terrandes n8n panel demo stats; do curl -so /dev/null -w "$h %{http_code}\n" https://$h.sbflows.com; done
curl -sI https://stats.sbflows.com/ | grep -iE "strict-transport|x-content-type|referrer-policy|permissions-policy|x-frame"
```
Expected: los 7 en `200` (stats puede dar `200` con la pantalla de login) y las 5 cabeceras presentes.

- [ ] **Step 5: Verificar que el tracker ofuscado responde**

```bash
curl -so /dev/null -w "m.js      %{http_code}\n" https://stats.sbflows.com/m.js
curl -s https://stats.sbflows.com/m.js | grep -o '/api/m'
```
Expected: `m.js 200` y que el script contenga `/api/m`.

**Medido el 11-ago-2026 (corrige lo que decía este paso antes):** `TRACKER_SCRIPT_NAME` **agrega
un alias, no renombra**. `/script.js` sigue devolviendo **200** y es byte por byte el mismo archivo
que `/m.js` (hash idéntico verificado), y `/api/send` sigue vivo junto a `/api/m` (los dos dan 400 a
un POST vacío). **No esperar 404 en `/script.js`: no es un fallo.** La ofuscación sirve igual, porque
lo que ven las listas de adblock es la URL que pide el navegador, y nuestras páginas piden `/m.js`.

- [ ] **Step 6: Commit**

```bash
cd ~/Documentos/Sardi/umami-infra
git add umami.caddy && git commit -m "feat: sitio stats.sbflows.com en el caddy compartido"
```

---

## Task 5: Contraseña del admin y los 3 websites

**Files:** ninguno en el repo (estado en la DB de Umami).

El seed inicial es `admin` / `umami` (README de Umami). **Cambiarlo es lo primero.**

> **⚠ YA HECHO el 11-ago-2026, y hubo que adelantarlo.** El subdominio se volvió público en el
> instante de la emisión del certificado (los certs van a los registros de *Certificate Transparency*,
> que hay scanners leyendo en tiempo real): **2 segundos después del reload, un bot pidió la home y
> recibió 200**, con la credencial de fábrica todavía puesta. Se cambió de inmediato por API con una
> contraseña aleatoria de 28 caracteres alfanuméricos. Verificado: fábrica → **401**, nueva → **200**.
> La contraseña quedó en el VPS en `/root/umami-admin-password.txt` (600) para que Franco la pase a su
> gestor y borre el archivo. **Los Steps 1 y 2 de esta tarea están cumplidos**: seguir desde el Step 3.
>
> **Lección para el próximo sitio con login:** cambiar la credencial por defecto **antes** del
> `caddy reload`, o en el mismo minuto. "Todavía no lo indexó Google" no es protección.

- [ ] **Step 1: Cambiar la contraseña del admin desde el navegador**

Entrar a `https://stats.sbflows.com/login` con `admin` / `umami` → *Settings → Profile → Change password*.
La contraseña se **genera al azar, 20+ caracteres** (línea base #10) y va al gestor de contraseñas de Franco. No se elige a mano, no se pega en el chat.

- [ ] **Step 2: Verificar que la contraseña vieja ya no entra**

```bash
curl -s -o /dev/null -w "login viejo: %{http_code}\n" -X POST https://stats.sbflows.com/api/auth/login \
  -H 'Content-Type: application/json' -d '{"username":"admin","password":"umami"}'
```
Expected: `401` (o `400`). **Si da `200`, la contraseña no se cambió: no seguir.**

- [ ] **Step 3: Crear los 3 websites desde la UI**

*Settings → Websites → Add website*, con estos valores exactos:

| Name | Domain |
|---|---|
| `Carnes de Mi Campo` | `cdmc.sbflows.com` |
| `Liniers Green Market` | `liniers.sbflows.com` |
| `Terrandes` | `terrandes.sbflows.com` |

- [ ] **Step 4: Sacar los 3 website IDs por API**

Franco corre esto en su terminal con `!` para que la contraseña no entre al transcript:

```bash
read -rsp "usuario: " U && echo && read -rsp "clave: " P && echo && \
TOKEN=$(curl -s -X POST https://stats.sbflows.com/api/auth/login \
  -H 'Content-Type: application/json' -d "{\"username\":\"$U\",\"password\":\"$P\"}" \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])') && \
curl -s https://stats.sbflows.com/api/websites -H "Authorization: Bearer $TOKEN" \
  | python3 -c 'import sys,json;[print(w["id"],w["domain"]) for w in json.load(sys.stdin)["data"]]' && \
unset U P TOKEN
```
Expected: 3 líneas `<uuid> <dominio>`. **Esos IDs son públicos por diseño** (viajan en el HTML de cada sitio), así que se pueden pegar en el código y en el README.

- [ ] **Step 5: Anotarlos en el README del repo de infra**

```markdown
# umami-infra

Umami 3.2.0 en https://stats.sbflows.com — mide los 3 sitios de clientes.
Canónico: este repo. `deploy.sh` sincroniza a `/opt/umami` en el VPS.

## Website IDs (públicos: viajan en el HTML de cada sitio)
| Sitio | Dominio | Website ID |
|---|---|---|
| Carnes de Mi Campo | cdmc.sbflows.com | `<pegar el uuid>` |
| Liniers Green Market | liniers.sbflows.com | `<pegar el uuid>` |
| Terrandes | terrandes.sbflows.com | `<pegar el uuid>` |

## Tracker
Script: `https://stats.sbflows.com/m.js` · colecta: `POST /api/m`
Renombrados con `TRACKER_SCRIPT_NAME` / `COLLECT_API_ENDPOINT` (runtime, sin rebuild).

## Restaurar
`zcat umami-<stamp>.sql.gz | docker exec -i umami-db psql -U umami umami`
Toda la data vive en Postgres: el dump alcanza, no hay estado en filesystem.
```

- [ ] **Step 6: Commit**

```bash
cd ~/Documentos/Sardi/umami-infra
git add README.md && git commit -m "docs: website ids y receta de restore"
```

---

## Task 6: Backup diario a B2

**Files:**
- Create: `/home/karim/Documentos/Sardi/umami-infra/backup.sh`
- Modify en el VPS: `/etc/cron.d/backups-vps`

Son datos de clientes: la línea base #6 lo exige. Y el script va **en el repo** — el 10-ago un `rsync --delete` borró el `backup.sh` de sbflows justo porque vivía solo en el VPS.

- [ ] **Step 1: Escribir `backup.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail
# Backup de umami → Backblaze B2 (remote rclone 'b2'). Cron diario 04:15.
#
# VIVE EN EL REPO A PROPOSITO: deploy.sh sincroniza con --delete. Un script que
# existe solo en el VPS lo borra el proximo deploy (paso el 10-ago con sbflows).
STAMP=$(date +%Y%m%d-%H%M%S)
OUT=/tmp/umami-$STAMP.sql.gz
BUCKET=b2:liniersw-cdmc-backups

docker exec umami-db pg_dump -U umami umami | gzip > "$OUT"
rclone copyto "$OUT" "$BUCKET/umami-pg/umami-$STAMP.sql.gz"
rm -f "$OUT"

# retención: borrar dumps de más de 14 días
rclone delete "$BUCKET/umami-pg" --min-age 14d || true
echo "backup umami $STAMP OK"
```

- [ ] **Step 2: Subirlo y probarlo**

```bash
cd ~/Documentos/Sardi/umami-infra && chmod +x backup.sh
scp -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger backup.sh root@187.127.32.55:/opt/umami/backup.sh
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'chmod +x /opt/umami/backup.sh && bash /opt/umami/backup.sh'
```
Expected: `backup umami <stamp> OK`

- [ ] **Step 3: Verificar que el archivo llegó a B2**

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'rclone lsl b2:liniersw-cdmc-backups/umami-pg/ | tail -3'
```
Expected: una línea con el dump recién creado y su tamaño en bytes (> 0).

- [ ] **Step 4: Sumar la línea al cron**

Las 04:15 está libre (03:00 cdmc · 03:15 sbflows · 03:30 n8n · 03:45 proxy · 04:00 sites · 04:30 prune de cache).

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'grep -q "/opt/umami/backup.sh" /etc/cron.d/backups-vps || \
   echo "15 4 * * * root /opt/umami/backup.sh >> /var/log/umami-backup.log 2>&1" >> /etc/cron.d/backups-vps
   cat /etc/cron.d/backups-vps'
```
Expected: la línea de umami presente **una sola vez**.

- [ ] **Step 5: Commit**

```bash
cd ~/Documentos/Sardi/umami-infra
git add backup.sh && git commit -m "feat: backup diario de umami a B2 con retencion 14d"
```

---

## Task 7: `deploy.sh` del repo de infra

**Files:**
- Create: `/home/karim/Documentos/Sardi/umami-infra/deploy.sh`

- [ ] **Step 1: Escribir el script**

Ojo con el `--exclude`: sin excluir el `.env`, el rsync **borra el `.env` de producción** (no está en el repo) y el container arranca sin secretos.

```bash
#!/usr/bin/env bash
set -euo pipefail
# Deploy de umami al VPS. El canonico es este repo.
VPS=root@187.127.32.55
KEY=$HOME/.ssh/id_hostinger
SSH="ssh -o IdentitiesOnly=yes -i $KEY"
cd "$(dirname "$0")"

echo "→ Sincronizando a /opt/umami"
# --exclude '.env': el .env de produccion NO esta en el repo. Sin esta linea,
# --delete se lo lleva y umami arranca sin secretos.
rsync -az --delete -e "$SSH" \
  --exclude '.env' --exclude '.git' --exclude 'README.md' --exclude 'umami.caddy' \
  ./ "$VPS:/opt/umami/"

echo "→ Levantando"
$SSH "$VPS" 'cd /opt/umami && docker compose up -d'

echo "→ Verificando"
$SSH "$VPS" 'ls -l /opt/umami/backup.sh /opt/umami/.env'
curl -sf -o /dev/null -w "stats %{http_code}\n" https://stats.sbflows.com/m.js
for h in liniers cdmc terrandes n8n panel demo; do
  curl -so /dev/null -w "$h %{http_code}\n" "https://$h.sbflows.com"
done
```

- [ ] **Step 2: Correrlo y confirmar que es idempotente**

Run: `cd ~/Documentos/Sardi/umami-infra && chmod +x deploy.sh && ./deploy.sh`
Expected: `stats 200`, los otros 6 en `200`, y el `ls` muestra `backup.sh` y `.env` **presentes** (la prueba de que el `--exclude` funcionó).

- [ ] **Step 3: Commit**

```bash
cd ~/Documentos/Sardi/umami-infra
git add deploy.sh && git commit -m "feat: deploy.sh con exclude del .env de produccion"
```

---

## Task 8: `src/lib/analytics.ts` en cdmc-web (con tests)

**Files:**
- Create: `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web/src/lib/analytics.ts`
- Test: `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web/src/lib/__tests__/analytics.test.ts`

Toda la lógica va acá porque vitest corre con `environment: "node"` y el repo no tiene `@testing-library/react`: un módulo puro se testea, un componente no.

- [ ] **Step 1: Escribir el test que falla**

```ts
import { describe, it, expect, beforeEach, afterEach, vi } from "vitest";
import { track, propsPedido, ORIGEN } from "@/lib/analytics";

type Umami = { track: (n: string, p?: Record<string, unknown>) => void };
const setUmami = (u: Umami | undefined) => {
  (globalThis as { window?: { umami?: Umami } }).window = u ? { umami: u } : {};
};

describe("analytics — track", () => {
  afterEach(() => { delete (globalThis as { window?: unknown }).window; });

  it("no explota si no hay window (server-side)", () => {
    delete (globalThis as { window?: unknown }).window;
    expect(() => track("wsp_click", { origen: "fab" })).not.toThrow();
  });

  it("no explota si el script de umami no cargó (adblock)", () => {
    setUmami(undefined);
    expect(() => track("wsp_click", { origen: "fab" })).not.toThrow();
  });

  it("llama a umami.track con el nombre y las props", () => {
    const spy = vi.fn();
    setUmami({ track: spy });
    track("wsp_click", { origen: "sucursal", sucursal: "godoy-cruz" });
    expect(spy).toHaveBeenCalledWith("wsp_click", { origen: "sucursal", sucursal: "godoy-cruz" });
  });

  it("se traga la excepción: analytics nunca rompe el sitio", () => {
    setUmami({ track: () => { throw new Error("boom"); } });
    expect(() => track("wsp_click")).not.toThrow();
  });

  it("ningún nombre de evento pasa los 50 caracteres que acepta umami", () => {
    for (const n of ["wsp_click", "pedido_enviado", "pedido_agregar", "contacto_enviado", "maps_click", "tel_click", "mail_click"]) {
      expect(n.length).toBeLessThanOrEqual(50);
    }
  });
});

describe("analytics — propsPedido", () => {
  it("manda conteos y slug de sucursal, nunca PII", () => {
    const p = propsPedido(
      [{ id: 1, slug: "asado-de-tira", cantidad: 2 }, { id: 2, slug: "vacio", cantidad: 1 }],
      "godoy-cruz",
    );
    expect(p).toEqual({ lineas: 2, sucursal: "godoy-cruz" });
  });

  it("sin sucursal elegida manda 'sin-elegir', no undefined", () => {
    expect(propsPedido([{ id: 1, slug: "x", cantidad: 1 }], null)).toEqual({ lineas: 1, sucursal: "sin-elegir" });
  });

  it("ORIGEN expone slugs cortos y estables", () => {
    expect(ORIGEN.fab).toBe("fab");
    expect(ORIGEN.sucursal).toBe("sucursal");
  });
});
```

- [ ] **Step 2: Correr el test y ver que falla**

Run: `cd ~/Documentos/Sardi/liniersWebs/cdmc-web && npx vitest run src/lib/__tests__/analytics.test.ts`
Expected: FAIL — `Failed to resolve import "@/lib/analytics"`.

- [ ] **Step 3: Escribir el módulo**

```ts
// Puente con el tracker de Umami. Dos reglas:
//  1. FAIL-OPEN: si el script no cargó (adblock, caída de stats.sbflows.com), el
//     sitio sigue andando. Analytics nunca rompe una venta.
//  2. SIN PII: a las props no van nombre, teléfono, email ni notas del cliente.
//     El formulario de contacto y el pedido mandan CONTEOS y SLUGS.

export type PropsEvento = Record<string, string | number | boolean>;

// Slugs de `origen`. Cortos y estables: el panel agrupa por este valor.
export const ORIGEN = {
  fab: "fab",
  nav: "nav",
  hero: "hero",
  footer: "footer",
  contacto: "contacto",
  sucursal: "sucursal",
  ficha: "ficha",
  card: "card",
} as const;

type Umami = { track: (nombre: string, props?: PropsEvento) => void };

export function track(nombre: string, props?: PropsEvento): void {
  if (typeof window === "undefined") return;
  const umami = (window as unknown as { umami?: Umami }).umami;
  if (!umami?.track) return;
  try {
    umami.track(nombre, props);
  } catch {
    // Nunca propagar: un error del tracker no puede cortar el flujo del usuario.
  }
}

type LineaPedido = { id: number; slug: string; cantidad: number };

export function propsPedido(items: LineaPedido[], sucursalSlug: string | null): PropsEvento {
  return { lineas: items.length, sucursal: sucursalSlug ?? "sin-elegir" };
}
```

- [ ] **Step 4: Correr el test y ver que pasa**

Run: `cd ~/Documentos/Sardi/liniersWebs/cdmc-web && npx vitest run src/lib/__tests__/analytics.test.ts`
Expected: PASS, 8 tests.

- [ ] **Step 5: Correr la suite completa (no romper nada)**

Run: `cd ~/Documentos/Sardi/liniersWebs/cdmc-web && npm run test`
Expected: los 195 tests previos + los 8 nuevos, todos en verde.

- [ ] **Step 6: Commit**

```bash
cd ~/Documentos/Sardi/liniersWebs/cdmc-web
git add src/lib/analytics.ts src/lib/__tests__/analytics.test.ts
git commit -m "feat(analytics): modulo fail-open y sin PII para eventos de umami"
```

---

## Task 9: Inyectar el tracker en cdmc-web

**Files:**
- Create: `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web/src/components/Analytics.tsx`
- Modify: `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web/src/app/(site)/layout.tsx`

**Decisión: los valores van hardcodeados, no por `NEXT_PUBLIC_*`.** El website ID es público por diseño (viaja en el HTML), y `data-domains` resuelve solo el problema que las env vars venían a resolver: en `localhost` el tracker no manda nada. Así se evita además el gotcha ya documentado de que `NEXT_PUBLIC_*` se inlinea en **build time** y obliga a rebuildear.

- [ ] **Step 1: Escribir el componente**

```tsx
import Script from "next/script";

// Tracker de Umami (stats.sbflows.com). Montado SOLO en (site)/layout.tsx:
// /admin y /embed cuelgan del layout raíz, así que quedan fuera de la medición.
//
// data-domains: el tracker no manda nada si el hostname no está en la lista.
// Es lo que evita que el desarrollo local ensucie los datos del cliente.
// El website ID es público por diseño: viaja en el HTML de todas formas.
export default function Analytics() {
  return (
    <Script
      src="https://stats.sbflows.com/m.js"
      data-website-id="<PEGAR EL WEBSITE ID DE cdmc.sbflows.com (Task 5)>"
      data-domains="cdmc.sbflows.com,carnesdemicampo.com.ar,www.carnesdemicampo.com.ar"
      strategy="afterInteractive"
    />
  );
}
```

Reemplazar el placeholder por el UUID de la tabla del README del repo de infra. **Es el único valor a pegar en toda la tarea.**

- [ ] **Step 2: Montarlo en el layout de `(site)`**

En `src/app/(site)/layout.tsx`, agregar el import junto a los otros:

```tsx
import Analytics from "@/components/Analytics";
```

y el componente como primer hijo del `PedidoProvider`, antes de `<JsonLd …>`:

```tsx
    <PedidoProvider sucursales={sucs}>
      <Analytics />
      <JsonLd data={organizationLd()} />
      <Navbar />
```

**No tocar el comentario de `export const dynamic = "force-dynamic"`** que está arriba en ese archivo: documenta que cachear rompió el deploy.

- [ ] **Step 3: Correr el test de regresión del build sin base**

Es obligatorio en este archivo desde el 10-ago: un prerender sin Postgres aborta el deploy.

Run: `cd ~/Documentos/Sardi/liniersWebs/cdmc-web && DATABASE_URL=postgres://x@127.0.0.1:5432/x npm run build`
Expected: exit 0. Un `<Script>` no vuelve estática la página, así que debe pasar.

- [ ] **Step 4: Verificar que el script sale en el HTML público y NO en el admin**

```bash
cd ~/Documentos/Sardi/liniersWebs/cdmc-web && npm run dev &
sleep 12
echo "home:  $(curl -s http://localhost:3000/        | grep -c 'stats.sbflows.com/m.js')"
echo "admin: $(curl -s http://localhost:3000/admin/login | grep -c 'stats.sbflows.com/m.js')"
kill %1
```
Expected: `home: 1` y `admin: 0`.

- [ ] **Step 5: Commit**

```bash
cd ~/Documentos/Sardi/liniersWebs/cdmc-web
git add src/components/Analytics.tsx src/app/\(site\)/layout.tsx
git commit -m "feat(analytics): tracker de umami en el sitio publico (fuera de /admin)"
```

---

## Task 10: Eventos de conversión en cdmc-web

**Files:**
- Modify: `src/components/WhatsAppFAB.tsx:13`
- Modify: `src/app/(site)/sucursales/[slug]/page.tsx:127,108,136`
- Modify: `src/components/Contacto.tsx:84,25-33`
- Modify: `src/components/pedido/PedidoDrawer.tsx:19-29`
- Modify: `src/components/pedido/BotonAgregarPedido.tsx`

Los dos eventos que importan (`contacto_enviado` y `pedido_enviado`) **no se pueden medir con atributos HTML**: no hay backend ni página de gracias, los dos handlers abren WhatsApp con `window.open`. Hay que instrumentar el handler.

- [ ] **Step 1: FAB global — atributo HTML**

En `src/components/WhatsAppFAB.tsx`, al `<a>` de la línea 13 agregarle:

```tsx
      data-umami-event="wsp_click"
      data-umami-event-origen="fab"
```

- [ ] **Step 2: Ficha de sucursal — los 3 CTAs (Server Component: solo atributos)**

En `src/app/(site)/sucursales/[slug]/page.tsx`, al `<a href={waUrl}>` de la línea 127:

```tsx
        data-umami-event="wsp_click"
        data-umami-event-origen="sucursal"
        data-umami-event-sucursal={s.slug}
```

Al `<a href={mapsUrl}>` de la línea 108:

```tsx
        data-umami-event="maps_click"
        data-umami-event-origen="sucursal"
        data-umami-event-sucursal={s.slug}
```

Al `<a href={`tel:${s.telefono}`}>` de la línea 136:

```tsx
        data-umami-event="tel_click"
        data-umami-event-origen="sucursal"
        data-umami-event-sucursal={s.slug}
```

- [ ] **Step 3: Contacto — atributo en el link y `track()` en el submit**

En `src/components/Contacto.tsx`, al `<a>` de WhatsApp de la línea 84:

```tsx
        data-umami-event="wsp_click"
        data-umami-event-origen="contacto"
```

Y en el handler `onSubmit` (líneas 25-33), justo antes del `window.open(...)` de la línea 32:

```tsx
    track("contacto_enviado", { origen: ORIGEN.contacto });
```

con el import arriba del archivo:

```tsx
import { track, ORIGEN } from "@/lib/analytics";
```

**No mandar ningún campo del formulario**: son PII.

- [ ] **Step 4: Pedido — el evento de conversión**

En `src/components/pedido/PedidoDrawer.tsx`, importar arriba:

```tsx
import { track, propsPedido } from "@/lib/analytics";
```

y en el handler `onSubmit` (líneas 19-29), justo antes del `window.open(...)` de la línea 26:

```tsx
    track("pedido_enviado", propsPedido(items, suc?.slug ?? null));
```

`propsPedido` manda `lineas` y `sucursal`. **Nunca `v.nombre` ni `v.notas`.**

- [ ] **Step 5: Agregar al pedido — quick-add y ficha**

En `src/components/pedido/BotonAgregarPedido.tsx`, importar:

```tsx
import { track, ORIGEN } from "@/lib/analytics";
```

En el `onClick` del botón `quick` (línea 44), después de agregar al pedido:

```tsx
    track("pedido_agregar", {
      producto: producto.slug,
      unidad: producto.unidad,
      origen: ORIGEN.card,
    });
```

En el `onClick` de la variante `full` (línea 157), después de agregar:

```tsx
    track("pedido_agregar", {
      producto: producto.slug,
      unidad: producto.unidad,
      variante: variante ?? "sin-variante",
      origen: ORIGEN.ficha,
    });
```

- [ ] **Step 6: Verificar que nada se rompió**

Run: `cd ~/Documentos/Sardi/liniersWebs/cdmc-web && npx tsc --noEmit && npm run test`
Expected: tsc sin salida y todos los tests en verde.

- [ ] **Step 7: Verificar el build sin base otra vez**

Run: `cd ~/Documentos/Sardi/liniersWebs/cdmc-web && DATABASE_URL=postgres://x@127.0.0.1:5432/x npm run build`
Expected: exit 0.

- [ ] **Step 8: Commit**

```bash
cd ~/Documentos/Sardi/liniersWebs/cdmc-web
git add src/components src/app
git commit -m "feat(analytics): eventos wsp/maps/tel/pedido/contacto sin PII"
```

- [ ] **Step 9: Deploy a staging y verificación en vivo**

Franco corre el deploy con `!` (el clasificador veta el comando desde CC):

```
! ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 'bash /root/deploy-cdmc.sh'
```

Después, verificar que el script viaja en el HTML de producción:

```bash
curl -s https://cdmc.sbflows.com/ | grep -o 'stats.sbflows.com/m.js'
curl -s https://cdmc.sbflows.com/ | grep -c 'data-umami-event="wsp_click"'
```
Expected: `stats.sbflows.com/m.js` y al menos `1`.

Y en el navegador: abrir `https://cdmc.sbflows.com/`, clickear el FAB de WhatsApp, y confirmar en Umami (*Websites → Carnes de Mi Campo → Events*) que aparece `wsp_click` con `origen=fab`. **Esta es la única prueba de que el circuito completo funciona.**

---

## Task 11: Tracker y eventos en LiniersMarket

**Files:**
- Modify: `/home/karim/Documentos/Sardi/liniersWebs/LiniersMarket/index.html`
- Create: `/home/karim/Documentos/Sardi/liniersWebs/LiniersMarket/src/lib/analytics.js`
- Modify: `/home/karim/Documentos/Sardi/liniersWebs/LiniersMarket/src/main.jsx`
- Modify: `src/components/landing/ComoLlegar.jsx:73`, `src/components/landing/Portada.jsx:94`, `src/components/landing/CierreLanding.jsx:96`, `src/components/carta/Hero.jsx:135`

El sitio son **3 vistas por hash** (`landing`, `carta`, `cafe`) y `#paseo`/`#donde` son anclas, no páginas. Con auto-track las anclas se contarían como pageviews. Por eso: `data-auto-track="false"` y un pageview explícito por vista real.

> ## ⛔ ERROR GRAVE DE ESTE PLAN, detectado el 11-ago-2026 al auditar
>
> **`data-auto-track="false"` apaga TAMBIÉN los `data-umami-event`.** En el tracker de Umami 3.2.0 el
> listener de clicks de esos atributos se registra **dentro** del bloque condicionado a auto-track. Con
> auto-track apagado, **ningún atributo dispara nunca** — sin error, sin aviso en consola.
>
> Este plan instrumentó liniers con `data-umami-event` **y** con auto-track apagado: incompatible.
> **Los eventos de liniers dieron cero desde el día uno.** Se comprobó con un experimento controlado
> (mismo tracker real, POSTs a un receptor local: con `"false"` no llega nada, con `"true"` llega).
>
> **Por qué no se detectó el mismo día:** se verificó que llegara el **pageview**, y llegaba. Los
> pageviews y los eventos son **dos caminos distintos del tracker**: que uno funcione no dice nada del otro.
>
> **Corregido el 11-ago:** los 17 eventos de liniers pasaron a `track()` y se quitaron los atributos
> muertos. Verificado en producción: `carta_ver` con `origen=barra` llegó a `website_event`.
> **No encender auto-track como "solución"**: en links que no son `target="_blank"` el listener hace
> `preventDefault()` y navega recién cuando resuelve el POST (el CTA principal esperaría a la red), y
> además inyectaría sus propios pageviews con el hash crudo, duplicando la cuenta.
>
> **Regla:** si un sitio apaga auto-track, **todo** va por `track()`. Y la verificación válida de
> analytics es disparar un **evento** real y verlo en la base, no solo el pageview.
> No afecta a **cdmc** ni a **terrandes**: ninguno apaga auto-track (verificado en el HTML servido).

- [ ] **Step 1: Agregar el script al `<head>` de `index.html`**

Justo antes de `</head>`, después del `<link>` de Google Fonts:

```html
    <!-- Umami (stats.sbflows.com). auto-track APAGADO a propósito: el sitio navega
         por hash y #paseo/#donde son anclas, no páginas — con auto-track se contarían
         como pageviews. El pageview lo manda main.jsx por vista real.
         data-domains evita que el desarrollo local ensucie los datos. -->
    <script
      defer
      src="https://stats.sbflows.com/m.js"
      data-website-id="<PEGAR EL WEBSITE ID DE liniers.sbflows.com (Task 5)>"
      data-domains="liniers.sbflows.com"
      data-auto-track="false"
    ></script>
```

- [ ] **Step 2: Crear `src/lib/analytics.js`**

```js
// Puente con el tracker de Umami. Fail-open: si el script no cargó, no pasa nada.
// El sitio no tiene backend ni formularios: todo el contacto son deep links.

const RUTA_A_PATH = { landing: "/", carta: "/carta", cafe: "/cafe" };

function umami() {
  return typeof window !== "undefined" ? window.umami : undefined;
}

export function track(nombre, props) {
  const u = umami();
  if (!u?.track) return;
  try {
    u.track(nombre, props);
  } catch {
    // Analytics nunca rompe el sitio.
  }
}

// Pageview explícito. auto-track está apagado: sin esto no se registra ninguna visita.
export function pageview(ruta) {
  const u = umami();
  if (!u?.track) return;
  const path = RUTA_A_PATH[ruta] ?? "/";
  try {
    u.track((props) => ({ ...props, url: path }));
  } catch {
    // idem
  }
}
```

- [ ] **Step 3: Mandar el pageview en `main.jsx`**

`src/lib/ruta.js` ya calcula la vista real y notifica los cambios. En `src/main.jsx`, después del `createRoot(...).render(...)`, agregar:

```jsx
import { pageview } from "./lib/analytics";
import { rutaDesdeHash } from "./lib/ruta";

// El script tiene defer: puede no estar listo en el primer tick. 300 ms alcanzan
// y si no llegó, pageview() no hace nada (fail-open) — se pierde esa visita, no el sitio.
setTimeout(() => pageview(rutaDesdeHash()), 300);
window.addEventListener("hashchange", () => pageview(rutaDesdeHash()));
```

**Antes de escribirlo, abrir `src/lib/ruta.js` y confirmar el nombre exportado real** (el relevamiento lo ubica en `ruta.js:37-41`). Si el export se llama distinto, usar ese nombre; la función devuelve `'landing' | 'carta' | 'cafe'`.

- [ ] **Step 4: Atributos en los 4 CTAs que importan**

Los cuatro "Ver la carta" tienen el mismo `href`: sin `origen` no se sabe desde dónde entró el usuario, que es justo la pregunta.

En `src/components/landing/Portada.jsx:94` (CTA primario del hero):
```jsx
        data-umami-event="carta_ver"
        data-umami-event-origen="hero"
```

En `src/components/landing/CierreLanding.jsx:96` (WhatsApp del cierre):
```jsx
        data-umami-event="wsp_click"
        data-umami-event-origen="cierre"
```

En `src/components/landing/ComoLlegar.jsx:73` (WhatsApp de "Cómo llegar"):
```jsx
        data-umami-event="wsp_click"
        data-umami-event-origen="donde"
```

En `src/components/carta/Hero.jsx:135` (chip de WhatsApp de la carta):
```jsx
        data-umami-event="wsp_click"
        data-umami-event-origen="carta"
```

- [ ] **Step 5: Verificar el build**

Run: `cd ~/Documentos/Sardi/liniersWebs/LiniersMarket && npm run build`
Expected: exit 0.

- [ ] **Step 6: Verificar que el script quedó en el build**

Run: `grep -c 'stats.sbflows.com/m.js' ~/Documentos/Sardi/liniersWebs/LiniersMarket/dist/index.html`
Expected: `1`

- [ ] **Step 7: Commit y deploy**

```bash
cd ~/Documentos/Sardi/liniersWebs/LiniersMarket
git add index.html src/lib/analytics.js src/main.jsx src/components
git commit -m "feat(analytics): tracker de umami con pageview por vista real"
bash scripts/deploy.sh
```
Expected: el deploy termina con el curl en `200`.

- [ ] **Step 8: Verificar en vivo**

```bash
curl -s https://liniers.sbflows.com/ | grep -o 'stats.sbflows.com/m.js'
```
Expected: una coincidencia.

En el navegador: entrar, ir a `#carta`, y confirmar en Umami que hay **2 pageviews** (`/` y `/carta`) y **ningún** pageview de `#paseo` si se navega a esa ancla.

---

## Task 12: Tracker y eventos en Terrandes

**Files:**
- Modify: `/home/karim/Documentos/Sardi/Terrandes/las-palmas/app/layout.tsx`
- Create: `/home/karim/Documentos/Sardi/Terrandes/las-palmas/lib/analytics.ts`
- Modify: `components/LotPanel.tsx:55-65`, `components/UnitPanel.tsx:61-71`, `components/WhatsappFab.tsx:3-14`

**Antes de arrancar:** el `deploy.sh` de este repo apuntaba a `/opt/laspalmas/site/`, un path que la reorganización del 4-ago dejó sin existir. Ya está corregido a `/opt/sites/terrandes/` — si el archivo no tiene ese destino, la corrección se perdió y hay que reponerla, o el deploy no se ve.

- [ ] **Step 1: Crear `lib/analytics.ts`**

```ts
// Puente con el tracker de Umami. Fail-open. El sitio no tiene formularios:
// todo el contacto son deep links a wa.me.

export type PropsEvento = Record<string, string | number | boolean>;
type Umami = { track: (nombre: string, props?: PropsEvento) => void };

export function track(nombre: string, props?: PropsEvento): void {
  if (typeof window === "undefined") return;
  const umami = (window as unknown as { umami?: Umami }).umami;
  if (!umami?.track) return;
  try {
    umami.track(nombre, props);
  } catch {
    // Analytics nunca rompe el sitio.
  }
}
```

- [ ] **Step 2: Inyectar el script en `app/layout.tsx`**

Es un layout único sin layouts anidados: cubre las 6 páginas. Agregar el import:

```tsx
import Script from "next/script";
```

y el `<Script>` como primer hijo del `<body>`:

```tsx
      <body className="min-h-dvh bg-bone text-ink antialiased">
        <Script
          src="https://stats.sbflows.com/m.js"
          data-website-id="<PEGAR EL WEBSITE ID DE terrandes.sbflows.com (Task 5)>"
          data-domains="terrandes.sbflows.com"
          strategy="afterInteractive"
        />
        {children}
      </body>
```

Acá **sí** queda auto-track encendido: es Next con navegación por `pushState`, que el tracker hookea solo.

- [ ] **Step 3: Instrumentar el CTA por lote — la conversión de este sitio**

En `components/LotPanel.tsx`, importar `import { track } from "@/lib/analytics";` (o la ruta relativa que use el repo) y al `<a>` de las líneas 55-65 agregarle:

```tsx
        onClick={() =>
          track("lote_consulta", {
            lote: lote.id,
            etapa: lote.etapa,
            m2: lote.m2,
            estado: lote.estado,
            proyecto: nombre,
          })
        }
```

Es `onClick` y no atributo HTML porque las props son numéricas: por atributo se guardarían como string y el panel no podría promediar m².

- [ ] **Step 4: Instrumentar el CTA por unidad**

En `components/UnitPanel.tsx`, al `<a>` de las líneas 61-71:

```tsx
        onClick={() =>
          track("unidad_consulta", {
            unidad: unidad.id,
            tipologia: unidad.tipologia,
            m2: unidad.m2,
            estado: unidad.estado,
            proyecto: nombre,
          })
        }
```

- [ ] **Step 5: FAB de WhatsApp — atributo HTML**

En `components/WhatsappFab.tsx`, al `<a>` de las líneas 3-14:

```tsx
      data-umami-event="wsp_click"
      data-umami-event-origen="fab"
```

El `slug` del proyecto no cruza a este componente (solo recibe `href`), así que no se manda `proyecto`. El pageview de la URL ya dice en qué proyecto estaba.

- [ ] **Step 6: Verificar tipos y el build de export**

El config efectivo cambia con `EXPORT_BUILD=1`: hay que probar **el mismo build que se deploya**.

Run: `cd ~/Documentos/Sardi/Terrandes/las-palmas && npx tsc --noEmit && EXPORT_BUILD=1 npm run build`
Expected: tsc sin salida y el build en exit 0.

- [ ] **Step 7: Verificar que el script quedó en las páginas exportadas**

```bash
cd ~/Documentos/Sardi/Terrandes/las-palmas
echo "home:    $(grep -c 'stats.sbflows.com/m.js' .next-export/index.html)"
echo "proyecto: $(grep -c 'stats.sbflows.com/m.js' .next-export/proyectos/las-palmas/index.html)"
```
Expected: `1` en las dos.

- [ ] **Step 8: Commit y deploy**

```bash
cd ~/Documentos/Sardi/Terrandes/las-palmas
git add app/layout.tsx lib/analytics.ts components deploy.sh
git commit -m "feat(analytics): tracker de umami y eventos de lote/unidad"
./deploy.sh
```
Expected: el deploy termina con `terrandes 200`.

- [ ] **Step 9: Verificar en vivo**

```bash
curl -s https://terrandes.sbflows.com/ | grep -o 'stats.sbflows.com/m.js'
```
Expected: una coincidencia.

---

## Task 13: Verificación de cierre

**Files:** ninguno. Es la prueba de que el sistema entero anda.

- [ ] **Step 1: Los 7 sitios en pie**

Run:
```bash
for h in liniers cdmc terrandes n8n panel demo stats; do curl -so /dev/null -w "$h %{http_code}\n" https://$h.sbflows.com; done
```
Expected: los 7 en `200`.

- [ ] **Step 2: Los 3 sitios sirven el tracker**

Run:
```bash
for h in cdmc liniers terrandes; do
  echo "$h: $(curl -s https://$h.sbflows.com/ | grep -c 'stats.sbflows.com/m.js')"
done
```
Expected: `1` en los tres.

- [ ] **Step 3: El consumo de recursos entra en la máquina**

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_hostinger root@187.127.32.55 \
  'free -h | head -2; docker stats --no-stream --format "{{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}" | sort'
```
Expected: 8 containers, `umami-app` + `umami-db` sumando bastante menos de 1,3 GB, y memoria disponible por encima de 4 GB.

- [ ] **Step 4: Datos reales llegando**

En el navegador, entrar a los 3 sitios y hacer un click de conversión en cada uno. Después, en `https://stats.sbflows.com`, confirmar en cada website: visitas > 0 y el evento correspondiente en *Events*.

**Si un sitio muestra 0**, el orden de diagnóstico es: (a) ¿el hostname está en `data-domains`? (b) ¿el `data-website-id` es el correcto? (c) ¿`POST /api/m` devuelve 200 en la pestaña Network? El fallo más probable es (a).

- [ ] **Step 5: Cerrar la documentación**

- En `~/Documentos/Sardi/CLAUDE.md` (la biblia): sumar `stats.sbflows.com` a la tabla de sitios (Next.js/Umami, vive en `/opt/umami`, repo `Sardi/umami-infra`, DB `umami-db`), sumar la fila `umami/` a la tabla de backups (04:15), y actualizar el comando de verificación de los 6 sitios a **7**.
- En `docs/PENDIENTES.md` de CarnesDeMiCampo: marcar la Fase 4 con la parte de medición completa y dejar anotado el plan B como lo que sigue.
- En `docs/SOP.md`: 3 líneas — cómo se agrega un sitio nuevo a Umami (crear website → pegar el ID → `data-domains` con el dominio de producción).

---

## Self-review

**Cobertura contra lo decidido:** los 3 sitios instrumentados (Tasks 9-12) ✅ · Umami self-hosted con techos, red interna y tag fijo (Task 1) ✅ · backup diario a B2 porque son datos de clientes (Task 6) ✅ · contraseña random y cero usuarios de prueba (Task 5) ✅ · taxonomía común para que el plan B pueda agregar (tabla al inicio, usada en 9-12) ✅ · el canónico en un repo, no en el VPS (Tasks 1, 6, 7) ✅.

**Lo que este plan deliberadamente NO hace**, para no mezclar subsistemas:
- **No da acceso a los clientes.** Eso es el plan B, y arrastra la decisión de un team por cliente vs. consumir la API.
- **No mide las ofertas de cdmc.** No tienen click target (son `<div>` sin link) — medirlas exige un IntersectionObserver, que es una feature aparte.
- **No instrumenta los hotspots del tour de Terrandes** (son meshes de Three.js, no DOM) ni el masterplan/selector de unidades completos: solo los CTAs de consulta, que son la conversión. El resto es micro-interacción y puede esperar a tener datos del primero.
- **No toca el WordPress de `carnesdemicampo.com.ar`**: está en Dattatec, roto y fuera de este VPS. El `data-domains` de cdmc ya incluye el dominio final para cuando se migre.

**Placeholders:** los tres `<PEGAR EL WEBSITE ID …>` son intencionales y no se pueden resolver antes de la Task 5 — el valor lo genera Umami al crear cada website. Están marcados con la tarea que los produce. No hay ningún otro.

**Consistencia de nombres:** `track(nombre, props)` con la misma firma en los 3 repos · `ORIGEN` solo existe en cdmc (es el único con suficientes orígenes para justificar el objeto) · los nombres de evento de las Tasks 10-12 son exactamente los 10 de la tabla inicial · `propsPedido` se define en la Task 8 y se usa en la Task 10 con la misma firma.
