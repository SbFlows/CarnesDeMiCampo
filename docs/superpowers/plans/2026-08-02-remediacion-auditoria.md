# Plan — Remediación de la auditoría del sitio público

**Fecha:** 2 de agosto de 2026
**Repo del código:** `~/Documentos/Sardi/liniersWebs/cdmc-web` (NO este repo, que es el prototipo viejo)
**Staging:** https://cdmc.sbflows.com · **Estado al escribir:** commit `52c2c7f` en `main`, deployado y verificado.

## Por qué existe este plan

Franco pidió una auditoría del sitio el 2-ago. Los hallazgos están medidos, no estimados: Resource Timing sobre staging, contraste WCAG calculado sobre el sRGB real y `ffprobe` sobre el video. Este documento existe para que **otra sesión pueda ejecutar las correcciones sin volver a medir nada**.

No se auditó el panel `/admin` — solo el sitio público.

## Cómo re-verificar (recetas que ya funcionaron)

El QA visual en este proyecto tiene dos trampas, ambas anotadas en `docs/SOP.md`:

- **Los screenshots de Chrome fallan** (`Page.captureScreenshot` timeout, "renderer frozen"). No insistir: medir con `javascript_tool`.
- **`resize_window` no cambia el viewport** (la pantalla de Franco es de 1366 y no se puede agrandar). Para probar anchos mayores, inyectar un `<iframe>` same-origin con `width` fijo: define su propio viewport, así que `vw`, `clamp()` y los media queries responden al ancho simulado.

Para medir contraste **no** alcanza con parsear `getComputedStyle().color`: Tailwind v4 devuelve `oklab(... / alfa)` y leerlo como RGB da ratios falsos (~1,1 en todo). Hay que resolver el color real pintándolo en un canvas 1×1 sobre el fondo, que resuelve el espacio de color y compone el alfa de una:

```js
const cv = document.createElement('canvas'); cv.width = cv.height = 1;
const ctx = cv.getContext('2d', {willReadFrequently: true});
const resolver = (color, bg) => {
  ctx.clearRect(0,0,1,1);
  ctx.fillStyle = bg;    ctx.fillRect(0,0,1,1);
  ctx.fillStyle = color; ctx.fillRect(0,0,1,1);   // compone el alfa sobre el bg
  const d = ctx.getImageData(0,0,1,1).data; return [d[0],d[1],d[2]];
};
```

Comandos del proyecto (ver `docs/SOP.md` para el detalle):

```bash
# tests: el CRM ocupa el 5433, hay que levantar el PG de cdmc en 5443
printf 'services:\n  db:\n    ports: !override ["5443:5432"]\n' > /tmp/db-port.yml
docker compose -f docker-compose.yml -f /tmp/db-port.yml up -d db
DATABASE_URL="postgres://cdmc:cdmc@localhost:5443/cdmc" npx vitest run --testTimeout=180000

# deploy sin DDL — un comando SSH por paso (encadenarlos hace que el clasificador vete)
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'cd /opt/cdmc-src && git -c core.sshCommand="ssh -i /root/.ssh/cdmc_deploy" pull --ff-only'
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'cd /opt/cdmc-src && docker compose -f docker-compose.prod.yml build cdmc-app'
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'cd /opt/cdmc-src && docker compose -f docker-compose.prod.yml up -d cdmc-app'
```

Recordar: **commitear siempre con rutas explícitas**, nunca `-A` — Franco corre sesiones paralelas sobre el mismo working tree.

---

## P1 · Bajar el peso del Hero (3,6 MB → objetivo < 700 KB)

**Medido:** `hero.mp4` = 3.591 KB, 8,8 s de descarga, **88 % de los 4,1 MB** de la home. En un viewport de 390 px **el celular se lo baja entero**. Los dos `<video>` del DOM no duplican la descarga (el segundo sale de caché, `transferSize` 0).

**El archivo hoy** (`ffprobe public/hero.mp4`): H.264, 1280×720, 30 fps, **24,8 s**, 1,19 Mbps. Se muestra en un recuadro de ~475 px en escritorio y ~340 px en celular, o sea que está sobredimensionado ~2,7×.

**Camino sugerido** (decidir con Franco antes de recortar, porque cambia lo que se ve):

1. Recomprimir: ~854×480, recortar a 10-12 s, bitrate ~600 kbps. Esperado: 300-600 KB.
   ```bash
   ffmpeg -i public/hero.mp4 -t 12 -vf scale=854:-2 -c:v libx264 -crf 30 -preset slow -an -movflags +faststart public/hero-nuevo.mp4
   ```
   `-an` saca el audio (el video va muteado en loop, no lo necesita).
2. Además o en su lugar: `preload="none"` + póster, y disparar la carga con `IntersectionObserver` al entrar en viewport. En `Hero.tsx` hay dos `<video>` (mobile ~línea 106, desktop ~línea 146) — tocar los dos.

