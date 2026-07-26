# ABM de productos (Etapa 1) — Implementation Plan

> **EJECUTADO Y COMPLETO — 26-jul-2026.** 10 commits `4e75bd6..d67495f`, mergeados a `main`
> por fast-forward. 71 tests verdes (55 baseline + 16 nuevos), `tsc` limpio, `next build` OK.
> Las 7 verificaciones manuales del Task 10 pasaron contra la DB de dev y el sitio real.
> Ningún paso del plan requirió corrección: todas las firmas que asumía
> (`guardarImagenRecortada`, `leerCrop`, `requireAdmin`, `SubmitButton`, `slugify`) coincidían,
> y `CowDiagram` aceptó `mode='selector'` sin tocarlo, como estaba previsto.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que el cliente cree, edite y borre productos desde `/admin/productos`, con foto recortada y el corte de la vaca asignado desde el diagrama.

**Architecture:** las server actions quedan finitas (auth + parseo del FormData + redirect) y toda la escritura en base vive en un repositorio `src/db/productos-repo.ts` que sí se puede testear con vitest. Los helpers puros (slug único, métodos de cocción, formato de foto) van a `src/lib/producto-form.ts`. Los componentes de UI son client components chicos y de una sola responsabilidad, montados por un `ProductoForm` que comparten alta y edición. El pipeline de imágenes (`recortarImagen` → `guardarWebp`) y `leerCrop` se reutilizan tal cual de ofertas.

**Tech Stack:** Next 16 (App Router, server actions), Drizzle ORM sobre Postgres, sharp, react-easy-crop, vitest, Tailwind v4.

**Spec:** `docs/superpowers/specs/2026-07-24-abm-productos-cortes-design.md` (Etapa 1).

---

## Antes de empezar

El Postgres de dev tiene que estar levantado o los tests de base fallan con `ECONNREFUSED`:

```bash
cd ~/Documentos/Sardi/liniersWebs/cdmc-web
docker compose up -d db      # puerto 5433
npm test                     # baseline: 55 tests verdes
```

## Estructura de archivos

**Se crean:**

| Archivo | Responsabilidad |
|---|---|
| `src/lib/producto-form.ts` | helpers puros: slug único, métodos de cocción, formato 4:3 |
| `src/lib/__tests__/producto-form.test.ts` | tests de los helpers |
| `src/db/productos-repo.ts` | escritura en base: crear, actualizar, borrar, toggles, reordenar |
| `src/db/__tests__/productos-repo.test.ts` | tests del repositorio contra la DB de dev |
| `src/app/admin/productos/actions.ts` | server actions (auth + FormData + revalidate + redirect) |
| `src/app/admin/productos/page.tsx` | lista de productos |
| `src/app/admin/productos/nuevo/page.tsx` | alta |
| `src/app/admin/productos/[id]/editar/page.tsx` | edición |
| `src/app/admin/productos/ProductoForm.tsx` | formulario compartido alta/edición |
| `src/app/admin/productos/FotoInput.tsx` | cropper 4:3 + hidden inputs de recorte |
| `src/app/admin/productos/MetodosInput.tsx` | métodos de cocción como etiquetas |
| `src/app/admin/productos/CortePicker.tsx` | vaca en modo selector + hidden input |
| `src/app/admin/productos/BorrarProductoButton.tsx` | borrar con confirmación |
| `src/app/admin/productos/ToggleProductoButton.tsx` | switch destacado/activo |

**Se modifican:**

| Archivo | Cambio |
|---|---|
| `src/db/queries.ts` | agregar `getProductosAdmin`, `getProductoById`, `getSlugsProductos` |
| `src/app/admin/page.tsx` | tarjeta de acceso a Productos |
| `src/app/admin/layout.tsx` | link "Productos" en la AdminNav |

**No se toca:** `CowDiagram.tsx` (ya soporta `mode='selector'`), el pipeline de `src/lib/uploads.ts`, el schema de base (esta etapa no lleva migración).

---

### Task 1: Helpers puros del formulario

**Files:**
- Create: `src/lib/producto-form.ts`
- Test: `src/lib/__tests__/producto-form.test.ts`

- [x] **Step 1: Escribir el test que falla**

```ts
// src/lib/__tests__/producto-form.test.ts
import { describe, it, expect } from "vitest";
import { siguienteSlugLibre, parsearMetodos, FORMATO_PRODUCTO } from "@/lib/producto-form";

describe("siguienteSlugLibre", () => {
  it("devuelve el base cuando está libre", () => {
    expect(siguienteSlugLibre("asado-de-tira", [])).toBe("asado-de-tira");
  });
  it("sufija con -2 cuando el base está tomado", () => {
    expect(siguienteSlugLibre("asado-de-tira", ["asado-de-tira"])).toBe("asado-de-tira-2");
  });
  it("salta hasta el primer sufijo libre", () => {
    expect(siguienteSlugLibre("asado", ["asado", "asado-2", "asado-3"])).toBe("asado-4");
  });
  it("ignora el slug propio al editar", () => {
    expect(siguienteSlugLibre("asado", ["asado"], "asado")).toBe("asado");
  });
});

describe("parsearMetodos", () => {
  it("separa por líneas y recorta espacios", () => {
    expect(parsearMetodos("Parrilla\n  Horno  \n")).toEqual(["Parrilla", "Horno"]);
  });
  it("descarta repetidos sin distinguir mayúsculas", () => {
    expect(parsearMetodos("Parrilla\nparrilla\nPARRILLA")).toEqual(["Parrilla"]);
  });
  it("sin valor devuelve lista vacía", () => {
    expect(parsearMetodos(null)).toEqual([]);
    expect(parsearMetodos("   ")).toEqual([]);
  });
});

describe("FORMATO_PRODUCTO", () => {
  it("es 4:3, el aspecto de ProductoCard", () => {
    expect(FORMATO_PRODUCTO.w / FORMATO_PRODUCTO.h).toBeCloseTo(4 / 3, 5);
  });
});
```

