# Banner con alto ajustable + unificación banner/rotador — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** El layout banner tiene alto ajustable por grupo (320–1080 px sobre lienzo 1920) con slider+preview en el admin, un solo recorte por placa, y el layout `rotador` desaparece (banner con 2+ placas rota solo).

**Architecture:** Nueva columna `grupos_oferta.alto_banner` (migración 0006 + data-fix rotador→banner). `oferta-formatos.ts` sigue siendo la fuente única (clamp, etiqueta de ratio, 2 layouts). `uploads.ts` se refactoriza en piezas puras (`recortarImagen`, `imagenContain`, `guardarWebp`) para poder generar `imagenH` a 1920×alto y auto-generar la `imagen` 9:16 canónica con letterbox blur desde el mismo recorte. El público usa `aspect-ratio` inline dinámico en todas las pantallas.

**Tech Stack:** Next.js 16 (App Router, server actions), Drizzle + Postgres, sharp, react-easy-crop, vitest.

**Working dir de TODO el código:** `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web` (este plan vive en el repo de docs). Spec: `docs/superpowers/specs/2026-07-16-banner-alto-ajustable-design.md` (repo docs).

**Convención de commits:** en `cdmc-web`, mensajes en español como los existentes.

---

### Task 1: `oferta-formatos.ts` — 2 layouts + helpers de alto

**Files:**
- Modify: `src/lib/oferta-formatos.ts`
- Test: `src/lib/__tests__/oferta-formatos.test.ts`

- [ ] **Step 1: Actualizar/agregar tests (van a fallar)**

En `src/lib/__tests__/oferta-formatos.test.ts`, actualizar el import y los describes de layouts, y agregar los nuevos helpers:

```ts
import { describe, it, expect } from "vitest";
import {
  FORMATOS, esLayoutHorizontal, normalizarLayout, leerCrop,
  LAYOUTS, clampAltoBanner, etiquetaRatio, dimsBanner,
  ALTO_BANNER_MIN, ALTO_BANNER_MAX, ALTO_BANNER_DEFAULT,
} from "@/lib/oferta-formatos";
```

Reemplazar los describes `esLayoutHorizontal` y `normalizarLayout` por:

```ts
describe("LAYOUTS", () => {
  it("quedan solo cards y banner", () => {
    expect(LAYOUTS).toEqual(["cards", "banner"]);
  });
});

describe("esLayoutHorizontal", () => {
  it("banner es horizontal; cards, rotador legacy y desconocidos no", () => {
    expect(esLayoutHorizontal("banner")).toBe(true);
    expect(esLayoutHorizontal("cards")).toBe(false);
    expect(esLayoutHorizontal("otro")).toBe(false);
    expect(esLayoutHorizontal(null)).toBe(false);
    expect(esLayoutHorizontal(undefined)).toBe(false);
  });
  it("rotador legacy también es horizontal (datos viejos)", () => {
    expect(esLayoutHorizontal("rotador")).toBe(true);
  });
});

describe("normalizarLayout", () => {
  it("valida contra LAYOUTS con default cards; rotador legacy mapea a banner", () => {
    expect(normalizarLayout("banner")).toBe("banner");
    expect(normalizarLayout("cards")).toBe("cards");
    expect(normalizarLayout("rotador")).toBe("banner");
    expect(normalizarLayout("inventado")).toBe("cards");
    expect(normalizarLayout(null)).toBe("cards");
    expect(normalizarLayout(undefined)).toBe("cards");
    expect(normalizarLayout(3)).toBe("cards");
  });
});

describe("clampAltoBanner", () => {
  it("clampa al rango 320–1080 con default 1080", () => {
    expect(clampAltoBanner(535)).toBe(535);
    expect(clampAltoBanner("535")).toBe(535);
    expect(clampAltoBanner(100)).toBe(ALTO_BANNER_MIN);
    expect(clampAltoBanner(5000)).toBe(ALTO_BANNER_MAX);
    expect(clampAltoBanner(null)).toBe(ALTO_BANNER_DEFAULT);
    expect(clampAltoBanner("abc")).toBe(ALTO_BANNER_DEFAULT);
    expect(clampAltoBanner(undefined)).toBe(ALTO_BANNER_DEFAULT);
    expect(clampAltoBanner(700.6)).toBe(701);
  });
});

describe("dimsBanner", () => {
  it("devuelve 1920×alto clampeado", () => {
    expect(dimsBanner(535)).toEqual({ w: 1920, h: 535 });
    expect(dimsBanner(99999)).toEqual({ w: 1920, h: 1080 });
  });
});

describe("etiquetaRatio", () => {
  it("reconoce 16:9 y 21:9, el resto ≈X:1", () => {
    expect(etiquetaRatio(1080)).toBe("16:9");
    expect(etiquetaRatio(823)).toBe("21:9");
    expect(etiquetaRatio(535)).toBe("≈3.6:1");
    expect(etiquetaRatio(320)).toBe("≈6:1");
  });
});
```

Nota: `etiquetaRatio(320)` → 1920/320 = 6.0 → la implementación recorta el `.0` (ver Step 3).

- [ ] **Step 2: Correr tests y verificar que fallan**

Run: `cd /home/karim/Documentos/Sardi/liniersWebs/cdmc-web && npx vitest run src/lib/__tests__/oferta-formatos.test.ts`
Expected: FAIL (imports inexistentes: `clampAltoBanner`, etc.)

- [ ] **Step 3: Implementar en `src/lib/oferta-formatos.ts`**

Reemplazar el bloque de layouts (líneas 11–29 actuales) por:

```ts
export const LAYOUTS = ["cards", "banner"] as const;
export type LayoutGrupo = (typeof LAYOUTS)[number];

export const LAYOUT_LABELS: Record<LayoutGrupo, string> = {
  cards: "Tira de placas",
  banner: "Banner",
};

export const MAX_PLACAS_BANNER = 5;

// Alto del lienzo banner (desktop 1920 de ancho): de franja 6:1 a 16:9
export const ALTO_BANNER_MIN = 320;
export const ALTO_BANNER_MAX = 1080;
export const ALTO_BANNER_DEFAULT = 1080;

export function clampAltoBanner(v: unknown): number {
  const n = Math.round(Number(v));
  if (!Number.isFinite(n)) return ALTO_BANNER_DEFAULT;
  return Math.min(ALTO_BANNER_MAX, Math.max(ALTO_BANNER_MIN, n));
}

export function dimsBanner(alto: number): { w: number; h: number } {
  return { w: 1920, h: clampAltoBanner(alto) };
}

// Etiqueta humana del ratio para el slider/preview
export function etiquetaRatio(alto: number): string {
  const r = 1920 / clampAltoBanner(alto);
  if (Math.abs(r - 16 / 9) < 0.03) return "16:9";
  if (Math.abs(r - 21 / 9) < 0.05) return "21:9";
  const s = r.toFixed(1).replace(/\.0$/, "");
  return `≈${s}:1`;
}

// banner usa lienzo horizontal ("rotador" legacy: datos pre-0006)
export function esLayoutHorizontal(layout: string | null | undefined): boolean {
  return layout === "banner" || layout === "rotador";
}

export function normalizarLayout(v: unknown): LayoutGrupo {
  if (v === "rotador") return "banner"; // legacy pre-0006
  return LAYOUTS.includes(v as LayoutGrupo) ? (v as LayoutGrupo) : "cards";
}
```

`FORMATOS`, `Crop` y `leerCrop` quedan como están.

- [ ] **Step 4: Correr tests del archivo**

Run: `npx vitest run src/lib/__tests__/oferta-formatos.test.ts`
Expected: PASS

- [ ] **Step 5: Arreglar referencias a `MAX_PLACAS_ROTADOR` (rompe typecheck)**

`grep -rn "MAX_PLACAS_ROTADOR" src/` → dos archivos. Cambios mínimos para que compile (la lógica se retoca en Tasks 8 y 9):

En `src/components/GrupoOfertas.tsx` línea 7 y el uso (líneas 35–40):

```tsx
import { esLayoutHorizontal, MAX_PLACAS_BANNER } from '@/lib/oferta-formatos'
```

```tsx
      {esLayoutHorizontal(layout) ? (
        // banner: 1 placa fija; 2+ rotan (máx MAX_PLACAS_BANNER, autoplay solo desktop)
        <OfertasBanner ofertas={items.slice(0, MAX_PLACAS_BANNER)} autoplay={autoplay} />
      ) : (
        <OfertasCarousel ofertas={items} settings={{ autoplay }} />
      )}
```

En `src/app/admin/ofertas/page.tsx` línea 13: `MAX_PLACAS_ROTADOR` → `MAX_PLACAS_BANNER`, y el aviso (líneas 159–163):

```tsx
{layout === "banner" && placas.length > MAX_PLACAS_BANNER && (
  <p className="mb-4 border border-amber-500/30 bg-amber-500/10 px-3 py-2 text-[11px] leading-snug text-amber-400">
    ⚠ En el sitio solo se muestran las primeras {MAX_PLACAS_BANNER} placas del banner.
  </p>
)}
```

En `src/app/admin/ofertas/grupos/LayoutRadio.tsx`: eliminar la entrada `rotador` de `DESCRIPCIONES` y el import de `MAX_PLACAS_ROTADOR` (el archivo entero se reemplaza en Task 5; acá solo dejarlo compilando):

```tsx
import { LAYOUTS, LAYOUT_LABELS, MAX_PLACAS_BANNER, type LayoutGrupo } from "@/lib/oferta-formatos";

const DESCRIPCIONES: Record<LayoutGrupo, string> = {
  cards: "Varias placas verticales chicas que se deslizan al costado. Ideal para muchas ofertas.",
  banner: `Una placa grande a lo ancho de la pantalla; con 2 o más (máximo ${MAX_PLACAS_BANNER}) van rotando solas.`,
};
```

- [ ] **Step 6: Suite completa + commit**

Run: `npm test`
Expected: PASS (44 tests o más)

```bash
git add src/lib/oferta-formatos.ts src/lib/__tests__/oferta-formatos.test.ts src/components/GrupoOfertas.tsx src/app/admin/ofertas/page.tsx src/app/admin/ofertas/grupos/LayoutRadio.tsx
git commit -m "feat(ofertas): 2 layouts (cards/banner) + helpers de alto de banner"
```

---

### Task 2: `uploads.ts` — salida por dimensiones + letterbox contain

**Files:**
- Modify: `src/lib/uploads.ts`
- Test: `src/lib/__tests__/uploads.test.ts`

- [ ] **Step 1: Agregar tests (van a fallar)**

Al final del describe `guardarImagenRecortada` en `src/lib/__tests__/uploads.test.ts`, agregar (y sumar `imagenContain, guardarWebp` al import de `@/lib/uploads`):

```ts
  it("salida por dimensiones custom (banner 1920×535)", async () => {
    const tmpDir = path.join(process.cwd(), "uploads-test", randomSuffix());
    process.env.UPLOADS_DIR = tmpDir;
    try {
      const img = await sharp({ create: { width: 2400, height: 800, channels: 3, background: "#8B0000" } }).jpeg().toBuffer();
      const url = await guardarImagenRecortada(img, { x: 0, y: 0, width: 1920, height: 535 }, { w: 1920, h: 535 });
      const meta = await sharp(await fs.readFile(path.join(uploadsDir(), path.basename(url)))).metadata();
      expect(meta.width).toBe(1920);
      expect(meta.height).toBe(535);
    } finally {
      delete process.env.UPLOADS_DIR;
      await fs.rm(tmpDir, { recursive: true, force: true });
    }
  });
```

Y un describe nuevo:

```ts
describe("imagenContain + guardarWebp", () => {
  it("letterbox: entra completa centrada sobre blur, salida exacta 1080×1920", async () => {
    const tmpDir = path.join(process.cwd(), "uploads-test", randomSuffix());
    process.env.UPLOADS_DIR = tmpDir;
    try {
      // franja apaisada → vertical canónica con blur arriba/abajo
      const franja = await sharp({ create: { width: 1920, height: 535, channels: 3, background: "#8B0000" } }).jpeg().toBuffer();
      const out = await imagenContain(franja, "vertical");
      const url = await guardarWebp(out);
      expect(url).toMatch(/^\/uploads\/[0-9a-f-]+\.webp$/);
      const meta = await sharp(await fs.readFile(path.join(uploadsDir(), path.basename(url)))).metadata();
      expect(meta.format).toBe("webp");
      expect(meta.width).toBe(1080);
      expect(meta.height).toBe(1920);
    } finally {
      delete process.env.UPLOADS_DIR;
      await fs.rm(tmpDir, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 2: Verificar que fallan**

Run: `npx vitest run src/lib/__tests__/uploads.test.ts`
Expected: FAIL (`imagenContain` no existe)

- [ ] **Step 3: Refactorizar `src/lib/uploads.ts`**

Reemplazar `guardarImagenRecortada` (líneas 39–88) por estas cuatro funciones (el cuerpo del recorte es el mismo, solo cambia cómo se resuelven las dimensiones y que la escritura queda aparte):

```ts
export type Salida = { w: number; h: number };

function resolverSalida(salida: Formato | Salida): Salida {
  return typeof salida === "string" ? { w: FORMATOS[salida].w, h: FORMATOS[salida].h } : salida;
}

// Recorta/encuadra a salida exacta con fondo blur en el sobrante (zoom-out). Devuelve el webp en memoria.
export async function recortarImagen(input: Buffer, crop?: Crop, salida: Formato | Salida = "vertical"): Promise<Buffer> {
  const { w: OUT_W, h: OUT_H } = resolverSalida(salida);

  if (crop && crop.width > 0 && crop.height > 0) {
    const base = sharp(input).rotate();
    const meta = await base.metadata();
    const imgW = meta.width!;
    const imgH = meta.height!;
    const rotated = await base.toBuffer(); // materializar rotación una vez

    const scale = OUT_W / crop.width; // crop tiene el aspect de la salida → también OUT_H/crop.height
    const scaledW = Math.max(1, Math.round(imgW * scale));
    const scaledH = Math.max(1, Math.round(imgH * scale));
    const offX = Math.round(-crop.x * scale); // top-left de la imagen escalada dentro del output
    const offY = Math.round(-crop.y * scale);

    // Región visible: intersección de la imagen escalada con el canvas OUT_W×OUT_H.
    // sharp.composite NO clip-ea overflow, hay que extraer exactamente lo que entra.
    const extractLeft = Math.max(0, -offX);
    const extractTop = Math.max(0, -offY);
    const placeLeft = Math.max(0, offX);
    const placeTop = Math.max(0, offY);
    const extractW = Math.max(1, Math.min(scaledW - extractLeft, OUT_W - placeLeft));
    const extractH = Math.max(1, Math.min(scaledH - extractTop, OUT_H - placeTop));

    const fgBuf = await sharp(rotated)
      .resize(scaledW, scaledH)
      .extract({ left: extractLeft, top: extractTop, width: extractW, height: extractH })
      .png()
      .toBuffer();

    const bg = sharp(rotated).resize(OUT_W, OUT_H, { fit: "cover", position: "centre" }).blur(30);
    const composed = bg.composite([{ input: fgBuf, left: placeLeft, top: placeTop }]);
    return comprimirWebp(composed, LIMIT);
  }

  const resized = sharp(input).rotate().resize(OUT_W, OUT_H, { fit: "cover", position: "centre" });
  return comprimirWebp(resized, LIMIT);
}

// Letterbox: la imagen entra COMPLETA centrada, el sobrante se rellena con la misma imagen blur.
export async function imagenContain(input: Buffer, salida: Formato | Salida = "vertical"): Promise<Buffer> {
  const { w, h } = resolverSalida(salida);
  const fg = await sharp(input).rotate().resize(w, h, { fit: "inside" }).png().toBuffer();
  const m = await sharp(fg).metadata();
  const bg = sharp(input).rotate().resize(w, h, { fit: "cover", position: "centre" }).blur(30);
  const composed = bg.composite([
    { input: fg, left: Math.round((w - m.width!) / 2), top: Math.round((h - m.height!) / 2) },
  ]);
  return comprimirWebp(composed, LIMIT);
}

export async function guardarWebp(out: Buffer): Promise<string> {
  const dir = uploadsDir();
  await fs.mkdir(dir, { recursive: true });
  const name = `${randomUUID()}.webp`;
  await fs.writeFile(path.join(dir, name), out);
  return `/uploads/${name}`;
}

export async function guardarImagenRecortada(
  input: Buffer,
  crop?: Crop,
  salida: Formato | Salida = "vertical"
): Promise<string> {
  return guardarWebp(await recortarImagen(input, crop, salida));
}
```

- [ ] **Step 4: Correr tests + suite**

Run: `npx vitest run src/lib/__tests__/uploads.test.ts && npm test`
Expected: PASS (los tests viejos siguen pasando: `"horizontal"` como string sigue aceptado)

- [ ] **Step 5: Commit**

```bash
git add src/lib/uploads.ts src/lib/__tests__/uploads.test.ts
git commit -m "refactor(uploads): salida por dimensiones + imagenContain (letterbox blur) + guardarWebp"
```

---

### Task 3: Migración 0006 — `alto_banner` + rotador→banner

**Files:**
- Modify: `src/db/schema.ts:46-55`
- Create: `drizzle/0006_*.sql` (generado)

- [ ] **Step 1: Actualizar schema**

En `src/db/schema.ts`, tabla `gruposOferta`:

```ts
export const gruposOferta = pgTable("grupos_oferta", {
  id: serial("id").primaryKey(),
  nombre: text("nombre").notNull(),
  vigenteDesde: timestamp("vigente_desde"),
  vigenteHasta: timestamp("vigente_hasta").notNull(),
  orden: integer("orden").notNull().default(0),
  activo: boolean("activo").notNull().default(true),
  createdAt: timestamp("created_at").notNull().defaultNow(),
  layout: text("layout").notNull().default("cards"), // 'cards' | 'banner' ('rotador' legacy pre-0006)
  altoBanner: integer("alto_banner").notNull().default(1080), // alto del lienzo banner sobre ancho 1920 (320–1080)
});
```

Y el comentario de `ofertas.imagenH` (línea 70): `// versión horizontal 1920×alto_banner del grupo (solo layout banner); 'imagen' sigue siendo la vertical canónica`.

- [ ] **Step 2: Generar migración**

