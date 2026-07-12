# Fase 2B — Páginas internas + SEO local Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Completar el sitio público de `cdmc-web`: catálogo (`/productos`), ficha de producto (`/producto/[slug]`, "Consultar"→wa.me), página por sucursal (`/sucursales/[slug]`), y SEO local (JSON-LD `Organization` + `GroceryStore` por sucursal, sitemap, metadata por página).

**Architecture:** Server Components hacen el fetch con Drizzle (force-dynamic, la DB no está en build); las partes interactivas (filtros del catálogo, mapa) son islas Client. El SEO usa la Metadata API de Next (`generateMetadata`) + bloques JSON-LD `<script type="application/ld+json">`. Base URL desde `NEXT_PUBLIC_SITE_URL`.

**Tech Stack:** Next.js 16.2, React 19, Drizzle, motion, maplibre-gl/react-map-gl (ya instalados), Tailwind v4.

**Spec:** `docs/superpowers/specs/2026-07-10-rediseno-cdmc-design.md` §5 (SEO local)
**Repo:** `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web` (branch `main`). Prototipo (fuente a portar, SOLO LECTURA): `/home/karim/Documentos/Sardi/liniersWebs/CarnesDeMiCampo` (`src/pages/CatalogoPage.tsx`, `ProductoPage.tsx`, `SucursalPage.tsx`).
**Prerequisito:** Fase 2A completa (home vivo, componentes base, `SucursalesMap`, `CowDiagram`, `queries.ts`). DB dev local en :5433.

**Convenciones (iguales a 2A):** `Link` de next/link; componentes con motion/estado llevan `'use client'`; alinear campos al schema REAL (`src/db/schema.ts`); **sin precio ni carrito**; pages que leen DB llevan `export const dynamic = "force-dynamic";`. Rutas con **slug**, no id.

**Schema real relevante:** `productos(nombre, slug, categoriaId, imagen, badge, descripcion, metodos jsonb string[], coccion, historia, proTip, cutId, destacado, activo, orden)`; `categorias(nombre, slug, orden, activa)`; `sucursales(nombre, slug, direccion, ciudad, telefono, whatsapp, horarios jsonb, lat, lng, activa, orden)`.

---

### Task 1: Extender la capa de queries + config de URL base

**Files:**
- Modify: `src/db/queries.ts`
- Create: `src/lib/site.ts`
- Test: `src/db/__tests__/queries.test.ts` (agregar casos)

- [ ] **Step 1: Helper de URL base**

`src/lib/site.ts`:
```ts
export const SITE_URL = process.env.NEXT_PUBLIC_SITE_URL ?? "https://cdmc.sbflows.com";
export const SITE_NAME = "Carnes de Mi Campo";
export const WA_BASE = "5492612342674"; // fallback; por sucursal se usa su whatsapp
```

- [ ] **Step 2: Tests (fallan primero)**

Agregar a `src/db/__tests__/queries.test.ts`:
```ts
import { getCategorias, getProductosByCategoria, getProductoBySlug, getSucursalBySlug, getProductosRelacionados } from "@/db/queries";

describe("queries de páginas internas", () => {
  it("getCategorias trae categorías activas", async () => {
    const cats = await getCategorias();
    expect(cats.length).toBeGreaterThan(0);
  });
  it("getProductosByCategoria sin filtro trae todos los activos", async () => {
    const all = await getProductosByCategoria();
    expect(all.length).toBeGreaterThan(0);
    for (const p of all) expect(p.activo).toBe(true);
  });
  it("getProductoBySlug trae uno o null", async () => {
    const all = await getProductosByCategoria();
    const p = await getProductoBySlug(all[0].slug);
    expect(p?.slug).toBe(all[0].slug);
    expect(await getProductoBySlug("no-existe-xyz")).toBeUndefined();
  });
  it("getSucursalBySlug trae una", async () => {
    const s = await getSucursalBySlug("casa-central-mayorista");
    expect(s?.nombre).toBeTruthy();
  });
});
```