- [x] **Step 2: Correr el test y verificar que falla**

Run: `npx vitest run src/lib/__tests__/producto-form.test.ts`
Expected: FAIL — `Failed to resolve import "@/lib/producto-form"`.

- [x] **Step 3: Escribir la implementación mínima**

```ts
// src/lib/producto-form.ts
// Helpers puros del ABM de productos. Sin node ni "use server": importable
// desde server y client.

export const FORMATO_PRODUCTO = { w: 1200, h: 900, aspect: 4 / 3 } as const;

/** Primer slug libre a partir de `base`. `propio` permite que un producto
 *  conserve su slug al editarse sin que se auto-colisione. */
export function siguienteSlugLibre(base: string, tomados: string[], propio?: string): string {
  const ocupados = new Set(tomados.filter((s) => s !== propio));
  if (!ocupados.has(base)) return base;
  for (let i = 2; ; i++) {
    const candidato = `${base}-${i}`;
    if (!ocupados.has(candidato)) return candidato;
  }
}

/** Textarea/etiquetas (una por línea) → array limpio y sin repetidos. */
export function parsearMetodos(valor: FormDataEntryValue | null): string[] {
  if (typeof valor !== "string") return [];
  const vistos = new Set<string>();
  const salida: string[] = [];
  for (const linea of valor.split("\n")) {
    const m = linea.trim();
    if (!m) continue;
    const clave = m.toLowerCase();
    if (vistos.has(clave)) continue;
    vistos.add(clave);
    salida.push(m);
  }
  return salida;
}
```

- [x] **Step 4: Correr el test y verificar que pasa**

Run: `npx vitest run src/lib/__tests__/producto-form.test.ts`
Expected: PASS — 8 tests.

- [x] **Step 5: Commit**

```bash
git add src/lib/producto-form.ts src/lib/__tests__/producto-form.test.ts
git commit -m "$(cat <<'EOF'
feat(productos): helpers de slug único, métodos y formato 4:3

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 2: Queries de lectura para el panel

**Files:**
- Modify: `src/db/queries.ts` (agregar al final)
- Test: `src/db/__tests__/queries.test.ts` (agregar un `describe`)

- [x] **Step 1: Escribir el test que falla**

Agregar al final de `src/db/__tests__/queries.test.ts`:

```ts
describe("queries del panel de productos", () => {
  it("getProductosAdmin incluye inactivos y trae el nombre de categoría", async () => {
    const { getProductosAdmin } = await import("@/db/queries");
    const rows = await getProductosAdmin();
    const publicos = await getProductosByCategoria();
    expect(rows.length).toBeGreaterThanOrEqual(publicos.length);
    expect(rows[0]).toHaveProperty("categoriaNombre");
  });
  it("getProductoById devuelve undefined si no existe", async () => {
    const { getProductoById } = await import("@/db/queries");
    expect(await getProductoById(999999)).toBeUndefined();
  });
  it("getSlugsProductos devuelve strings sin repetir", async () => {
    const { getSlugsProductos } = await import("@/db/queries");
    const slugs = await getSlugsProductos();
    expect(new Set(slugs).size).toBe(slugs.length);
  });
});
```

- [x] **Step 2: Correr el test y verificar que falla**

Run: `npx vitest run src/db/__tests__/queries.test.ts`
Expected: FAIL — `getProductosAdmin is not a function`.

- [x] **Step 3: Escribir la implementación**

Agregar al final de `src/db/queries.ts` (los imports de `productos`, `categorias` y `eq` ya existen en el archivo):

```ts
export async function getProductosAdmin() {
  return db
    .select({
      id: productos.id,
      nombre: productos.nombre,
      slug: productos.slug,
      imagen: productos.imagen,
      cutId: productos.cutId,
      destacado: productos.destacado,
      activo: productos.activo,
      orden: productos.orden,
      categoriaNombre: categorias.nombre,
    })
    .from(productos)
    .leftJoin(categorias, eq(productos.categoriaId, categorias.id))
    .orderBy(productos.orden, productos.id);
}

export async function getProductoById(id: number) {
  return (await db.select().from(productos).where(eq(productos.id, id)).limit(1))[0];
}

export async function getSlugsProductos() {
  return (await db.select({ slug: productos.slug }).from(productos)).map((r) => r.slug);
}
```

- [x] **Step 4: Correr el test y verificar que pasa**

Run: `npx vitest run src/db/__tests__/queries.test.ts`
Expected: PASS — los 3 nuevos incluidos.

- [x] **Step 5: Commit**

```bash
git add src/db/queries.ts src/db/__tests__/queries.test.ts
git commit -m "$(cat <<'EOF'
feat(productos): queries de lectura para el panel

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 3: Repositorio de escritura

Toda la escritura vive acá para poder testearla: las server actions no se pueden ejecutar
en vitest porque `revalidatePath` y `redirect` necesitan contexto de request.

**Files:**
- Create: `src/db/productos-repo.ts`
- Test: `src/db/__tests__/productos-repo.test.ts`

- [x] **Step 1: Escribir el test que falla**