Run: `npx drizzle-kit generate --name banner_alto`
Expected: crea `drizzle/0006_banner_alto.sql` con `ALTER TABLE "grupos_oferta" ADD COLUMN "alto_banner" integer DEFAULT 1080 NOT NULL;`

- [ ] **Step 3: Agregar data-fix al SQL generado**

Editar `drizzle/0006_banner_alto.sql` para que quede:

```sql
ALTER TABLE "grupos_oferta" ADD COLUMN "alto_banner" integer DEFAULT 1080 NOT NULL;--> statement-breakpoint
UPDATE "grupos_oferta" SET "layout" = 'banner' WHERE "layout" = 'rotador';
```

- [ ] **Step 4: Aplicar en local y verificar**

(Requiere el Postgres local de dev en el puerto 5433 corriendo.)

Run: `npx drizzle-kit migrate`
Verify: `psql "$DATABASE_URL" -c "\d grupos_oferta" | grep alto_banner` (o el equivalente con la URL local del `.env`)
Expected: columna `alto_banner integer not null default 1080`; `SELECT count(*) FROM grupos_oferta WHERE layout='rotador'` → 0

- [ ] **Step 5: Commit**

```bash
git add src/db/schema.ts drizzle/
git commit -m "feat(db): grupos_oferta.alto_banner + migra rotador→banner (0006)"
```

---

### Task 4: Server actions de grupos — leer `altoBanner`

**Files:**
- Modify: `src/app/admin/ofertas/grupos/actions.ts`

- [ ] **Step 1: Leer el slider en crear/actualizar**

Agregar al import de `@/lib/oferta-formatos`: `clampAltoBanner`.

En `crearGrupo`, dentro del `.values({ ... })` agregar:

```ts
      altoBanner: clampAltoBanner(formData.get("altoBanner")),
```

En `actualizarGrupo`, dentro del `.set({ ... })` agregar la misma línea.

(Si el form no manda el campo —layout cards—, `clampAltoBanner(null)` → 1080: inocuo.)

- [ ] **Step 2: Typecheck + commit**

Run: `npx tsc --noEmit`
Expected: sin errores

```bash
git add src/app/admin/ofertas/grupos/actions.ts
git commit -m "feat(admin/grupos): persistir altoBanner del form"
```

---

### Task 5: Admin — `LayoutFields` (radios + slider con preview)

**Files:**
- Create: `src/app/admin/ofertas/grupos/LayoutFields.tsx`
- Delete: `src/app/admin/ofertas/grupos/LayoutRadio.tsx`
- Modify: `src/app/admin/ofertas/grupos/page.tsx`, `src/app/admin/ofertas/grupos/[id]/editar/page.tsx`

- [ ] **Step 1: Crear `LayoutFields.tsx`**

Componente client (el slider necesita estado). Reemplaza a `LayoutRadio` manteniendo los names `layout` y sumando `altoBanner`:

```tsx
"use client";

import { useState } from "react";
import {
  LAYOUTS, LAYOUT_LABELS, MAX_PLACAS_BANNER, normalizarLayout, clampAltoBanner, etiquetaRatio,
  ALTO_BANNER_MIN, ALTO_BANNER_MAX, ALTO_BANNER_DEFAULT, type LayoutGrupo,
} from "@/lib/oferta-formatos";

const DESCRIPCIONES: Record<LayoutGrupo, string> = {
  cards: "Varias placas verticales chicas que se deslizan al costado. Ideal para muchas ofertas.",
  banner: `Una placa grande a lo ancho de la pantalla; con 2 o más (máximo ${MAX_PLACAS_BANNER}) van rotando solas.`,
};

// Radios de layout + slider de alto del banner con preview en vivo del marco
export default function LayoutFields({
  defaultLayout = "cards",
  defaultAlto = ALTO_BANNER_DEFAULT,
  tienePlacas = false,
}: {
  defaultLayout?: string;
  defaultAlto?: number;
  tienePlacas?: boolean;
}) {
  const [layout, setLayout] = useState<LayoutGrupo>(normalizarLayout(defaultLayout));
  const [alto, setAlto] = useState(clampAltoBanner(defaultAlto));

  return (
    <fieldset className="grid gap-1.5">
      <legend className="mb-1.5 text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50">
        Formato en el sitio
      </legend>
      <div className="grid gap-2">
        {LAYOUTS.map((l) => (
          <label
            key={l}
            className="flex cursor-pointer items-start gap-3 border border-dark-border bg-dark-card px-3 py-2.5 transition-colors has-[:checked]:border-dorado/60 has-[:checked]:bg-dorado/5 hover:border-dorado/40"
          >
            <input
              type="radio"
              name="layout"
              value={l}
              checked={layout === l}
              onChange={() => setLayout(l)}
              className="mt-0.5 h-4 w-4 cursor-pointer accent-dorado"
            />
            <span className="min-w-0">
              <span className="block text-sm font-semibold text-cream">{LAYOUT_LABELS[l]}</span>
              <span className="mt-0.5 block text-[11px] leading-snug text-cream/50">{DESCRIPCIONES[l]}</span>
            </span>
          </label>
        ))}
      </div>

      {layout === "banner" && (
        <div className="mt-2 border border-dark-border bg-dark-card p-3">
          <div className="flex items-center justify-between">
            <span className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50">
              Alto del banner
            </span>
            <span className="rounded-sm border border-dorado/30 bg-dorado/10 px-2 py-0.5 text-[11px] font-semibold tabular-nums text-dorado">
              {etiquetaRatio(alto)}
            </span>
          </div>
          <input
            type="range"
            name="altoBanner"
            min={ALTO_BANNER_MIN}
            max={ALTO_BANNER_MAX}
            step={5}
            value={alto}
            onChange={(e) => setAlto(Number(e.target.value))}
            className="mt-2 w-full accent-dorado"
          />
          {/* preview en vivo del marco */}
          <div
            className="mt-2 flex w-full max-w-[340px] items-center justify-center border border-dorado/40 bg-dark-soft"
            style={{ aspectRatio: `1920 / ${alto}` }}
          >
            <span className="text-[10px] uppercase tracking-[0.2em] text-cream/30">Así se va a ver el marco</span>
          </div>
          <p className="mt-2 text-[10px] leading-snug text-cream/30">
            Más bajo = banner más finito (tipo franja). Las placas se recortan a este formato.
          </p>
          {tienePlacas && (
            <p className="mt-1 text-[10px] leading-snug text-amber-400">
              ⚠ Si cambiás el alto, volvé a ajustar el encuadre de las placas ya cargadas (mientras tanto se muestran
              centradas con fondo difuminado).
            </p>
          )}
        </div>
      )}
    </fieldset>
  );
}
```