- [ ] **Step 3: Correr (falla)**

Run: `npm test -- queries`
Expected: FAIL — funciones no existen.

- [ ] **Step 4: Implementar las queries**

Agregar a `src/db/queries.ts`:
```ts
export async function getCategorias() {
  return db.select().from(categorias)
    .where(eq(categorias.activa, true))
    .orderBy(asc(categorias.orden));
}

export async function getProductosByCategoria(categoriaSlug?: string) {
  if (!categoriaSlug) {
    return db.select().from(productos)
      .where(eq(productos.activo, true))
      .orderBy(asc(productos.orden));
  }
  return db.select({ p: productos }).from(productos)
    .innerJoin(categorias, eq(productos.categoriaId, categorias.id))
    .where(and(eq(productos.activo, true), eq(categorias.slug, categoriaSlug)))
    .orderBy(asc(productos.orden))
    .then((rows) => rows.map((r) => r.p));
}

export async function getProductoBySlug(slug: string) {
  const rows = await db.select().from(productos)
    .where(and(eq(productos.slug, slug), eq(productos.activo, true))).limit(1);
  return rows[0];
}

export async function getProductosRelacionados(categoriaId: number | null, excludeId: number, limit = 3) {
  const cond = categoriaId
    ? and(eq(productos.activo, true), eq(productos.categoriaId, categoriaId), ne(productos.id, excludeId))
    : and(eq(productos.activo, true), ne(productos.id, excludeId));
  return db.select().from(productos).where(cond).orderBy(asc(productos.orden)).limit(limit);
}

export async function getSucursalBySlug(slug: string) {
  const rows = await db.select().from(sucursales)
    .where(and(eq(sucursales.slug, slug), eq(sucursales.activa, true))).limit(1);
  return rows[0];
}
```
Asegurar que `ne` esté importado de `drizzle-orm` (agregar al import existente).

- [ ] **Step 5: Correr (pasa) + commit**

Run: `docker compose up -d && npm test -- queries`
Expected: todos PASS (17 tests totales).
```bash
git add -A && git commit -m "feat(db): queries de catálogo/producto/sucursal + helper site.ts"
```

### Task 2: Catálogo `/productos`

**Files:**
- Create: `src/app/productos/page.tsx` (server), `src/components/CatalogoClient.tsx` (client)

- [ ] **Step 1: Cliente de catálogo con filtros**

`src/components/CatalogoClient.tsx` — portar la UI de `../CarnesDeMiCampo/src/pages/CatalogoPage.tsx`:
- `'use client'`. Recibe `productos: Producto[]` y `categorias: Categoria[]` por props (tipos `$inferSelect`).
- Estado client: `search`, `categoriaSlug` (pills desde `categorias`, + "Todos"), sin sort por precio.
- `useMemo` filtra por categoría (comparando `p.categoriaId` con la categoría elegida) y por texto (sobre `nombre`; el schema no tiene `corte`/`nombres_alt`, no los uses).
- Grid de cards (reutilizar `ProductoCard` de 2A o replicar) con `Link href={\`/producto/${p.slug}\`}`. Empty state.
- **QUITAR:** `fmt`/precio (líneas 15, 215-224 del original) y las opciones de sort por precio (`SORT_OPTIONS` 10-11). Si querés conservar un sort, dejá solo "nombre A-Z".

- [ ] **Step 2: Página server**

`src/app/productos/page.tsx`:
```tsx
import { getProductosByCategoria, getCategorias } from "@/db/queries";
import CatalogoClient from "@/components/CatalogoClient";
import type { Metadata } from "next";
import { SITE_NAME } from "@/lib/site";

export const dynamic = "force-dynamic";
export const metadata: Metadata = {
  title: `Catálogo — ${SITE_NAME}`,
  description: "Todos nuestros cortes: vacuno, cerdo, pollo, achuras y embutidos. Consultá por WhatsApp.",
};

export default async function ProductosPage() {
  const [productos, categorias] = await Promise.all([getProductosByCategoria(), getCategorias()]);
  return <CatalogoClient productos={productos} categorias={categorias} />;
}
```