```ts
// src/db/__tests__/productos-repo.test.ts
import { describe, it, expect, afterEach } from "vitest";
import {
  crearProducto,
  actualizarProducto,
  borrarProducto,
  setBandera,
  reordenarProductos,
} from "@/db/productos-repo";
import { getProductoById, getProductosAdmin } from "@/db/queries";

const creados: number[] = [];

afterEach(async () => {
  for (const id of creados.splice(0)) await borrarProducto(id).catch(() => {});
});

async function nuevoDePrueba(nombre = "Producto de prueba") {
  const id = await crearProducto({
    nombre,
    slug: `test-${nombre.toLowerCase().replace(/\W+/g, "-")}-${creados.length}`,
    categoriaId: null,
    imagen: null,
    badge: null,
    descripcion: "Descripción de prueba",
    metodos: ["Parrilla"],
    coccion: null,
    historia: null,
    proTip: null,
    cutId: null,
    destacado: false,
    activo: true,
    orden: 99,
  });
  creados.push(id);
  return id;
}

describe("productos-repo", () => {
  it("crearProducto devuelve el id y el producto queda legible", async () => {
    const id = await nuevoDePrueba();
    const p = await getProductoById(id);
    expect(p?.nombre).toBe("Producto de prueba");
    expect(p?.metodos).toEqual(["Parrilla"]);
  });

  it("actualizarProducto cambia solo los campos enviados", async () => {
    const id = await nuevoDePrueba();
    await actualizarProducto(id, { nombre: "Renombrado", cutId: "vacio" });
    const p = await getProductoById(id);
    expect(p?.nombre).toBe("Renombrado");
    expect(p?.cutId).toBe("vacio");
    expect(p?.descripcion).toBe("Descripción de prueba");
  });

  it("borrarProducto devuelve la fila borrada para poder limpiar su imagen", async () => {
    const id = await nuevoDePrueba();
    const borrado = await borrarProducto(id);
    expect(borrado?.id).toBe(id);
    expect(await getProductoById(id)).toBeUndefined();
    creados.splice(creados.indexOf(id), 1);
  });

  it("setBandera prende y apaga destacado y activo", async () => {
    const id = await nuevoDePrueba();
    await setBandera(id, "destacado", true);
    expect((await getProductoById(id))?.destacado).toBe(true);
    await setBandera(id, "activo", false);
    expect((await getProductoById(id))?.activo).toBe(false);
  });

  it("reordenarProductos escribe el orden según la posición en el array", async () => {
    const a = await nuevoDePrueba("Prueba A");
    const b = await nuevoDePrueba("Prueba B");
    await reordenarProductos([b, a]);
    expect((await getProductoById(b))?.orden).toBe(0);
    expect((await getProductoById(a))?.orden).toBe(1);
    const todos = await getProductosAdmin();
    expect(todos.find((p) => p.id === b)!.orden).toBe(0);
  });
});
```

- [x] **Step 2: Correr el test y verificar que falla**

Run: `npx vitest run src/db/__tests__/productos-repo.test.ts`
Expected: FAIL — `Failed to resolve import "@/db/productos-repo"`.

- [x] **Step 3: Escribir la implementación**

```ts
// src/db/productos-repo.ts
import { db } from "@/db";
import { productos } from "@/db/schema";
import { eq } from "drizzle-orm";

export type DatosProducto = typeof productos.$inferInsert;

export async function crearProducto(datos: DatosProducto): Promise<number> {
  const [fila] = await db.insert(productos).values(datos).returning({ id: productos.id });
  return fila.id;
}

export async function actualizarProducto(id: number, cambios: Partial<DatosProducto>) {
  await db
    .update(productos)
    .set({ ...cambios, updatedAt: new Date() })
    .where(eq(productos.id, id));
}

/** Devuelve la fila borrada para que el llamador limpie su imagen del disco. */
export async function borrarProducto(id: number) {
  const [borrado] = await db.delete(productos).where(eq(productos.id, id)).returning();
  return borrado;
}

export async function setBandera(id: number, campo: "destacado" | "activo", valor: boolean) {
  await db
    .update(productos)
    .set({ [campo]: valor, updatedAt: new Date() })
    .where(eq(productos.id, id));
}

export async function reordenarProductos(ids: number[]) {
  await Promise.all(
    ids.map((id, i) => db.update(productos).set({ orden: i }).where(eq(productos.id, id))),
  );
}
```

- [x] **Step 4: Correr el test y verificar que pasa**

Run: `npx vitest run src/db/__tests__/productos-repo.test.ts`
Expected: PASS — 5 tests. El `afterEach` deja la base como estaba.

- [x] **Step 5: Commit**

```bash
git add src/db/productos-repo.ts src/db/__tests__/productos-repo.test.ts
git commit -m "$(cat <<'EOF'
feat(productos): repositorio de escritura con tests

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 4: Server actions

**Files:**
- Create: `src/app/admin/productos/actions.ts`

No lleva test automático: `revalidatePath` y `redirect` requieren contexto de request.
La lógica testeable ya vive en Task 1 y Task 3. Se verifica con `tsc` y a mano en Task 9.

- [x] **Step 1: Escribir el archivo completo**

```ts
// src/app/admin/productos/actions.ts
"use server";
import { requireAdmin } from "@/lib/auth-guard";
import { getProductoById, getSlugsProductos } from "@/db/queries";
import {
  crearProducto as crearEnDb,
  actualizarProducto as actualizarEnDb,
  borrarProducto as borrarEnDb,
  setBandera,
  type DatosProducto,
} from "@/db/productos-repo";
import { guardarImagenRecortada, uploadsDir } from "@/lib/uploads";
import { leerCrop } from "@/lib/oferta-formatos";
import { slugify } from "@/lib/slug";
import { siguienteSlugLibre, parsearMetodos, FORMATO_PRODUCTO } from "@/lib/producto-form";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { promises as fs } from "node:fs";
import path from "node:path";

async function borrarArchivo(url: string | null | undefined) {
  if (!url) return;
  await fs.rm(path.join(uploadsDir(), path.basename(url)), { force: true }).catch(() => {});
}

function texto(formData: FormData, campo: string): string | null {
  const v = formData.get(campo);
  return typeof v === "string" && v.trim() ? v.trim() : null;
}

/** Procesa la foto subida al formato 4:3. Devuelve null si no subieron nada. */
async function guardarFoto(formData: FormData): Promise<string | null> {
  const file = formData.get("foto") as File | null;
  if (!file || file.size === 0) return null;
  const buf = Buffer.from(await file.arrayBuffer());
  return guardarImagenRecortada(buf, leerCrop(formData), {
    w: FORMATO_PRODUCTO.w,
    h: FORMATO_PRODUCTO.h,
  });
}