- [ ] **Step 2: Usarlo en las dos páginas y borrar `LayoutRadio`**

En `src/app/admin/ofertas/grupos/page.tsx`: cambiar `import LayoutRadio from "./LayoutRadio";` → `import LayoutFields from "./LayoutFields";` y `<LayoutRadio />` → `<LayoutFields />`.

En `src/app/admin/ofertas/grupos/[id]/editar/page.tsx`: cambiar el import (`../../LayoutFields`) y el uso. La página ya tiene `g`; agregar el conteo de placas para el aviso (import `ofertas` de `@/db/schema`, `db` de `@/db`, `eq` de `drizzle-orm`):

```tsx
  const placas = await db.select({ id: ofertas.id }).from(ofertas).where(eq(ofertas.grupoId, g.id));
```

```tsx
        <LayoutFields defaultLayout={g.layout} defaultAlto={g.altoBanner} tienePlacas={placas.length > 0} />
```

```bash
rm src/app/admin/ofertas/grupos/LayoutRadio.tsx
```

- [ ] **Step 3: Verificar manualmente**

Run: `npm run dev` → `http://localhost:3000/admin/ofertas/grupos`
Expected: al elegir "Banner" aparece el slider; el rectángulo de preview cambia de proporción en vivo y la etiqueta muestra 16:9 / 21:9 / ≈X:1. Crear un grupo banner con alto ~535 y verificar en DB: `alto_banner = 535`.

- [ ] **Step 4: Commit**

```bash
git add -A src/app/admin/ofertas/grupos/
git commit -m "feat(admin/grupos): slider de alto del banner con preview en vivo"
```

---

### Task 6: `MediaInput` — un solo recorte con aspecto del grupo

**Files:**
- Modify: `src/app/admin/ofertas/MediaInput.tsx`
- Modify: `src/app/admin/ofertas/GrupoMediaFields.tsx`

- [ ] **Step 1: Reescribir `MediaInput.tsx`**

Cambios respecto del actual (el resto del archivo se conserva):

1. **Props:** reemplazar `dual?: boolean` por `bannerAlto?: number | null` (número = modo banner con ese alto; null/undefined = modo simple 9:16). `initialUrlH` queda.
2. **Derivados** al tope del componente:

```tsx
  const banner = bannerAlto != null;
  const aspectBanner = bannerAlto != null ? 1920 / bannerAlto : FORMATOS.horizontal.aspect;
  const marcoBanner = { aspectRatio: banner ? `1920 / ${bannerAlto}` : undefined };
```

3. **`BloqueCropper`:** cambiar la prop `horizontal?: boolean` por `aspect: number`, y el marco fijo por style inline. Firma y render:

```tsx
function BloqueCropper({ image, aspect, crop, zoom, onCrop, onZoom, onComplete, titulo, extraTip }: {
  image: string;
  aspect: number;
  crop: { x: number; y: number };
  zoom: number;
  onCrop: (c: { x: number; y: number }) => void;
  onZoom: (z: number) => void;
  onComplete: (a: Area, p: Area) => void;
  titulo: string;
  extraTip?: string;
}) {
  const horizontal = aspect > 1;
  const ancho = horizontal ? "max-w-[420px]" : "max-w-[240px]";
  return (
    <div>
      <div
        className={`relative mx-auto w-full overflow-hidden rounded-sm border-2 border-dorado/40 bg-[#0a0a0a] ${ancho}`}
        style={{ aspectRatio: String(aspect) }}
      >
        <Cropper
          image={image}
          crop={crop}
          zoom={zoom}
          minZoom={0.4}
          maxZoom={3}
          aspect={aspect}
          restrictPosition={false}
          onCropChange={onCrop}
          onZoomChange={onZoom}
          onCropComplete={onComplete}
          objectFit="cover"
        />
      </div>
      {/* slider de zoom y caja de ayuda: idénticos al archivo actual */}
```

Los llamadores verticales pasan `aspect={FORMATOS.vertical.aspect}`; los banner, `aspect={aspectBanner}`.

4. **Eliminar** todo lo del recorte móvil: estado `movilUrl`, ref `movilRef`, `setFileMovil`, `quitarMovil`, el estado `tab`, el input hidden `mediaMovil` y los tabs "💻/📱". En `reset()` quitar las llamadas a `quitarMovil()` y `setTab(...)`.
5. **Modo banner, archivo nuevo (imagen):** un solo cropper usando los estados H existentes (`cropH/zoomH/pixelsH` → hidden `hCrop*` sin tocar el backend):

```tsx
      {url && kind === "imagen" && banner && (
        <BloqueCropper
          image={url}
          aspect={aspectBanner}
          crop={cropH}
          zoom={zoomH}
          onCrop={setCropH}
          onZoom={setZoomH}
          onComplete={onCropHComplete}
          titulo={`Marco del banner (${etiquetaRatio(bannerAlto!)})`}
          extraTip={`Ideal: una placa apaisada de 1920×${bannerAlto}. En el celular se ve la misma franja, más chica.`}
        />
      )}
```

(agregar `etiquetaRatio` al import de `@/lib/oferta-formatos`). El bloque "modo simple" actual (`!dual` → `!banner`) queda igual con `aspect={FORMATOS.vertical.aspect}`.

6. **Modo edición (sin archivo nuevo):**
   - Preview: `const anchoPreview = banner && initialUrlH ? "max-w-[420px]" : "max-w-[240px] aspect-[9/16]"` y agregar `style={banner && initialUrlH ? marcoBanner : undefined}` al div del preview.
   - Botones: en banner solo "Cambiar imagen" + (si `initialUrlH`) un único "Ajustar encuadre" que llama a `iniciarAjusteH`. El botón vertical (`iniciarAjuste`) solo se muestra si `!banner`. Desaparecen los textos "(compu)"/"(celular)".
   - Bloque `ajustando`: en banner renderiza solo el `BloqueCropper` H (`image={initialUrlH}`, `aspect={aspectBanner}`, título `` `Reencuadrá el banner (${etiquetaRatio(bannerAlto!)})` ``); en simple, solo el vertical (como hoy).
   - El warning "no tiene versión apaisada" cambia condición `dual` → `banner` y el texto queda igual.
7. **Dropzone** (sin media): condición `dual` → `banner`; en banner usar `max-w-[420px]` + `style={marcoBanner}` en vez de `aspect-video`, textos: "Arrastrá la imagen del banner" / "o hacé click (se recorta al formato del grupo)".
8. **Validación de video:** mensaje `"Este formato (Banner) solo acepta imágenes."` (condición `dual` → `banner`).
9. **Hidden `tipo`:** igual que hoy.

- [ ] **Step 2: Actualizar `GrupoMediaFields.tsx`**

```tsx
"use client";

import { useState } from "react";
import MediaInput from "./MediaInput";
import { esLayoutHorizontal, etiquetaRatio, clampAltoBanner, LAYOUT_LABELS, normalizarLayout } from "@/lib/oferta-formatos";

type GrupoOption = { id: number; nombre: string; layout: string; altoBanner: number };

// Select de grupo + MediaInput + destacada: el grupo elegido decide el marco del recorte
// (9:16 en cards; 1920×altoBanner en banner).
export default function GrupoMediaFields({
  grupos,
  grupoInicial = "",
  required = true,
  initialUrl = null,
  initialUrlH = null,
  initialTipo = null,
  initialDestacada = false,
}: {
  grupos: GrupoOption[];
  grupoInicial?: string;
  required?: boolean;
  initialUrl?: string | null;
  initialUrlH?: string | null;
  initialTipo?: "imagen" | "video" | null;
  initialDestacada?: boolean;
}) {
  const [grupoId, setGrupoId] = useState(grupoInicial);
  const grupo = grupos.find((g) => String(g.id) === grupoId);
  const layout = normalizarLayout(grupo?.layout);
  const banner = esLayoutHorizontal(layout);
  const alto = banner ? clampAltoBanner(grupo?.altoBanner) : null;

  return (
    <>
      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Grupo
        </label>
        <select
          name="grupoId"
          required
          value={grupoId}
          onChange={(e) => setGrupoId(e.target.value)}
          className="w-full border-b border-dark-border bg-transparent pb-2 text-sm text-cream focus:border-dorado focus:outline-none"
        >
          <option value="" disabled>
            Elegí un grupo
          </option>
          {grupos.map((g) => (
            <option key={g.id} value={g.id} className="bg-dark-soft text-cream">
              {g.nombre} — {LAYOUT_LABELS[normalizarLayout(g.layout)]}
            </option>
          ))}
        </select>
        {banner && (
          <p className="mt-2 text-[11px] leading-snug text-cream/40">
            Este grupo se muestra como <span className="text-dorado">Banner ({etiquetaRatio(alto!)})</span>: la placa se
            recorta a ese formato (en el celular se ve la misma franja) y solo acepta imágenes.
          </p>
        )}
      </div>

      <div>
        <label className="mb-3 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          {banner ? "Imagen de la oferta" : "Imagen / video de la oferta"}
        </label>
        {/* key: cambiar de grupo/alto resetea el picker (evita estados inválidos) */}
        <MediaInput
          key={banner ? `banner-${alto}` : "simple"}
          required={required}
          initialUrl={initialUrl}
          initialUrlH={initialUrlH}
          initialTipo={initialTipo}
          bannerAlto={alto}
        />
      </div>

      <label className="flex cursor-pointer items-center gap-3">
        <input
          type="checkbox"
          name="destacada"
          defaultChecked={initialDestacada}
          className="h-4 w-4 accent-dorado"
        />
        <span className="text-sm text-cream/70">
          {banner
            ? "Marcar como destacada (aparece primera)"
            : "Marcar como destacada (aparece primera y más grande)"}
        </span>
      </label>
    </>
  );
}
```

- [ ] **Step 3: Pasar `altoBanner` desde las páginas**

En `src/app/admin/ofertas/nueva/page.tsx:62` y `src/app/admin/ofertas/[id]/editar/page.tsx:35`, el map de grupos pasa a:

```tsx
grupos={grupos.map((g) => ({ id: g.id, nombre: g.nombre, layout: g.layout, altoBanner: g.altoBanner }))}
```

- [ ] **Step 4: Typecheck + verificación manual**

Run: `npx tsc --noEmit`
Expected: sin errores

Run: `npm run dev` → `/admin/ofertas/nueva`, elegir el grupo banner (alto 535) y arrastrar `/home/karim/Descargas/banner.jpeg`.
Expected: UN solo cropper con marco tipo franja (sin tabs); con zoom-out la imagen entra completa. Todavía **no** publicar (la action se adapta en Task 7).

- [ ] **Step 5: Commit**

```bash
git add src/app/admin/ofertas/MediaInput.tsx src/app/admin/ofertas/GrupoMediaFields.tsx src/app/admin/ofertas/nueva/page.tsx "src/app/admin/ofertas/[id]/editar/page.tsx"
git commit -m "feat(admin/ofertas): cropper único con aspecto del grupo banner (chau doble recorte)"
```

---

### Task 7: Server actions de ofertas — recorte banner + vertical autogenerada

**Files:**
- Modify: `src/app/admin/ofertas/actions.ts`

- [ ] **Step 1: Actualizar imports y helper de grupo**

```ts
import { guardarImagenRecortada, guardarWebp, recortarImagen, imagenContain, uploadsDir } from "@/lib/uploads";
import { leerCrop, esLayoutHorizontal, dimsBanner } from "@/lib/oferta-formatos";
```

Reemplazar `esGrupoHorizontal` por un helper que devuelva la fila (necesitamos `altoBanner`):

```ts
async function getGrupo(grupoId: number) {
  return (await db.select().from(gruposOferta).where(eq(gruposOferta.id, grupoId)).limit(1))[0];
}
```

- [ ] **Step 2: `crearOferta` — rama imagen**

Reemplazar en `crearOferta`: `const horizontal = await esGrupoHorizontal(grupoId);` por:

```ts
  const grupo = await getGrupo(grupoId);
  if (!grupo) throw new Error("Elegí un grupo");
  const horizontal = esLayoutHorizontal(grupo.layout);
```

El mensaje de error del video pasa a `"Este grupo es formato Banner: solo acepta imágenes."`. Reemplazar la rama `else` (imagen, líneas 52–67) por:

```ts
  } else if (horizontal) {
    // un solo recorte al formato del grupo; la 9:16 canónica se autogenera con letterbox blur
    const bufH = await recortarImagen(buf, leerCrop(formData, "h"), dimsBanner(grupo.altoBanner));
    const imagenH = await guardarWebp(bufH);
    const imagen = await guardarWebp(await imagenContain(bufH, "vertical"));
    await db.insert(ofertas).values({ imagen, imagenH, tipo: "imagen", titulo, grupoId, destacada, orden });
  } else {
    const imagen = await guardarImagenRecortada(buf, leerCrop(formData));
    await db.insert(ofertas).values({ imagen, tipo: "imagen", titulo, grupoId, destacada, orden });
  }