- [ ] **Step 3: Build + commit**

Run: `npm run build && npx tsc --noEmit`
```bash
git add -A && git commit -m "feat(catalogo): /productos con filtros por categoría (sin precio/sort-precio)"
```

### Task 3: Ficha de producto `/producto/[slug]`

**Files:**
- Create: `src/app/producto/[slug]/page.tsx` (server, con generateMetadata)

- [ ] **Step 1: Página de detalle**

Portar `../CarnesDeMiCampo/src/pages/ProductoPage.tsx` a `src/app/producto/[slug]/page.tsx` como **Server Component**:
- `export const dynamic = "force-dynamic";`
- Firma: `export default async function ProductoDetalle({ params }: { params: Promise<{ slug: string }> })` — en Next 16 `params` es Promise; `const { slug } = await params;`.
- `const producto = await getProductoBySlug(slug); if (!producto) notFound();` (import `notFound` de `next/navigation`).
- `const relacionados = await getProductosRelacionados(producto.categoriaId, producto.id, 3);`
- Renderiza: breadcrumb, imagen + badge, **`<CowDiagram activeCut={producto.cutId ?? undefined} interactive={false} mode="display" />`** si hay `cutId`, título, descripción, `metodos` (chips), `coccion`, `historia`, `proTip`, y **botón primario "Consultar por WhatsApp"** con `waLink(WA_BASE, mensajeConsultaProducto(producto.nombre))` (de `@/lib/whatsapp` + `@/lib/site`). Sección de relacionados con `ProductoCard`.
- **QUITAR:** `BotonAgregarCarrito`, `fmt`, cualquier precio, `nombres_alt`/`ubicacion`/`pedido`/`ideal_para` (no existen en el schema — omitir). El CowDiagram y sus bloques animados: como CowDiagram ya es client, se usa directo; si algún bloque necesita motion, extraerlo a un pequeño client component.

- [ ] **Step 2: generateMetadata**

En el mismo archivo:
```tsx
export async function generateMetadata({ params }: { params: Promise<{ slug: string }> }): Promise<Metadata> {
  const { slug } = await params;
  const p = await getProductoBySlug(slug);
  if (!p) return { title: "Producto no encontrado" };
  return {
    title: `${p.nombre} — ${SITE_NAME}`,
    description: (p.descripcion ?? `${p.nombre} de calidad en Carnes de Mi Campo, Mendoza.`).slice(0, 155),
    openGraph: { title: p.nombre, images: p.imagen ? [p.imagen] : [] },
  };
}
```

- [ ] **Step 3: Build + commit**

Run: `npm run build && npx tsc --noEmit`
```bash
git add -A && git commit -m "feat(producto): ficha /producto/[slug] con CowDiagram + Consultar→wa.me (sin carrito/precio)"
```

### Task 4: Página por sucursal `/sucursales/[slug]` + JSON-LD GroceryStore

**Files:**
- Create: `src/app/sucursales/[slug]/page.tsx` (server), `src/components/SucursalMap.tsx` (client, 1 marker), `src/components/JsonLd.tsx` (helper), `src/lib/schema-org.ts`

- [ ] **Step 1: Helper JSON-LD + builders schema.org**

`src/components/JsonLd.tsx`:
```tsx
export default function JsonLd({ data }: { data: object }) {
  return <script type="application/ld+json" dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }} />;
}
```