function camposComunes(formData: FormData) {
  const categoriaId = Number(formData.get("categoriaId"));
  return {
    nombre: texto(formData, "nombre") ?? "",
    categoriaId: Number.isFinite(categoriaId) && categoriaId > 0 ? categoriaId : null,
    badge: texto(formData, "badge"),
    descripcion: texto(formData, "descripcion"),
    metodos: parsearMetodos(formData.get("metodos")),
    coccion: texto(formData, "coccion"),
    historia: texto(formData, "historia"),
    proTip: texto(formData, "proTip"),
    cutId: texto(formData, "cutId"),
    destacado: formData.get("destacado") === "on",
    activo: formData.get("activo") === "on",
  };
}

function refrescar(slug?: string | null) {
  revalidatePath("/admin/productos");
  revalidatePath("/productos");
  revalidatePath("/");
  if (slug) revalidatePath(`/producto/${slug}`);
}

export async function crearProductoAction(formData: FormData) {
  await requireAdmin();
  const comunes = camposComunes(formData);
  if (!comunes.nombre) throw new Error("El nombre es obligatorio");

  const base = slugify(texto(formData, "slug") ?? comunes.nombre);
  const slug = siguienteSlugLibre(base, await getSlugsProductos());
  const orden = Number(formData.get("orden")) || 0;

  const datos: DatosProducto = {
    ...comunes,
    slug,
    imagen: await guardarFoto(formData),
    orden,
  };
  await crearEnDb(datos);

  refrescar(slug);
  redirect("/admin/productos");
}

export async function actualizarProductoAction(id: number, formData: FormData) {
  await requireAdmin();
  const actual = await getProductoById(id);
  if (!actual) throw new Error("Producto no encontrado");

  const comunes = camposComunes(formData);
  if (!comunes.nombre) throw new Error("El nombre es obligatorio");

  const base = slugify(texto(formData, "slug") ?? comunes.nombre);
  const slug = siguienteSlugLibre(base, await getSlugsProductos(), actual.slug);

  const cambios: Partial<DatosProducto> = {
    ...comunes,
    slug,
    orden: Number(formData.get("orden")) || actual.orden,
  };

  const nueva = await guardarFoto(formData);
  if (nueva) cambios.imagen = nueva;

  await actualizarEnDb(id, cambios);
  if (nueva) await borrarArchivo(actual.imagen);

  refrescar(slug);
  if (slug !== actual.slug) revalidatePath(`/producto/${actual.slug}`);
  redirect("/admin/productos");
}

export async function borrarProductoAction(id: number) {
  await requireAdmin();
  const borrado = await borrarEnDb(id);
  if (borrado) await borrarArchivo(borrado.imagen);
  refrescar(borrado?.slug);
}

export async function toggleBanderaAction(id: number, campo: "destacado" | "activo", valor: boolean) {
  await requireAdmin();
  await setBandera(id, campo, valor);
  refrescar();
}
```

No se expone una acción de reordenar: el `orden` se edita como número en el formulario. La
función `reordenarProductos` queda en el repositorio (testeada) para el día que se pida
arrastrar, y por eso no aparece entre los imports de este archivo.

- [x] **Step 2: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida (código de salida 0).

- [x] **Step 3: Commit**

```bash
git add src/app/admin/productos/actions.ts
git commit -m "$(cat <<'EOF'
feat(admin/productos): server actions de alta, edición y borrado

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 5: FotoInput (cropper 4:3)

No se reutiliza `MediaInput` de ofertas: está atado a video, a los formatos 9:16/16:9 y al
alto de banner. Este es su primo chico, sólo imagen y un aspecto fijo.

**Files:**
- Create: `src/app/admin/productos/FotoInput.tsx`

- [x] **Step 1: Escribir el componente**

```tsx
// src/app/admin/productos/FotoInput.tsx
"use client";

import { useCallback, useRef, useState } from "react";
import Cropper, { type Area } from "react-easy-crop";
import { FORMATO_PRODUCTO } from "@/lib/producto-form";

const MAX_IMAGEN = 10 * 1024 * 1024;

export default function FotoInput({ actual }: { actual?: string | null }) {
  const [preview, setPreview] = useState<string | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [crop, setCrop] = useState({ x: 0, y: 0 });
  const [zoom, setZoom] = useState(1);
  const [area, setArea] = useState<Area | null>(null);
  const inputRef = useRef<HTMLInputElement>(null);

  const onFile = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;
    if (file.size > MAX_IMAGEN) {
      setError("La imagen supera los 10 MB. Probá con una más liviana.");
      e.target.value = "";
      return;
    }
    setError(null);
    setPreview(URL.createObjectURL(file));
    setCrop({ x: 0, y: 0 });
    setZoom(1);
  };

  const onComplete = useCallback((_: Area, px: Area) => setArea(px), []);

  return (
    <div className="space-y-3">
      <label className="block text-[10px] uppercase tracking-[0.2em] text-cream/40">Foto</label>

      {!preview && actual && (
        <img src={actual} alt="" className="w-40 border border-dark-border object-cover" />
      )}

      {preview && (
        <>
          <div
            className="relative mx-auto w-full max-w-[420px] overflow-hidden border-2 border-dorado/40 bg-[#0a0a0a]"
            style={{ aspectRatio: String(FORMATO_PRODUCTO.aspect) }}
          >
            <Cropper
              image={preview}
              crop={crop}
              zoom={zoom}
              minZoom={0.4}
              maxZoom={3}
              aspect={FORMATO_PRODUCTO.aspect}
              restrictPosition={false}
              onCropChange={setCrop}
              onZoomChange={setZoom}
              onCropComplete={onComplete}
              objectFit="cover"
            />
          </div>
          <div className="mx-auto flex w-full max-w-[420px] items-center gap-3">
            <span className="text-[10px] uppercase tracking-[0.2em] text-cream/40">Zoom</span>
            <input
              type="range"
              min={0.4}
              max={3}
              step={0.01}
              value={zoom}
              onChange={(e) => setZoom(Number(e.target.value))}
              className="flex-1 accent-dorado"
            />
          </div>
          <p className="text-center text-[11px] text-cream/40">
            El marco es 4:3, el mismo de las tarjetas del catálogo. Alejá el zoom si querés que
            entre completa: el sobrante se rellena difuminado.
          </p>
        </>
      )}

      <input
        ref={inputRef}
        type="file"
        name="foto"
        accept="image/*"
        onChange={onFile}
        className="block w-full text-xs text-cream/60 file:mr-3 file:cursor-pointer file:border file:border-dark-border file:bg-dark-card file:px-3 file:py-1.5 file:text-[11px] file:uppercase file:tracking-wider file:text-cream/70"
      />
      {error && <p className="text-[11px] text-red-400">{error}</p>}
      {actual && !preview && (
        <p className="text-[11px] text-cream/40">Dejalo vacío para conservar la foto actual.</p>
      )}

      <input type="hidden" name="cropX" value={area?.x ?? ""} />
      <input type="hidden" name="cropY" value={area?.y ?? ""} />
      <input type="hidden" name="cropW" value={area?.width ?? ""} />
      <input type="hidden" name="cropH" value={area?.height ?? ""} />
    </div>
  );
}
```