```

(Ya no se lee `mediaMovil` en ningún lado.)

- [ ] **Step 3: `actualizarOferta`**

Reemplazar `const horizontal = ... await esGrupoHorizontal(grupoId) : false;` por:

```ts
  const grupo = grupoId && !Number.isNaN(grupoId) ? await getGrupo(grupoId) : undefined;
  const horizontal = esLayoutHorizontal(grupo?.layout);
```

Rama "media nueva" (imagen), reemplazar líneas 103–110 por:

```ts
    } else {
      if (horizontal && grupo) {
        const bufH = await recortarImagen(buf, cropH, dimsBanner(grupo.altoBanner));
        cambios.imagenH = await guardarWebp(bufH);
        cambios.imagen = await guardarWebp(await imagenContain(bufH, "vertical"));
      } else {
        cambios.imagen = await guardarImagenRecortada(buf, crop);
        cambios.imagenH = null;
      }
      cambios.tipo = "imagen";
      cambios.poster = null;
    }
```

Rama "sin media nueva → re-encuadre" (líneas 113–130), reemplazar por:

```ts
    if (horizontal && grupo && cropH && actual.imagenH) {
      // banner: re-recorta la horizontal desde el archivo actual y regenera la vertical canónica
      const actualPathH = path.join(uploadsDir(), path.basename(new URL(actual.imagenH, "http://x").pathname));
      const bufH = await fs.readFile(actualPathH).catch(() => null);
      if (bufH) {
        const nuevoH = await recortarImagen(bufH, cropH, dimsBanner(grupo.altoBanner));
        cambios.imagenH = await guardarWebp(nuevoH);
        cambios.imagen = await guardarWebp(await imagenContain(nuevoH, "vertical"));
        aBorrar.push(actual.imagenH, actual.imagen);
      }
    } else if (!horizontal && crop && actual.tipo === "imagen") {
      const actualPath = path.join(uploadsDir(), path.basename(new URL(actual.imagen, "http://x").pathname));
      const buf = await fs.readFile(actualPath).catch(() => null);
      if (buf) {
        cambios.imagen = await guardarImagenRecortada(buf, crop);
        aBorrar.push(actual.imagen);
      }
      // si el archivo no existe → conservar sin romper
    }
```

- [ ] **Step 4: Suite + verificación E2E local**

Run: `npm test && npx tsc --noEmit`
Expected: PASS

Run: `npm run dev` → publicar una oferta con `banner.jpeg` en el grupo banner (alto 535).
Expected: se crea; en `uploads/` hay dos webp — verificar con `python3 -c "from PIL import Image; ..."` o `identify uploads/*.webp`: uno 1920×535 y uno 1080×1920 (franja centrada sobre blur). Probar también "Ajustar encuadre" desde editar.

- [ ] **Step 5: Commit**

```bash
git add src/app/admin/ofertas/actions.ts
git commit -m "feat(ofertas): recorte único 1920×altoBanner + vertical canónica autogenerada"
```

---

### Task 8: Público — `OfertasBanner` con alto dinámico + fallback contain/blur

**Files:**
- Modify: `src/components/OfertasBanner.tsx`, `src/components/GrupoOfertas.tsx`, `src/components/Ofertas.tsx`

- [ ] **Step 1: `OfertasBanner` — prop `alto` y marco dinámico**

Firma:

```tsx
export default function OfertasBanner({
  ofertas: items,
  autoplay = false,
  alto = 1080,
}: {
  ofertas: Oferta[]
  autoplay?: boolean
  alto?: number
}) {
```

Reemplazar el render de cada slide (líneas 93–128) por:

```tsx
        {items.map((o) => (
          <div
            key={o.id}
            className="relative w-full overflow-hidden border border-dark-border bg-dark-card"
            style={{ aspectRatio: `1920 / ${alto}` }}
          >
            {o.tipo === 'imagen' && o.imagenH ? (
              <>
                {/* contain sobre fondo blur: si el archivo coincide con el aspecto llena exacto;
                    si es de un alto viejo, queda centrado con blur (fallback WYSIWYG) */}
                {/* eslint-disable-next-line @next/next/no-img-element */}
                <img
                  src={o.imagenH}
                  alt=""
                  aria-hidden
                  className="absolute inset-0 h-full w-full scale-110 object-cover blur-2xl"
                />
                <OfertaMedia
                  tipo={o.tipo}
                  imagen={o.imagenH}
                  titulo={o.titulo}
                  className="relative h-full w-full object-contain"
                />
              </>
            ) : (
              <>
                {/* sin versión apaisada (placas legacy / video): vertical centrada sobre fondo difuminado */}
                {/* eslint-disable-next-line @next/next/no-img-element */}
                <img
                  src={o.tipo === 'video' ? o.poster ?? o.imagen : o.imagen}
                  alt=""
                  aria-hidden
                  className="absolute inset-0 h-full w-full scale-110 object-cover blur-2xl"
                />
                <div className="relative mx-auto h-full aspect-[9/16]">
                  <OfertaMedia
                    tipo={o.tipo}
                    imagen={o.imagen}
                    poster={o.poster}
                    titulo={o.titulo}
                    className="h-full w-full object-cover"
                  />
                </div>
              </>
            )}
          </div>
        ))}