`src/lib/schema-org.ts`:
```ts
import { SITE_NAME, SITE_URL } from "./site";
import type { sucursales } from "@/db/schema";

type Sucursal = typeof sucursales.$inferSelect;

export function organizationLd() {
  return {
    "@context": "https://schema.org",
    "@type": "Organization",
    name: SITE_NAME,
    url: SITE_URL,
    logo: `${SITE_URL}/logo.png`,
  };
}

export function groceryStoreLd(s: Sucursal) {
  const horarios = s.horarios && typeof s.horarios === "object" ? Object.values(s.horarios).filter(Boolean) : [];
  return {
    "@context": "https://schema.org",
    "@type": "GroceryStore",
    additionalType: "https://www.wikidata.org/wiki/Q1069306", // carnicería
    name: `${SITE_NAME} — ${s.nombre}`,
    url: `${SITE_URL}/sucursales/${s.slug}`,
    address: {
      "@type": "PostalAddress",
      streetAddress: s.direccion,
      addressLocality: s.ciudad,
      addressRegion: "Mendoza",
      addressCountry: "AR",
    },
    geo: { "@type": "GeoCoordinates", latitude: s.lat, longitude: s.lng },
    telephone: s.telefono ?? undefined,
    ...(horarios.length ? { openingHours: horarios } : {}),
    hasMap: `https://www.google.com/maps/search/?api=1&query=${s.lat},${s.lng}`,
    parentOrganization: { "@type": "Organization", name: SITE_NAME, url: SITE_URL },
  };
}
```

- [ ] **Step 2: Mapa de 1 marker (client)**

`src/components/SucursalMap.tsx` — `'use client'`, versión simplificada de `SucursalesMap` para UNA sucursal: `Map` centrado en `[lng,lat]` zoom 15 + un `Marker`. Import `react-map-gl/maplibre` + CSS maplibre. Recibe `{ lat, lng, nombre }`. **Usará dynamic ssr:false** desde la página (crear también `src/components/SucursalMapDynamic.tsx` client con el `dynamic(() => import("./SucursalMap"), { ssr:false })`).

- [ ] **Step 3: Página de sucursal**

Portar `../CarnesDeMiCampo/src/pages/SucursalPage.tsx` a `src/app/sucursales/[slug]/page.tsx` (server):
- `export const dynamic = "force-dynamic";`
- `const { slug } = await params; const s = await getSucursalBySlug(slug); if (!s) notFound();`
- Renderiza: botón volver, `<SucursalMapDynamic lat={s.lat} lng={s.lng} nombre={s.nombre} />`, datos (dirección, teléfono, `horarios` defensivo), y 3 botones: **Cómo llegar** (`https://www.google.com/maps/search/?api=1&query=${s.lat},${s.lng}`), **WhatsApp** (`waLink(s.whatsapp ?? WA_BASE, ...)`), **Llamar** (`tel:${s.telefono}`).
- **NO** usar el `coordsFallback` inconsistente del prototipo — coords de DB.
- Incluir `<JsonLd data={groceryStoreLd(s)} />` en la página.
- `generateMetadata`: title `${s.nombre} — ${SITE_NAME}`, description con dirección/ciudad.

- [ ] **Step 4: Build + commit**

Run: `npm run build && npx tsc --noEmit`
```bash
git add -A && git commit -m "feat(sucursal): /sucursales/[slug] con mapa + JSON-LD GroceryStore + metadata"
```

### Task 5: SEO sitewide — Organization JSON-LD, sitemap, robots

**Files:**
- Modify: `src/app/layout.tsx` (agregar Organization JSON-LD + metadataBase)
- Create: `src/app/sitemap.ts`, `src/app/robots.ts`

- [ ] **Step 1: Organization JSON-LD + metadataBase en el layout**

En `src/app/layout.tsx`: agregar `metadataBase: new URL(SITE_URL)` al objeto `metadata`, e incluir `<JsonLd data={organizationLd()} />` dentro del `<body>` (una vez, sitewide). Imports de `@/lib/schema-org`, `@/lib/site`, `@/components/JsonLd`.

- [ ] **Step 2: sitemap.ts**