- [x] **Step 2: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [x] **Step 3: Commit**

```bash
git add src/app/admin/productos/FotoInput.tsx
git commit -m "$(cat <<'EOF'
feat(admin/productos): cropper 4:3 para la foto del producto

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 6: MetodosInput (etiquetas)

**Files:**
- Create: `src/app/admin/productos/MetodosInput.tsx`

- [x] **Step 1: Escribir el componente**

```tsx
// src/app/admin/productos/MetodosInput.tsx
"use client";

import { useState } from "react";

export default function MetodosInput({ iniciales = [] }: { iniciales?: string[] }) {
  const [metodos, setMetodos] = useState<string[]>(iniciales);
  const [borrador, setBorrador] = useState("");

  const agregar = () => {
    const v = borrador.trim();
    if (!v) return;
    if (metodos.some((m) => m.toLowerCase() === v.toLowerCase())) {
      setBorrador("");
      return;
    }
    setMetodos([...metodos, v]);
    setBorrador("");
  };

  return (
    <div>
      <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
        Métodos de cocción
      </label>

      <div className="flex flex-wrap gap-2">
        {metodos.map((m) => (
          <span
            key={m}
            className="inline-flex items-center gap-2 border border-dark-border bg-dark-card px-2.5 py-1 text-xs text-cream/80"
          >
            {m}
            <button
              type="button"
              onClick={() => setMetodos(metodos.filter((x) => x !== m))}
              aria-label={`Quitar ${m}`}
              className="cursor-pointer text-cream/40 transition-colors hover:text-red-400"
            >
              ✕
            </button>
          </span>
        ))}
      </div>

      <input
        type="text"
        value={borrador}
        onChange={(e) => setBorrador(e.target.value)}
        onKeyDown={(e) => {
          if (e.key === "Enter") {
            e.preventDefault(); // no enviar el formulario
            agregar();
          }
        }}
        onBlur={agregar}
        placeholder="Escribí y presioná Enter (ej: Parrilla)"
        className="mt-3 w-full border-b border-dark-border bg-transparent pb-2 text-sm text-cream placeholder-cream/20 focus:border-dorado focus:outline-none"
      />

      <input type="hidden" name="metodos" value={metodos.join("\n")} />
    </div>
  );
}
```

- [x] **Step 2: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [x] **Step 3: Commit**

```bash
git add src/app/admin/productos/MetodosInput.tsx
git commit -m "$(cat <<'EOF'
feat(admin/productos): métodos de cocción como etiquetas

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 7: CortePicker (la vaca en modo selector)

**Files:**
- Create: `src/app/admin/productos/CortePicker.tsx`

`CowDiagram` ya expone `mode="selector"`, `selectedCut` y `onSelect`. Este componente sólo
sostiene el estado y lo publica en un input oculto para el FormData.

- [x] **Step 1: Escribir el componente**

```tsx
// src/app/admin/productos/CortePicker.tsx
"use client";

import { useState } from "react";
import CowDiagram from "@/components/CowDiagram";

export default function CortePicker({ inicial }: { inicial?: string | null }) {
  const [cut, setCut] = useState<string | null>(inicial ?? null);

  return (
    <div>
      <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
        Corte en la vaca
      </label>
      <p className="mb-3 text-[11px] text-cream/40">
        Tocá la zona de donde sale este producto. Se marca en dorado.
      </p>

      <div className="border border-dark-border bg-dark-soft p-4">
        <CowDiagram mode="selector" selectedCut={cut ?? undefined} onSelect={setCut} />
      </div>

      <div className="mt-2 flex items-center justify-between">
        <span className="text-[11px] text-cream/50">
          {cut ? `Seleccionado: ${cut}` : "Sin corte asignado"}
        </span>
        {cut && (
          <button
            type="button"
            onClick={() => setCut(null)}
            className="cursor-pointer text-[11px] uppercase tracking-wider text-cream/40 transition-colors hover:text-red-400"
          >
            Quitar
          </button>
        )}
      </div>

      <input type="hidden" name="cutId" value={cut ?? ""} />
    </div>
  );
}
```

- [x] **Step 2: Verificar tipos y el contrato de CowDiagram**

Run: `npx tsc --noEmit`
Expected: sin salida. Si TypeScript se queja de `onSelect` o `selectedCut`, abrir
`src/components/CowDiagram.tsx:195-205` y usar los nombres reales de las props — el
componente ya las declara, no hay que modificarlo.

- [x] **Step 3: Commit**