**Verificación:** repetir la medición de Resource Timing en staging; el peso total de la home debe bajar de 4,1 MB a < 1 MB. Confirmar que el video sigue arrancando solo y en loop.

## P1 · Open Graph / Twitter Card / canonical

**Medido:** cero etiquetas `og:*`, cero `twitter:*`, cero `<link rel="canonical">` en la home.

**Por qué importa acá más que en otros sitios:** el negocio comparte el link **por WhatsApp**, y hoy sale la URL pelada, sin imagen ni título.

**Dónde:** `src/app/layout.tsx` ya exporta `metadata` con `title`/`description`/`metadataBase`. Falta el bloque `openGraph` + `twitter`, y `alternates.canonical` por página. Las páginas con `generateMetadata` (`/producto/[slug]`, `/sucursales/[slug]`) deberían sumar su propia imagen y canonical.

**Ojo con el entorno:** `SITE_URL` y `NEXT_PUBLIC_ENV` **se hornean en build**, no en runtime. La imagen de OG tiene que resolverse contra el dominio real en el build de producción, si no queda apuntando a staging. Ver la nota de go-live en `docs/PENDIENTES.md`.

**Verificación:** `curl -s <url> | grep 'og:'` y pegar el link en una conversación de WhatsApp de prueba.

## P2 · Un solo `<h1>` en la home

**Medido:** hay **dos** `<h1>`, "Carnes" y "de mi Campo." — el título quedó partido para la animación de entrada línea por línea.

**Dónde:** `src/components/Hero.tsx`, los dos `motion.h1` (~líneas 46 y 56). Cada uno vive dentro de su `div.overflow-hidden`, que es lo que hace el efecto de "cortina".

**Fix:** dejar el primero como `h1` y bajar el segundo a `motion.span` con `block`, o envolver ambos en un solo `h1` con dos spans animados por separado. **La animación no debe perderse.**

**Verificación:** `document.querySelectorAll('h1').length === 1` y que las dos líneas sigan entrando de abajo hacia arriba, desfasadas.

## P2 · Contraste AA (26 de 80 textos)

**Medido** (sobre sRGB real, con el canvas de arriba): 26 de 80 textos visibles no llegan al mínimo. Los peores: `"Nuestro campo"` **1,79:1** · `"Teléfono"` **2,5:1** · un grupo entre 3,6 y 4,46 (mínimo 4,5 para texto normal, 3,0 para texto grande).

**Patrón:** casi todos son `text-cream/50`, `/55`, `/60` y `dorado/35` en tamaños de **9 a 12 px**. O sea: no es solo color, también es tamaño.

**Por qué NO se arregló en la auditoría:** subir opacidades y tamaños cambia el look que Franco viene ajustando (el ritmo cromático T2 y la cirugía T3 de la refacción visual). **Requiere su OK**, no es un fix mecánico.

**Sugerencia para llevarle:** llevar los cuerpos de `/50` a `/70` y el piso de tamaño de 9-10 px a 12 px, empezando por Contacto y Sucursales (los datos de teléfono y dirección son los que más importa que se lean).

## P2 · `alt` de las placas de oferta

**Dónde:** `src/components/OfertasBanner.tsx:106` y `:123` — ambos `alt=""`.

**Por qué es un defecto:** el alt vacío es correcto para imágenes decorativas, pero una placa de oferta **comunica la promoción**; con lector de pantalla la oferta no existe. Debería usar el título/nombre de la oferta.

**Nota:** las otras 9 de 10 imágenes propias sí tienen alt. Las 76 imágenes sin alt que aparecen en el DOM son **tiles del mapa de Google**, no código nuestro — no perseguirlas.

## P3 · Sacar las dependencias de terceros

- **Hotlink a Unsplash** en `src/components/Hero.tsx:17` (`backgroundImage` inline). No puede ir a producción.
- **Imágenes de productos servidas por el Supabase del proyecto viejo** (`chugkldivpsffznibeob.supabase.co`). Se re-hostean subiéndolas de nuevo por el panel; ya está anotado en `PENDIENTES.md`.

## P3 · Limpiar `public/`

Cero referencias en `src/`, verificado con grep:
`next.svg`, `vercel.svg`, `window.svg`, `globe.svg`, `file.svg` (scaffold de Next) y **`corte.webp` (160 KB)**, huérfana desde que se sacó la segunda `FranjaCinematica`.

---

## Lo que está sano (no re-auditar)

Sitemap 22 URLs · robots correcto para staging (`Disallow: /`) · `lang="es"` · meta description presente · 9 de 10 imágenes propias con alt · TTFB **121 ms** · DOMContentLoaded **455 ms** · load **1,1 s**. El servidor responde bien: el problema es el peso del contenido, no la infra.

## Riesgo abierto que NO es código

**La key de Google Maps sigue sin restringir.** Viaja en el JS público; cualquiera puede copiarla y las cargas se facturan a la tarjeta de Franco. Lo tiene que hacer él en Cloud Console (restricción por HTTP referrer + quota cap). Detalle completo en `docs/PENDIENTES.md`.
