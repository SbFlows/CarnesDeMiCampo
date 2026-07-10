# Spec — Rediseño Web Carnes de Mi Campo

**Fecha:** 2026-07-10 · **Estado:** aprobado por Franco
**Base:** spec comercial firmada + decisiones de brainstorming de esta sesión.
**Referencia visual:** prototipo aprobado en carnesdemicampo.vercel.app — se evoluciona, no se rediseña de cero.

## 1. Alcance

**Incluye:** 6 sucursales (mapa, dirección, horarios, wa.me por local), catálogo por categorías (vacuno, cerdo, pollo, achuras, embutidos) sin precios con botón "Consultar" → wa.me con mensaje prearmado, carrusel de ofertas 9:16 gestionado desde panel, historia/proceso productivo editable, SEO local, panel admin (2-3 usuarios), módulo de estadísticas 100% custom.

**Excluye (confirmado):** precios públicos, carrito, pagos, pedidos, blog, agente IA, integración POS, feed Instagram embebido. El carrito/pedidos del prototipo **se elimina por completo** — el repo nuevo nace limpio según spec; si llega Etapa 2 se desarrolla desde cero o se rescata del repo viejo.

**Repositorio:** el sitio nuevo vive en un **repo Git nuevo** (GitHub privado, ej. `cdmc-web`) conectado a Dokploy para auto-deploy. Este repo (`CarnesDeMiCampo`) queda como prototipo de referencia visual y fuente de componentes a portar.

## 2. Infraestructura

- **VPS Hostinger KVM 2** (id 1782202, 2 vCPU / 8 GB / 100 GB NVMe, Ubuntu 24.04, IP 187.127.32.55, datacenter Campinas-Brasil ~50 ms desde Mendoza). Uso **multi-cliente**: base para futuros sitios de liniersWebs.
- **El VPS NO está vacío:** ya corre un stack productivo `n8n` + `Caddy` (proyecto compose en `/opt/n8n/`) que ocupa 80/443 y sirve `n8n.sbflows.com`, `demo.sbflows.com`, `terrandes.sbflows.com`. **Decisión (Opción A): no se instala Dokploy** — se reutiliza el **Caddy existente** como reverse-proxy compartido. Nada del n8n se toca.
- **Patrón de despliegue:** cada sitio = su propio stack Docker Compose en `/opt/<cliente>/` (app + Postgres), unido a la red externa **`n8n_default`** para que Caddy lo alcance por nombre. Se agrega un bloque al `/opt/n8n/Caddyfile` (`<sub>.sbflows.com → reverse_proxy <cliente>-app:3000`) y `caddy reload`. HTTPS automático vía Let's Encrypt (igual que los demás). CDMC = `/opt/cdmc/`, contenedor `cdmc-app`.
- **Entornos:** `staging` en **`cdmc.sbflows.com`** (con `noindex`, para rondas de revisión) y `production` (dominio del cliente). Deploy por script `git pull + docker compose up -d --build` (opcional: webhook de GitHub).
- **PostgreSQL 17** en contenedor del stack CDMC (red interna, sin puerto expuesto). Backup diario por **cron**: `pg_dump | gzip` → **Backblaze B2** vía `rclone` (S3-compatible), retención por script. Uploads (dir del volumen) también sincronizados a B2 con `rclone`. Snapshot Hostinger antes de cambios grandes. Upgrade a pgBackRest solo si la DB crece a varios GB.
- **Firewall Hostinger** `liniersWebs-base` (id 326479) activo y sincronizado: permite 22/80/443, resto default-deny. Verificado que los únicos puertos expuestos son esos tres.
- **Cloudflare free** delante del dominio real en go-live: CDN (PoPs Bs As/Córdoba/Neuquén), TLS, DDoS, headers de geolocalización para analytics. **UptimeRobot** free para monitoreo.
- **Go-live:** el dominio es del cliente (DonWeb), no se transfiere. Verificar/replicar registros **MX antes de tocar DNS**. Bajar TTL días antes; cutover = apuntar el dominio a Cloudflare → proxy al VPS, y agregar su bloque al Caddyfile. Cero downtime (staging y prod son el mismo build).

## 3. Stack (versiones verificadas 2026-07-10)

| Capa | Elección | Versión | Nota |
|---|---|---|---|
| Framework | Next.js App Router | 16.2.x | Turbopack default; `output: "standalone"` |
| UI | React / Tailwind | 19.2.x / 4.3.x | Se portan tokens del prototipo (`@theme` en CSS) |
| ORM | Drizzle + drizzle-kit | 0.45.2 / 0.31.x | **No usar el RC 1.0** |
| Driver | postgres (porsager) | 3.4.x | |
| Auth | better-auth | 1.6.x | Lucia deprecada; Auth.js v5 sigue en beta — no usar |
| Imágenes | sharp | 0.35.x | Instalar explícito en el runner Docker (módulo nativo) |
| Mapas | maplibre-gl + react-map-gl | 5.24.x / 8.1.x | Import `react-map-gl/maplibre`; wrapper `'use client'` + dynamic `ssr:false` |
| Animación | motion | 12.x | Ya usado en prototipo |
| Forms | react-hook-form | 7.7x | Ya usado en prototipo |

**Gotchas de deploy:** Dockerfile multi-stage copiando `public/` y `.next/static` a mano; uploads **jamás** a `public/` en runtime (standalone la congela en build) → volumen externo (`/app/uploads` montado) servido con cache inmutable; ISR file-based alcanza (instancia única); permisos del user `nextjs` sobre `.next/cache`.

## 4. Modelo de datos