`src/app/sitemap.ts`:
```ts
import type { MetadataRoute } from "next";
import { SITE_URL } from "@/lib/site";
import { getProductosByCategoria, getSucursalesActivas } from "@/db/queries";

export const dynamic = "force-dynamic";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const [productos, sucursales] = await Promise.all([getProductosByCategoria(), getSucursalesActivas()]);
  const base: MetadataRoute.Sitemap = [
    { url: SITE_URL, priority: 1 },
    { url: `${SITE_URL}/productos`, priority: 0.8 },
  ];
  const prods = productos.map((p) => ({ url: `${SITE_URL}/producto/${p.slug}`, priority: 0.6 }));
  const sucs = sucursales.map((s) => ({ url: `${SITE_URL}/sucursales/${s.slug}`, priority: 0.7 }));
  return [...base, ...sucs, ...prods];
}
```

- [ ] **Step 3: robots.ts (noindex en staging, index en prod)**

`src/app/robots.ts`:
```ts
import type { MetadataRoute } from "next";
import { SITE_URL } from "@/lib/site";

export default function robots(): MetadataRoute.Robots {
  const isProd = process.env.NEXT_PUBLIC_ENV === "production";
  return isProd
    ? { rules: { userAgent: "*", allow: "/" }, sitemap: `${SITE_URL}/sitemap.xml` }
    : { rules: { userAgent: "*", disallow: "/" } };
}
```

- [ ] **Step 4: Build + commit**

Run: `npm run build && npx tsc --noEmit`
```bash
git add -A && git commit -m "feat(seo): Organization JSON-LD sitewide + sitemap + robots por entorno"
```

### Task 6: Deploy a staging + verificación (coordinador hace el redeploy)

**Files:** ninguno (integración/deploy).

- [ ] **Step 1: Push**

```bash
git push
```

- [ ] **Step 2: Setear `NEXT_PUBLIC_SITE_URL` en staging + redeploy**

El coordinador: agregar `NEXT_PUBLIC_SITE_URL=https://cdmc.sbflows.com` al `docker-compose.prod.yml` env de `cdmc-app` (o al `.env` del VPS), y:
```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'cd /opt/cdmc-src && git pull && docker compose -f docker-compose.prod.yml up -d --build'
```

- [ ] **Step 3: Verificar todas las rutas (ya no 404)**

```bash
curl -sI https://cdmc.sbflows.com/productos | head -1                      # 200
curl -sI https://cdmc.sbflows.com/producto/bife-de-chorizo | head -1       # 200
curl -sI https://cdmc.sbflows.com/sucursales/casa-central-mayorista | head -1  # 200
curl -s https://cdmc.sbflows.com/sitemap.xml | grep -c "<url>"             # >= 8
curl -s https://cdmc.sbflows.com/sucursales/casa-central-mayorista | grep -o "GroceryStore" | head -1  # presente
curl -sI https://n8n.sbflows.com | head -1                                 # 200 (n8n intacto)
```

- [ ] **Step 4: Commit final (docs)**

Marcar Fase 2B completa en PENDIENTES + memory.

---

## Criterio de cierre de Fase 2B

- [x] `/productos` con filtros por categoría, sin precios ni sort por precio
- [x] `/producto/[slug]` con CowDiagram (corte resaltado por `cutId`), botón Consultar→wa.me, relacionados, `generateMetadata`
- [x] `/sucursales/[slug]` con mapa, botones (Cómo llegar/WhatsApp/Llamar), JSON-LD `GroceryStore`, coords de DB
- [x] `Organization` JSON-LD sitewide, `sitemap.xml` (22 URLs: home + /productos + 6 sucursales + 14 productos), `robots` por entorno
- [x] Todas las rutas 200 (se acabaron los 404)
- [x] `npm test` verde (17 tests)
- [x] n8n intacto tras el redeploy

**FASE 2B COMPLETA (2026-07-12) → FASE 2 (sitio público) COMPLETA.** Todo el sitio público vivo en cdmc.sbflows.com. Nota go-live (Fase 5): las vars `NEXT_PUBLIC_SITE_URL` y `NEXT_PUBLIC_ENV=production` se hornean en BUILD — hay que pasarlas como build args con el dominio real antes de publicar.

**Cierra la Fase 2 (sitio público).** Sigue: **Fase 3** (panel admin).