```bash
git add src/app/admin/productos/CortePicker.tsx
git commit -m "$(cat <<'EOF'
feat(admin/productos): selector de corte sobre el diagrama de vaca

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 8: Formulario y páginas de alta y edición

**Files:**
- Create: `src/app/admin/productos/ProductoForm.tsx`
- Create: `src/app/admin/productos/nuevo/page.tsx`
- Create: `src/app/admin/productos/[id]/editar/page.tsx`

- [x] **Step 1: Escribir el formulario compartido**

```tsx
// src/app/admin/productos/ProductoForm.tsx
import FotoInput from "./FotoInput";
import MetodosInput from "./MetodosInput";
import CortePicker from "./CortePicker";
import SubmitButton from "../ofertas/SubmitButton";
import type { productos, categorias } from "@/db/schema";

type Producto = typeof productos.$inferSelect;
type Categoria = typeof categorias.$inferSelect;

const campoBase =
  "w-full border-b border-dark-border bg-transparent pb-2 text-sm text-cream placeholder-cream/20 focus:border-dorado focus:outline-none";

export default function ProductoForm({
  accion,
  producto,
  categorias: cats,
  textoBoton,
}: {
  accion: (formData: FormData) => void | Promise<void>;
  producto?: Producto;
  categorias: Categoria[];
  textoBoton: string;
}) {
  return (
    <form action={accion} className="space-y-8">
      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Nombre
        </label>
        <input
          type="text"
          name="nombre"
          required
          defaultValue={producto?.nombre ?? ""}
          placeholder="Ej: Asado de tira"
          className={campoBase}
        />
      </div>

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Dirección web (se arma sola desde el nombre)
        </label>
        <input
          type="text"
          name="slug"
          defaultValue={producto?.slug ?? ""}
          placeholder="asado-de-tira"
          className={campoBase}
        />
      </div>

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Categoría
        </label>
        <select
          name="categoriaId"
          defaultValue={producto?.categoriaId ?? ""}
          className="w-full cursor-pointer border border-dark-border bg-dark-card px-3 py-2 text-sm text-cream focus:border-dorado focus:outline-none"
        >
          <option value="">Sin categoría</option>
          {cats.map((c) => (
            <option key={c.id} value={c.id}>
              {c.nombre}
            </option>
          ))}
        </select>
      </div>

      <FotoInput actual={producto?.imagen} />

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Etiqueta (opcional)
        </label>
        <input
          type="text"
          name="badge"
          defaultValue={producto?.badge ?? ""}
          placeholder="Ej: Premium"
          className={campoBase}
        />
      </div>

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Descripción
        </label>
        <textarea
          name="descripcion"
          rows={3}
          defaultValue={producto?.descripcion ?? ""}
          className={campoBase}
        />
      </div>

      <MetodosInput iniciales={producto?.metodos ?? []} />

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Cocción
        </label>
        <input type="text" name="coccion" defaultValue={producto?.coccion ?? ""} className={campoBase} />
      </div>

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Historia
        </label>
        <textarea name="historia" rows={3} defaultValue={producto?.historia ?? ""} className={campoBase} />
      </div>

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Tip del carnicero
        </label>
        <textarea name="proTip" rows={2} defaultValue={producto?.proTip ?? ""} className={campoBase} />
      </div>

      <CortePicker inicial={producto?.cutId} />

      <div className="flex flex-wrap items-center gap-6">
        <label className="flex cursor-pointer items-center gap-2 text-sm text-cream/70">
          <input
            type="checkbox"
            name="destacado"
            defaultChecked={producto?.destacado ?? false}
            className="h-4 w-4 cursor-pointer accent-dorado"
          />
          Destacado en la home
        </label>
        <label className="flex cursor-pointer items-center gap-2 text-sm text-cream/70">
          <input
            type="checkbox"
            name="activo"
            defaultChecked={producto?.activo ?? true}
            className="h-4 w-4 cursor-pointer accent-dorado"
          />
          Visible en el sitio
        </label>
        <label className="flex items-center gap-2 text-sm text-cream/70">
          Orden
          <input
            type="number"
            name="orden"
            defaultValue={producto?.orden ?? 0}
            className="w-20 border-b border-dark-border bg-transparent pb-1 text-sm text-cream focus:border-dorado focus:outline-none"
          />
        </label>
      </div>

      <SubmitButton pendingText="Guardando…">{textoBoton}</SubmitButton>
    </form>
  );
}
```

- [x] **Step 2: Escribir la página de alta**

```tsx
// src/app/admin/productos/nuevo/page.tsx
import Link from "next/link";
import { requireAdmin } from "@/lib/auth-guard";
import { getCategorias } from "@/db/queries";
import { crearProductoAction } from "../actions";
import ProductoForm from "../ProductoForm";

export const dynamic = "force-dynamic";

export default async function NuevoProductoPage() {
  await requireAdmin();
  const cats = await getCategorias();

  return (
    <div className="mx-auto max-w-2xl px-6 py-10">
      <header className="mb-8 flex items-center justify-between border-b border-dark-border pb-6">
        <div>
          <div className="mb-3 h-[2px] w-10 bg-dorado" />
          <h1 className="font-display text-3xl font-light italic text-cream">Nuevo producto</h1>
        </div>
        <Link
          href="/admin/productos"
          className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50 transition-colors hover:text-dorado"
        >
          ← Volver
        </Link>
      </header>

      <ProductoForm accion={crearProductoAction} categorias={cats} textoBoton="Crear producto" />
    </div>
  );
}
```

- [x] **Step 3: Escribir la página de edición**

```tsx
// src/app/admin/productos/[id]/editar/page.tsx
import Link from "next/link";
import { notFound } from "next/navigation";
import { requireAdmin } from "@/lib/auth-guard";
import { getCategorias, getProductoById } from "@/db/queries";
import { actualizarProductoAction } from "../../actions";
import ProductoForm from "../../ProductoForm";

export const dynamic = "force-dynamic";