- `categorias` — nombre, slug, orden, activa.
- `productos` — **sin precio**: nombre, slug, categoria_id, imagen, badge, descripción, cocción/métodos, historia, pro_tip, cut_id (diagrama vaca), destacado, activo, orden.
- `sucursales` — nombre, slug, dirección, ciudad, teléfono, **whatsapp propio**, horarios estructurados (JSON por día), lat/lng, activa, orden.
- `ofertas` — independiente de productos: imagen, título opcional (alt/listado), `vigente_desde` opcional, `vigente_hasta` **manual** (default sugerido +7 días, editable), `destacada` (única), orden, activa.
- `bloques_nosotros` — bloques texto+imagen reordenables para historia/proceso.
- `site_settings` — key-value JSON: título/subtítulo de sección Ofertas, autoplay on/off, velocidad.
- Tablas better-auth (user, session, account, verification).
- Analytics: ver §7.

**Migración de datos:** productos y 6 sucursales se exportan de Supabase (coords correctas confirmadas; descartar el fallback con coords erróneas de `SucursalPage.tsx` del prototipo). El WhatsApp único `5492612342674` es placeholder de demo — reemplazar por número real por sucursal (bloqueante cliente).

## 5. Sitio público

- **Port del diseño aprobado** a Server Components: Hero (video), Marquee, Productos, Sobre Nosotros + CowDiagram, Manifesto, Ofertas, Sucursales (mapa), Contacto. Interactivos como client components. Mobile-first (80% del tráfico).
- Rutas: `/`, `/productos` (filtro por categorías desde DB), `/producto/[slug]`, `/sucursales/[slug]`.
- Ficha producto: botón **"Consultar" → wa.me** de la sucursal elegida con mensaje prearmado del producto.
- **Carrusel ofertas:** cards verticales 9:16; la destacada primera y con tratamiento visual mayor; autoplay según settings; filtro de vigencia server-side; la sección se oculta sola sin ofertas vigentes.
- **SEO local:** una página por sucursal con JSON-LD `GroceryStore` (+ `additionalType`; no existe tipo Butcher en schema.org), NAP, geo, horarios, `hasMap`; bloque `Organization` sitewide enlazándolas; Metadata API por página; `app/sitemap.ts` con las 6 sucursales; OG tags; robots (staging con noindex).

## 6. Panel admin (`/admin`)

Login better-auth (email+password, sesiones en DB, registro deshabilitado, usuarios por seed). Filosofía "a prueba de carnicero apurado": campos mínimos, preview siempre, un botón por acción.

- **Ofertas:** drag & drop de imagen → sharp server-side (resize máx 1080px, WebP, loop de calidad hasta <200 KB); vigencia desde/hasta; destacada; **orden por arrastre con preview real del carrusel**; settings de apariencia (título/subtítulo, autoplay, velocidad).
- **Productos/categorías:** CRUD completo, upload de imagen, activo/orden/destacado.
- **Sucursales:** datos, horarios, WhatsApp por local, posición lat/lng con mapa.
- **Nosotros:** bloques texto+imagen reordenables.
- **Estadísticas:** dashboard §7.

## 7. Analytics custom (decisión: 100% propio, sin terceros)

- **Ingesta:** script propio ~1 KB → `POST /api/collect`. Sin cookies ni banner: `visitor_id = hash(salt_mensual + dominio + IP + UA)` server-side; **salt mensual** (no diario) para poder medir retención; IP/UA nunca se guardan crudos. Filtro básico de bots por UA. Fail-open (el sitio nunca se rompe por analytics). `/admin` excluido.
- **Esquema** (referencia Umami): `visitas` (visitor_id, session, browser, os, device, país/región/ciudad vía headers Cloudflare, referrer_domain, utm_source/medium/campaign, created_at) + `eventos` (session_id, tipo pageview/custom, path, event_name, metadata JSONB con sucursal_id/producto_id/oferta_id, created_at). Índices compuestos `(created_at, dimensión)`.
- **Eventos custom:** `whatsapp_click` (por sucursal y por producto — leads), `offer_click`, `contact_submit`.
- **Dashboard admin:** rango de fechas; visitas/únicos por día; páginas top; fuentes (referrer + UTM); dispositivos; retención por cohortes semanales; clicks WhatsApp por sucursal y producto; CTR por oferta.
- Postgres puro con índices — suficiente para tráfico de negocio local.

## 8. Fases de entrega

0. **Infra** — Dokploy, Postgres, staging, backups B2, UptimeRobot. Sin dependencias del cliente.
1. **Base** — scaffold Next.js, schema Drizzle, better-auth + seed usuarios, migración de datos desde Supabase.
2. **Sitio público** — port de secciones + rutas + SEO completo.
3. **Panel admin** — ofertas primero, luego productos/sucursales/nosotros/settings.
4. **Analytics** — ingesta + dashboard.
5. **Contenido real + QA + go-live** — Excel catálogo, WhatsApp por sucursal, MX en DonWeb, Cloudflare, DNS.

**Bloqueantes del cliente** (pedir ya): acceso DonWeb + confirmar mails en el dominio, Excel del catálogo, números de WhatsApp por sucursal, rondas de revisión por escrito (sugerido: 2).

## 9. Testing y manejo de errores

- **Unit** (Vitest): vigencia de ofertas, hash de visitante, generación de mensajes wa.me, agregaciones SQL del dashboard.
- **E2E** (Playwright): login admin, subir oferta end-to-end (imagen → procesamiento → aparece en carrusel), CRUD producto.
- **Lighthouse** budget mobile en staging.
- Uploads validados (tipo, tamaño, dimensiones) con errores claros en el panel; `/api/collect` responde 204 siempre (fail-open); 404 custom.
