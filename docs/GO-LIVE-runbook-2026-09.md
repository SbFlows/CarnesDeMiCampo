# Go-live: cdmc.sbflows.com → carnesdemicampo.com.ar

**Estado al 7-sep-2026, 11:40:** EJECUTADO. Sitio en producción en el apex, verificado. Quedan los ítems 6-8 de abajo + AAAA/autoconfig en Ferozo.
DNS, que es del cliente (DonWeb), y dos datos.

## Lo que hace Franco (fuera de Claude)

1. **DNS en DonWeb** (`micuenta.donweb.com` o panel Ferozo → zona DNS de `carnesdemicampo.com.ar`):
   - Registro **A** de `@` (`carnesdemicampo.com.ar`): `200.58.113.67` → **`187.127.32.55`**
   - Registro **AAAA** de `@` (`2800:6c0:2::59`): **borrarlo** (la VPS no publica IPv6; si queda, los
     clientes con IPv6 siguen viendo el cartel de mantenimiento del WP viejo)
   - `www` es CNAME al apex: **no tocar**, sigue solo.
   - **NO tocar MX, `mail`, `mx1`, `ftp`, `autoconfig`, `autodiscover`, TXT/SPF**: ahí viven las 51
     casillas de correo. Solo A y AAAA de `@`.
   - TTL actual 7200 s: propagación completa en ~2 h.
2. **Google Cloud Console** → key de Maps → referrers: agregar `https://carnesdemicampo.com.ar/*` y
   `https://www.carnesdemicampo.com.ar/*` (AGENTS.md dice "3 dominios", verificar cuáles son).
3. **Avisar en el chat cuando el DNS esté cambiado** → Claude hace el resto.

## Datos que faltan del cliente
- Email de la persona que administra el panel (para crear el usuario "dueño" y borrar `admin@cdmc.test`).
- CUIT + razón social + domicilio (pie del sitio, art. 8 LDC). No bloquea el DNS.

## Lo que hace Claude cuando el DNS está cambiado (orden)
1. `git push` de `a2e4396` a `origin/main`.
2. VPS: `cd /opt/cdmc-src && git pull`; agregar al `.env` (sin secretos):
   `NEXT_PUBLIC_ENV=production`, `NEXT_PUBLIC_SITE_URL=https://carnesdemicampo.com.ar`,
   `BETTER_AUTH_URL=https://carnesdemicampo.com.ar`.
3. `docker compose -f docker-compose.prod.yml up -d --build` (el build no baja el sitio; el swap
   del container son segundos). `docker builder prune -af`.
4. Copiar `deploy/cdmc.caddy` a `/opt/proxy/sites/cdmc.caddy` (backup del viejo en `/root/`),
   `caddy validate` + `caddy reload`. Let's Encrypt emite el cert en segundos si el A ya apunta.
5. Verificar: apex 200 + cert válido · `www` y `cdmc.sbflows.com` → 301 al apex conservando ruta ·
   `robots.txt` con `Allow: /` · `sitemap.xml` con URLs del apex · `og:url` del apex · login del
   panel OK · HSTS sin `includeSubDomains` · los otros 10 sitios en 200 · `/admin` 307.
6. UptimeRobot: monitor nuevo sobre `https://carnesdemicampo.com.ar` (API v3).
7. Usuario del cliente en `/admin/usuarios`, borrar `admin@cdmc.test`.
8. Manual del cliente: reemplazar credenciales/URLs de staging.
9. Verificar que el correo siga vivo: `dig MX` igual, `nc -z mail.carnesdemicampo.com.ar 993`.

## Rollback
Volver el A a `200.58.113.67` en DonWeb + restaurar `/root/cdmc.caddy.bak` + `caddy reload`. El
build viejo sigue en el VPS como imagen anterior; `NEXT_PUBLIC_ENV` fuera del `.env` vuelve a staging.