export default async function EditarProductoPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  await requireAdmin();
  const { id } = await params;
  const producto = await getProductoById(Number(id));
  if (!producto) notFound();
  const cats = await getCategorias();

  return (
    <div className="mx-auto max-w-2xl px-6 py-10">
      <header className="mb-8 flex items-center justify-between border-b border-dark-border pb-6">
        <div>
          <div className="mb-3 h-[2px] w-10 bg-dorado" />
          <h1 className="font-display text-3xl font-light italic text-cream">{producto.nombre}</h1>
        </div>
        <Link
          href="/admin/productos"
          className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50 transition-colors hover:text-dorado"
        >
          ← Volver
        </Link>
      </header>

      <ProductoForm
        accion={actualizarProductoAction.bind(null, producto.id)}
        producto={producto}
        categorias={cats}
        textoBoton="Guardar cambios"
      />
    </div>
  );
}
```

- [x] **Step 4: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [x] **Step 5: Commit**

```bash
git add src/app/admin/productos/ProductoForm.tsx src/app/admin/productos/nuevo src/app/admin/productos/\[id\]
git commit -m "$(cat <<'EOF'
feat(admin/productos): formulario compartido + páginas de alta y edición

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 9: Lista de productos con acciones

**Files:**
- Create: `src/app/admin/productos/BorrarProductoButton.tsx`
- Create: `src/app/admin/productos/ToggleProductoButton.tsx`
- Create: `src/app/admin/productos/page.tsx`

- [x] **Step 1: Escribir el botón de borrado**

```tsx
// src/app/admin/productos/BorrarProductoButton.tsx
"use client";

import { useTransition } from "react";

export default function BorrarProductoButton({
  nombre,
  onBorrar,
}: {
  nombre: string;
  onBorrar: () => Promise<void>;
}) {
  const [pending, startTransition] = useTransition();

  return (
    <button
      type="button"
      disabled={pending}
      onClick={() => {
        if (!window.confirm(`¿Borrar "${nombre}"? No se puede deshacer.`)) return;
        startTransition(() => onBorrar());
      }}
      aria-label={`Borrar ${nombre}`}
      title="Borrar"
      className="flex h-7 w-7 cursor-pointer items-center justify-center border border-cream/15 bg-dark/80 text-cream/80 transition-colors hover:border-red-400/60 hover:text-red-400 disabled:cursor-not-allowed disabled:opacity-40"
    >
      {pending ? (
        <span className="text-[11px]">…</span>
      ) : (
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={1.7} className="h-3.5 w-3.5">
          <path
            strokeLinecap="round"
            strokeLinejoin="round"
            d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"
          />
        </svg>
      )}
    </button>
  );
}
```

- [x] **Step 2: Escribir el switch de destacado/activo**

```tsx
// src/app/admin/productos/ToggleProductoButton.tsx
"use client";

import { useTransition } from "react";

export default function ToggleProductoButton({
  activo,
  etiqueta,
  onToggle,
}: {
  activo: boolean;
  etiqueta: string;
  onToggle: (valor: boolean) => Promise<void>;
}) {
  const [pending, startTransition] = useTransition();

  return (
    <button
      type="button"
      role="switch"
      aria-checked={activo}
      aria-label={etiqueta}
      title={etiqueta}
      disabled={pending}
      onClick={() => startTransition(() => onToggle(!activo))}
      className={`relative h-5 w-9 cursor-pointer rounded-full transition-colors disabled:opacity-40 ${
        activo ? "bg-dorado" : "bg-dark-border"
      }`}
    >
      <span
        className={`absolute top-0.5 h-4 w-4 rounded-full bg-dark transition-transform ${
          activo ? "translate-x-4.5" : "translate-x-0.5"
        }`}
      />
    </button>
  );
}
```

- [x] **Step 3: Escribir la lista**

```tsx
// src/app/admin/productos/page.tsx
import Link from "next/link";
import { requireAdmin } from "@/lib/auth-guard";
import { getProductosAdmin } from "@/db/queries";
import { borrarProductoAction, toggleBanderaAction } from "./actions";
import BorrarProductoButton from "./BorrarProductoButton";
import ToggleProductoButton from "./ToggleProductoButton";

export const dynamic = "force-dynamic";

export default async function ProductosAdminPage() {
  await requireAdmin();
  const items = await getProductosAdmin();

  return (
    <div className="mx-auto max-w-5xl px-6 py-10">
      <header className="mb-8 flex items-end justify-between border-b border-dark-border pb-6">
        <div>
          <div className="mb-3 h-[2px] w-10 bg-dorado" />
          <h1 className="font-display text-3xl font-light italic text-cream">Productos</h1>
          <p className="mt-2 text-[11px] text-cream/40">{items.length} en el catálogo</p>
        </div>
        <Link
          href="/admin/productos/nuevo"
          className="cursor-pointer border border-campo bg-campo px-3 py-1.5 text-[10px] font-semibold uppercase tracking-[0.15em] text-cream transition-colors hover:bg-campo-light"
        >
          ＋ Nuevo producto
        </Link>
      </header>

      {items.length === 0 ? (
        <p className="border border-dashed border-dark-border px-4 py-10 text-center text-xs text-cream/30">
          Todavía no hay productos — creá el primero
        </p>
      ) : (
        <ul className="divide-y divide-dark-border border border-dark-border">
          {items.map((p) => (
            <li key={p.id} className="group flex items-center gap-4 bg-dark-soft p-3">
              {p.imagen ? (
                <img src={p.imagen} alt="" className="h-14 w-[74px] shrink-0 object-cover" />
              ) : (
                <div className="flex h-14 w-[74px] shrink-0 items-center justify-center border border-dashed border-dark-border text-[9px] text-cream/25">
                  sin foto
                </div>
              )}

              <div className="min-w-0 flex-1">
                <p className="truncate text-sm text-cream">{p.nombre}</p>
                <p className="mt-0.5 truncate text-[11px] text-cream/40">
                  {p.categoriaNombre ?? "Sin categoría"} · {p.cutId ?? "sin corte"}
                </p>
              </div>

              <div className="flex shrink-0 items-center gap-4">
                <div className="flex items-center gap-1.5">
                  <span className="text-[9px] uppercase tracking-wider text-cream/35">Dest.</span>
                  <ToggleProductoButton
                    activo={p.destacado}
                    etiqueta={`Destacar ${p.nombre}`}
                    onToggle={toggleBanderaAction.bind(null, p.id, "destacado")}
                  />
                </div>
                <div className="flex items-center gap-1.5">
                  <span className="text-[9px] uppercase tracking-wider text-cream/35">Visible</span>
                  <ToggleProductoButton
                    activo={p.activo}
                    etiqueta={`Mostrar ${p.nombre} en el sitio`}
                    onToggle={toggleBanderaAction.bind(null, p.id, "activo")}
                  />
                </div>

                <div className="flex gap-1">
                  <Link
                    href={`/admin/productos/${p.id}/editar`}
                    aria-label={`Editar ${p.nombre}`}
                    title="Editar"
                    className="flex h-7 w-7 cursor-pointer items-center justify-center border border-cream/15 bg-dark/80 text-cream/80 transition-colors hover:border-dorado/60 hover:text-dorado"
                  >
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth={1.7} className="h-3.5 w-3.5">
                      <path
                        strokeLinecap="round"
                        strokeLinejoin="round"
                        d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931zM19.5 15v4.125A2.625 2.625 0 0116.875 21.75H6.375A2.625 2.625 0 013.75 19.125V8.625A2.625 2.625 0 016.375 6H10.5"
                      />
                    </svg>
                  </Link>
                  <BorrarProductoButton
                    nombre={p.nombre}
                    onBorrar={borrarProductoAction.bind(null, p.id)}
                  />
                </div>
              </div>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

- [x] **Step 4: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [x] **Step 5: Commit**

```bash
git add src/app/admin/productos/page.tsx src/app/admin/productos/BorrarProductoButton.tsx src/app/admin/productos/ToggleProductoButton.tsx
git commit -m "$(cat <<'EOF'
feat(admin/productos): lista con switches y acciones al hover

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 10: Navegación del panel y verificación end-to-end