```

(Cambios clave: sin `aspect-[9/16] ... sm:aspect-video`, el blur ya no lleva `hidden sm:block`, y la imagen principal usa `object-contain` con `imagenH` en todas las pantallas — chau `<picture>`/`imagenDesktop` acá.)

Actualizar el comentario del componente (líneas 11–13): "Banner full-width: 1 placa fija, 2+ rotan (una por vista). Marco `1920/alto` del grupo en todas las pantallas."

- [ ] **Step 2: `GrupoOfertas` — pasar el alto**

Firma y uso (sobre lo ya tocado en Task 1):

```tsx
export default function GrupoOfertas({
  nombre, vigenteHasta, items, autoplay = false, layout = 'cards', altoBanner = 1080,
}: { nombre: string; vigenteHasta: string; items: Oferta[]; autoplay?: boolean; layout?: string; altoBanner?: number }) {
```

```tsx
        <OfertasBanner ofertas={items.slice(0, MAX_PLACAS_BANNER)} autoplay={autoplay} alto={altoBanner} />
```

- [ ] **Step 3: `Ofertas.tsx` — pasar `grupo.altoBanner`**

```tsx
          <GrupoOfertas
            key={grupo.id}
            nombre={grupo.nombre}
            vigenteHasta={grupo.vigenteHasta.toISOString()}
            items={items}
            autoplay={autoplay}
            layout={grupo.layout}
            altoBanner={grupo.altoBanner}
          />
```

- [ ] **Step 4: Verificación manual**

Run: `npm run dev` → home local.
Expected: el grupo banner (alto 535) se ve como franja sin blur sobrante (el recorte coincide exacto); en viewport mobile (devtools) la misma franja a ancho completo. Con 2 placas: rotan sin saltar de altura. Un grupo banner 1080 legacy se sigue viendo 16:9.

- [ ] **Step 5: Commit**

```bash
git add src/components/OfertasBanner.tsx src/components/GrupoOfertas.tsx src/components/Ofertas.tsx
git commit -m "feat(ofertas): banner público con alto dinámico por grupo (todas las pantallas)"
```

---

### Task 9: Admin lista de ofertas — miniaturas al aspecto del grupo

**Files:**
- Modify: `src/app/admin/ofertas/page.tsx`

- [ ] **Step 1: Miniaturas con aspecto dinámico**

En el render de placas (líneas ~172–176), el contenedor de la miniatura horizontal pasa de `aspect-video` fijo a estilo inline con el alto del grupo:

```tsx
                            <div key={o.id} className={horizontal ? "w-48" : "w-32"}>
                              <div
                                className={`relative overflow-hidden border bg-dark-soft ${
                                  horizontal ? "" : "aspect-[9/16]"
                                } ${o.destacada ? "border-dorado" : "border-dark-border"}`}
                                style={horizontal ? { aspectRatio: `1920 / ${g.altoBanner}` } : undefined}
                                title={o.titulo ?? undefined}
                              >
```

- [ ] **Step 2: Verificar + commit**

Run: `npx tsc --noEmit` y mirar `/admin/ofertas` en el dev server.
Expected: las miniaturas del grupo banner se ven como franjas.

```bash
git add src/app/admin/ofertas/page.tsx
git commit -m "feat(admin/ofertas): miniaturas al aspecto real del grupo banner"
```

---

### Task 10: Limpieza de referencias a rotador / doble versión

**Files:**
- Modify: los que devuelva el grep

- [ ] **Step 1: Barrer textos y comentarios**

Run: `grep -rni "rotador\|dos versiones\|versión apaisada y vertical\|mediaMovil" src/ --include=*.ts --include=*.tsx`

Actualizar lo que quede (esperado: solo comentarios/copys; los comentarios de `schema.ts` ya se tocaron en Task 3). Verificar en particular que no queden menciones a "Rotador" en labels del admin ni ayuda del picker.

- [ ] **Step 2: Suite completa + build**

Run: `npm test && npm run build`
Expected: tests PASS, build OK (el build no alcanza la DB: las secciones con DB son `force-dynamic`, es lo esperado).

- [ ] **Step 3: Commit**

```bash
git add -A
git commit -m "chore(ofertas): limpieza de referencias a rotador y doble recorte"
```

---

### Task 11: Verificación E2E local completa

- [ ] **Step 1: Flujo completo con la imagen real**

Con `npm run dev`:
1. Crear grupo "Banner finde" layout Banner, alto ≈535 (etiqueta ≈3.6:1).
2. Cargar `/home/karim/Descargas/banner.jpeg` con zoom-out hasta que entre completa → publicar.
3. Home: la franja se ve completa, sin blur sobrante, misma franja en mobile (devtools responsive).
4. Agregar una 2ª placa cualquiera → rotan con flechas/dots, sin saltos de altura; autoplay a los 6s en desktop.
5. Editar el grupo → subir el alto a 1080 → aparece el aviso de re-recorte; la home muestra la placa vieja centrada con blur (fallback). Re-ajustar encuadre de la placa → llena el marco.
6. Grupo cards sigue funcionando igual (imagen y video).

- [ ] **Step 2: Cierre de tarea (repo docs)**

Marcar la tarea en `docs/PENDIENTES.md` del repo CarnesDeMiCampo y agregar gotchas nuevos al `docs/SOP.md` si surgieron.

---

### Task 12: Deploy a staging (requiere a Franco para la migración)

Workflow acordado: iterar local, un solo deploy por tanda aprobable.

- [ ] **Step 1: Push**

```bash
git push origin master
```

- [ ] **Step 2: Deploy en VPS + migración 0006 a mano**

El clasificador de auto-mode bloquea DDL remoto: **Franco corre por `!` los comandos SSH** siguiendo la receta del SOP (docs repo, sección deploy staging): pull + build del stack en `/opt/cdmc-src`, aplicar `drizzle/0006_banner_alto.sql` vía `docker exec psql` e insertar la fila en `drizzle.__drizzle_migrations` con el sha256 del `.sql` (mismo procedimiento que la 0005).

- [ ] **Step 3: Smoke test en staging**

Repetir los pasos 1–3 del E2E en `https://cdmc.sbflows.com` con el admin de staging.