**Files:**
- Modify: `src/app/admin/page.tsx:8` (la tarjeta ya existe, está marcada "Próximamente")
- Modify: `src/components/AdminNav.tsx:14-21`

- [x] **Step 1: Habilitar la tarjeta del dashboard**

En `src/app/admin/page.tsx` la sección ya está declarada. Cambiar esta línea:

```ts
  { href: "/admin/productos", titulo: "Productos", desc: "Cortes y categorías", listo: false },
```

por:

```ts
  { href: "/admin/productos", titulo: "Productos", desc: "Catálogo, fotos y cortes", listo: true },
```

- [x] **Step 2: Agregar el link en la barra del panel**

En `src/components/AdminNav.tsx`, dentro del `<div className="flex items-center gap-4">`,
antes del link "Ver sitio ↗":

```tsx
          <Link
            href="/admin/productos"
            className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:text-dorado"
          >
            Productos
          </Link>
```

- [x] **Step 3: Verificar tipos y suite completa**

```bash
npx tsc --noEmit
npm test
```
Expected: `tsc` sin salida; `npm test` con **71 tests** (55 previos + 8 de Task 1 + 3 de
Task 2 + 5 de Task 3). Si el número no coincide, revisar qué test quedó sin correr.

- [x] **Step 4: Prueba manual en local**

```bash
docker compose up -d db
npm run dev -- -p 3002
```

Con `BETTER_AUTH_URL=http://localhost:3002` en `.env.local` (si no, el login rebota con
`Invalid origin`). Entrar a http://localhost:3002/admin/productos y verificar:

1. La lista muestra los 14 productos con foto, categoría y corte.
2. "Nuevo producto" → cargar nombre, foto, dos métodos con Enter, elegir un corte en la vaca
   → Crear. Vuelve a la lista y el producto aparece.
3. Abrir la ficha pública `/producto/<slug>` → se ve la foto en 4:3 y la vaca con el corte
   resaltado.
4. Editar ese producto sin subir foto nueva → la foto se conserva.
5. Editar subiendo otra foto → cambia, y el archivo viejo ya no está en `uploads/`
   (`ls uploads/ | wc -l` antes y después: la cuenta no crece).
6. Apagar "Visible" → el producto desaparece de `/productos` y de la home.
7. Borrar el producto de prueba → desaparece de la lista y su webp se fue de `uploads/`.

- [x] **Step 5: Commit**

```bash
git add src/app/admin/page.tsx src/components/AdminNav.tsx
git commit -m "$(cat <<'EOF'
feat(admin): acceso a Productos desde el panel y la navegación

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

- [x] **Step 6: Deploy a staging (lo corre Franco con `!` si el clasificador lo bloquea)**

```bash
git push origin main
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 "set -e; cd /opt/cdmc-src; git -c core.sshCommand='ssh -i /root/.ssh/cdmc_deploy' pull --ff-only; docker compose -f docker-compose.prod.yml build cdmc-app; docker compose -f docker-compose.prod.yml up -d cdmc-app"
```

Verificar después del deploy:

```bash
curl -s -o /dev/null -w "home:%{http_code} admin:%{http_code}\n" https://cdmc.sbflows.com/
curl -s -o /dev/null -w "%{http_code}\n" https://cdmc.sbflows.com/admin/productos   # 307 sin sesión
```

Esta etapa **no lleva migración de base**: usa el `cut_id` que ya existe. El deploy es un
redeploy común.

---

## Qué queda fuera de esta etapa

- Dibujar cortes nuevos (Etapa 2: los cortes pasan del código a la base + editor con lápiz).
- La vaca interactiva pública (Etapa 3).
- ABM de categorías (fuera del spec).
- Reordenar productos arrastrando: el campo `orden` se edita a mano en el formulario. Si el
  cliente lo pide, se agrega con el mismo `OrdenSelect` que ya usan las ofertas.
