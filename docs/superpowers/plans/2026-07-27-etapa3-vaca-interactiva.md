# Vaca interactiva pública (Etapa 3) — Implementation Plan

> **IMPLEMENTADO Y DESCARTADO — 27-jul-2026.** Las 5 tareas se ejecutaron (rama
> `feat/vaca-interactiva`, 4 commits, 137 tests verdes), pero Franco vio el resultado y no le
> gustó cómo quedaba la sección. Se revirtió sin mergear: nada llegó a `main` ni a staging.
> Si se retoma, lo reutilizable es `getCortesConProductos()` y la prop `deshabilitados` de
> `CowDiagram`; lo que hay que repensar es la presentación (la sección con panel al costado).
> Nota: con los datos actuales solo 3 de 11 zonas tienen productos, así que la vaca se veía
> casi toda apagada — conviene reintentar con el catálogo real cargado.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que el visitante explore el catálogo tocando la vaca: elige una zona y ve qué productos salen de ahí.

**Architecture:** una sola consulta trae los cortes activos con sus productos activos ya agrupados (sin N+1). `CowDiagram` aprende a dibujar zonas apagadas —las que no tienen productos— para que no ofrezcan un callejón sin salida. Un client component nuevo, `VacaInteractiva`, sostiene la selección y muestra el panel de resultados; se monta arriba del catálogo existente sin tocar sus filtros.

**Tech Stack:** Next 16 (App Router), Drizzle ORM sobre Postgres, SVG nativo, Motion, vitest, Tailwind v4.

**Spec:** `docs/superpowers/specs/2026-07-24-abm-productos-cortes-design.md` (Etapa 3).

---

## Antes de empezar

```bash
cd ~/Documentos/Sardi/liniersWebs/cdmc-web
docker compose up -d db      # Postgres dev en 5433
npm test                     # baseline: 131 tests verdes
git status                   # el árbol tiene que estar limpio
```

Este plan se apoya en la Etapa 2, ya mergeada en la rama `feat/editor-cortes`: la tabla `cortes`,
`productos.corte_id`, y `CowDiagram` recibiendo las zonas por props. Si `getCortes()` no existe,
estás en la rama equivocada.

## Una decisión de UX que conviene revisar antes de codear

El catálogo ya tiene tres formas de filtrar: categoría, búsqueda y orden (`CatalogoClient.tsx`).
La vaca agrega una cuarta puerta de entrada, y el spec la define como **un panel aparte**, no como
un filtro más del grid: tocás una zona y se abre un panel con los productos de esa zona.

La alternativa sería que la vaca actúe como filtro del grid existente (tocás "asado de tira" y el
grid de abajo se filtra). Sería más coherente con lo que ya hay y menos código, pero se aparta del
spec aprobado.

**Este plan implementa el panel, como dice el spec.** Si al verlo funcionando preferís el filtro,
el cambio es acotado: se tira `PanelCorte` y se levanta el estado de selección a `CatalogoClient`.

## Estructura de archivos

**Se crean:**

| Archivo | Responsabilidad |
|---|---|
| `src/components/VacaInteractiva.tsx` | client: sostiene la zona elegida, dibuja la vaca y monta el panel |
| `src/components/PanelCorte.tsx` | client: el panel con el nombre del corte y sus productos |
| `src/db/__tests__/cortes-con-productos.test.ts` | tests de la query agrupada |

**Se modifican:**

| Archivo | Cambio |
|---|---|
| `src/db/queries.ts` | agregar `getCortesConProductos()` |
| `src/components/CowDiagram.tsx` | prop `deshabilitados` para zonas sin productos |
| `src/app/(site)/productos/page.tsx` | cargar los cortes y montar `VacaInteractiva` |

**No se toca:** `CatalogoClient.tsx` (sus filtros quedan como están), el editor de `/admin/cortes`,
`ProductoCard.tsx`.

---

### Task 1: La query agrupada, sin N+1

**Files:**
- Modify: `src/db/queries.ts` (agregar al final)
- Test: `src/db/__tests__/cortes-con-productos.test.ts`

- [ ] **Step 1: Escribir el test que falla**

```ts
// src/db/__tests__/cortes-con-productos.test.ts
import { describe, it, expect, afterEach } from "vitest";
import { getCortesConProductos } from "@/db/queries";
import { crearCorte, borrarCorte, setCorteActivo } from "@/db/cortes-repo";
import { crearProducto, borrarProducto, setBandera } from "@/db/productos-repo";

const cortesCreados: number[] = [];
const productosCreados: number[] = [];

afterEach(async () => {
  for (const id of productosCreados.splice(0)) await borrarProducto(id).catch(() => {});
  for (const id of cortesCreados.splice(0)) await borrarCorte(id).catch(() => {});
});

async function corteDePrueba(nombre: string) {
  const id = await crearCorte({
    nombre,
    slug: `test-e3-${nombre.toLowerCase().replace(/\W+/g, "-")}-${Date.now()}`,
    path: "M 10,20 L 100,20 L 55,90 Z",
    descripcion: null,
    orden: 900,
    activo: true,
  });
  cortesCreados.push(id);
  return id;
}

async function productoDePrueba(nombre: string, corteId: number | null, activo = true) {
  const id = await crearProducto({
    nombre,
    slug: `test-e3-prod-${nombre.toLowerCase().replace(/\W+/g, "-")}-${Date.now()}`,
    categoriaId: null,
    imagen: null,
    badge: null,
    descripcion: null,
    metodos: [],
    coccion: null,
    historia: null,
    proTip: null,
    cutId: null,
    corteId,
    destacado: false,
    activo,
    orden: 900,
  });
  productosCreados.push(id);
  return id;
}

describe("getCortesConProductos", () => {
  it("devuelve los 10 cortes sembrados aunque no tengan productos", async () => {
    const filas = await getCortesConProductos();
    const slugs = filas.map((f) => f.corte.slug);
    expect(slugs).toContain("asado-de-tira");
    expect(slugs).toContain("cogote");
    expect(filas.length).toBeGreaterThanOrEqual(10);
  });

  it("agrupa cada producto bajo su corte", async () => {
    const corteId = await corteDePrueba("Zona con dos");
    await productoDePrueba("Primero", corteId);
    await productoDePrueba("Segundo", corteId);

    const fila = (await getCortesConProductos()).find((f) => f.corte.id === corteId);
    expect(fila).toBeDefined();
    expect(fila!.productos.map((p) => p.nombre).sort()).toEqual(["Primero", "Segundo"]);
  });

  it("un corte sin productos viene con lista vacía, no ausente", async () => {
    const corteId = await corteDePrueba("Zona vacía");
    const fila = (await getCortesConProductos()).find((f) => f.corte.id === corteId);
    expect(fila).toBeDefined();
    expect(fila!.productos).toEqual([]);
  });

  it("no trae cortes apagados", async () => {
    const corteId = await corteDePrueba("Zona apagada");
    await setCorteActivo(corteId, false);
    const filas = await getCortesConProductos();
    expect(filas.some((f) => f.corte.id === corteId)).toBe(false);
  });

  it("no trae productos apagados, pero sí el corte", async () => {
    const corteId = await corteDePrueba("Zona con apagado");
    const prodId = await productoDePrueba("Producto apagado", corteId, true);
    await setBandera(prodId, "activo", false);

    const fila = (await getCortesConProductos()).find((f) => f.corte.id === corteId);
    expect(fila).toBeDefined();
    expect(fila!.productos).toEqual([]);
  });

  it("mantiene el orden de los cortes y pone los destacados primero", async () => {
    const corteId = await corteDePrueba("Zona ordenada");
    const comun = await productoDePrueba("Común", corteId);
    const destacadoId = await productoDePrueba("Destacado", corteId);
    await setBandera(destacadoId, "destacado", true);

    const filas = await getCortesConProductos();
    const fila = filas.find((f) => f.corte.id === corteId)!;
    expect(fila.productos[0].id).toBe(destacadoId); // el destacado va primero
    expect(fila.productos.map((p) => p.id)).toContain(comun);

    // los cortes salen por orden, no por id de inserción
    const ordenes = filas.map((f) => f.corte.orden);
    expect([...ordenes].sort((a, b) => a - b)).toEqual(ordenes);
  });
});
```

**Nada de tests de tiempo para detectar el N+1.** Un `expect(ms).toBeLessThan(500)` falla en una
máquina cargada o con la base fría, por motivos que no tienen que ver con el código — es
exactamente el tipo de test inestable que ya nos costó una tarde. La defensa contra el N+1 es la
revisión de código (una sola llamada a `db.select`, sin `await` dentro de un loop) más la
verificación manual del Task 5.
```

- [ ] **Step 2: Correr el test y verificar que falla**

Run: `npx vitest run src/db/__tests__/cortes-con-productos.test.ts`
Expected: FAIL — `getCortesConProductos is not a function`.

- [ ] **Step 3: Escribir la implementación**

Agregar al final de `src/db/queries.ts`. Los imports de `cortes`, `productos`, `and`, `eq`, `asc`
y `desc` ya están en el archivo — verificalo antes de agregar duplicados:

```ts
export type CorteConProductos = {
  corte: typeof cortes.$inferSelect;
  productos: (typeof productos.$inferSelect)[];
};

/** Cortes activos con sus productos activos, en UNA consulta. El left join deja
 *  los cortes sin productos con la lista vacía en vez de hacerlos desaparecer. */
export async function getCortesConProductos(): Promise<CorteConProductos[]> {
  const filas = await db
    .select({ corte: cortes, producto: productos })
    .from(cortes)
    .leftJoin(productos, and(eq(productos.corteId, cortes.id), eq(productos.activo, true)))
    .where(eq(cortes.activo, true))
    .orderBy(asc(cortes.orden), asc(cortes.id), desc(productos.destacado), asc(productos.orden));

  const porCorte = new Map<number, CorteConProductos>();
  for (const fila of filas) {
    let entrada = porCorte.get(fila.corte.id);
    if (!entrada) {
      entrada = { corte: fila.corte, productos: [] };
      porCorte.set(fila.corte.id, entrada);
    }
    if (fila.producto) entrada.productos.push(fila.producto);
  }
  return [...porCorte.values()];
}
```

- [ ] **Step 4: Correr el test y verificar que pasa**

Run: `npx vitest run src/db/__tests__/cortes-con-productos.test.ts`
Expected: PASS — 6 tests. La base tiene que quedar en 10 cortes y 14 productos:

```bash
docker compose exec -T db psql -U cdmc -d cdmc -tAc "select count(*) from cortes"
docker compose exec -T db psql -U cdmc -d cdmc -tAc "select count(*) from productos"
```

- [ ] **Step 5: Commit**

```bash
git add src/db/queries.ts src/db/__tests__/cortes-con-productos.test.ts
git commit -m "$(cat <<'EOF'
feat(cortes): query de cortes con sus productos en una sola consulta

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 2: CowDiagram sabe apagar zonas

Las zonas sin productos se dibujan más tenues y no responden al mouse: ofrecer un click que no
lleva a ningún lado es peor que no ofrecerlo.

**Files:**
- Modify: `src/components/CowDiagram.tsx`

- [ ] **Step 1: Agregar la prop**

En la interfaz `Props`, debajo de `regiones`:

```ts
  /** Ids de zonas que se dibujan pero no responden (no tienen productos). */
  deshabilitados?: string[]
```

Y en la desestructuración del componente, después de `regiones`:

```ts
  deshabilitados = [],
```

- [ ] **Step 2: Usarla al pintar cada zona**

Dentro del `.map((cut) => {` que dibuja las regiones, arriba de donde se calcula `fill`, agregar:

```ts
              const apagado = deshabilitados.includes(cut.id)
```

Después, ajustar las tres cosas que dependen de eso:

1. La opacidad — reemplazar la línea que la calcula por:

```ts
              const opacity = apagado ? 0.04 : isActive ? 0.8 : isHover ? 0.45 : isSelector ? 0.1 : 0.13
```

2. El cursor y los handlers del `motion.path` — reemplazar `style`, `onMouseEnter` y `onClick` por:

```ts
                  style={{ cursor: apagado ? 'default' : isSelector || interactive ? 'pointer' : 'default' }}
                  onMouseEnter={() => !apagado && (isSelector || interactive) && setHovered(cut.id)}
                  onMouseLeave={() => setHovered(null)}
                  onClick={() => {
                    if (apagado) return
                    if (isSelector) {
                      onSelect?.(cut.id)
                    } else if (interactive) {
                      onCutClick?.(cut.id)
                    }
                  }}
```

- [ ] **Step 3: Verificar tipos y que nada se rompió**

```bash
npx tsc --noEmit
npm test
```
Expected: `tsc` sin salida; 137 tests (131 + los 6 de Task 1). La prop es opcional con default
`[]`, así que los tres usos existentes de `CowDiagram` (ficha de producto, `CortePicker`) siguen
funcionando igual.

- [ ] **Step 4: Commit**

```bash
git add src/components/CowDiagram.tsx
git commit -m "$(cat <<'EOF'
feat(vaca): zonas sin productos se dibujan apagadas y no responden

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 3: El panel de resultados

**Files:**
- Create: `src/components/PanelCorte.tsx`

- [ ] **Step 1: Escribir el componente**

```tsx
// src/components/PanelCorte.tsx
'use client'

import Link from 'next/link'
import { motion } from 'motion/react'
import type { productos } from '@/db/schema'

type Producto = typeof productos.$inferSelect

export default function PanelCorte({
  nombre,
  descripcion,
  items,
  onCerrar,
}: {
  nombre: string
  descripcion?: string | null
  items: Producto[]
  onCerrar: () => void
}) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: 12 }}
      transition={{ duration: 0.25 }}
      className="border border-dorado/30 bg-dark-card p-5"
    >
      <div className="mb-4 flex items-start justify-between gap-4">
        <div className="min-w-0">
          <p className="text-[10px] uppercase tracking-[0.25em] text-dorado/70">Zona elegida</p>
          <h3 className="mt-1 font-heading text-xl font-bold text-cream">{nombre}</h3>
          {descripcion && (
            <p className="mt-2 max-w-prose text-[13px] leading-relaxed text-cream/50">{descripcion}</p>
          )}
        </div>
        <button
          type="button"
          onClick={onCerrar}
          aria-label="Cerrar"
          className="shrink-0 cursor-pointer text-[11px] uppercase tracking-wider text-cream/40 transition-colors hover:text-dorado"
        >
          Cerrar
        </button>
      </div>

      {items.length === 0 ? (
        <p className="text-[13px] text-cream/40">
          Todavía no hay productos cargados de esta zona.
        </p>
      ) : (
        <ul className="grid grid-cols-2 gap-3 sm:grid-cols-3 lg:grid-cols-4">
          {items.map((p) => (
            <li key={p.id}>
              <Link
                href={`/producto/${p.slug}`}
                className="group block border border-dark-border bg-dark-soft transition-colors hover:border-dorado/40"
              >
                <div className="aspect-[4/3] overflow-hidden bg-dark">
                  {p.imagen ? (
                    <img
                      src={p.imagen}
                      alt={p.nombre}
                      className="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
                    />
                  ) : (
                    <div className="flex h-full items-center justify-center text-[10px] text-cream/20">
                      sin foto
                    </div>
                  )}
                </div>
                <p className="truncate px-2.5 py-2 text-[13px] text-cream/80 transition-colors group-hover:text-dorado">
                  {p.nombre}
                </p>
              </Link>
            </li>
          ))}
        </ul>
      )}
    </motion.div>
  )
}
```

Nota: no se reusa `ProductoCard` a propósito. Esa tarjeta trae el botón "+ Pedido" y animaciones
de scroll pensadas para el grid; acá se quiere algo más chico y tranquilo dentro de un panel que
ya es un resultado de búsqueda. Si más adelante se quiere el botón de pedido acá, se agrega.

- [ ] **Step 2: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [ ] **Step 3: Commit**

```bash
git add src/components/PanelCorte.tsx
git commit -m "$(cat <<'EOF'
feat(vaca): panel con los productos de la zona elegida

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 4: La vaca interactiva

**Files:**
- Create: `src/components/VacaInteractiva.tsx`

- [ ] **Step 1: Escribir el componente**

```tsx
// src/components/VacaInteractiva.tsx
'use client'

import { useState } from 'react'
import { AnimatePresence } from 'motion/react'
import CowDiagram, { type CutRegion } from './CowDiagram'
import PanelCorte from './PanelCorte'
import Eyebrow from './ui/Eyebrow'
import type { productos } from '@/db/schema'

type Producto = typeof productos.$inferSelect

export type ZonaConProductos = {
  slug: string
  nombre: string
  path: string
  descripcion: string | null
  productos: Producto[]
}

export default function VacaInteractiva({ zonas }: { zonas: ZonaConProductos[] }) {
  const [elegida, setElegida] = useState<string | null>(null)

  const regiones: CutRegion[] = zonas.map((z) => ({
    id: z.slug,
    name: z.nombre,
    path: z.path,
    description: z.descripcion,
  }))

  // Sin productos no hay nada que mostrar: la zona se dibuja pero no invita al click.
  const deshabilitados = zonas.filter((z) => z.productos.length === 0).map((z) => z.slug)
  const zona = zonas.find((z) => z.slug === elegida)

  if (zonas.length === 0) return null

  return (
    <section className="border-b border-dark-border bg-dark-soft py-10">
      <div className="mx-auto max-w-7xl px-6 lg:px-8">
        <Eyebrow>Elegí por zona</Eyebrow>
        <h2 className="mt-2 font-heading text-2xl font-bold text-cream sm:text-3xl">
          ¿De dónde sale cada corte?
        </h2>
        <p className="mt-2 max-w-prose text-sm text-cream/50">
          Tocá una zona de la vaca y te mostramos qué productos salen de ahí.
        </p>

        <div className="mt-6 grid gap-6 lg:grid-cols-[minmax(0,1fr)_minmax(0,1.1fr)] lg:items-start">
          <div className="border border-dark-border bg-dark p-4">
            <CowDiagram
              regiones={regiones}
              deshabilitados={deshabilitados}
              activeCut={elegida ?? undefined}
              onCutClick={(id) => setElegida((prev) => (prev === id ? null : id))}
              mode="display"
            />
          </div>

          {/* En celular el panel cae debajo del diagrama; en desktop va al costado. */}
          <AnimatePresence mode="wait">
            {zona && (
              <PanelCorte
                key={zona.slug}
                nombre={zona.nombre}
                descripcion={zona.descripcion}
                items={zona.productos}
                onCerrar={() => setElegida(null)}
              />
            )}
          </AnimatePresence>
        </div>
      </div>
    </section>
  )
}
```

- [ ] **Step 2: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida. Si TypeScript se queja de `onCutClick` o `activeCut`, abrí
`src/components/CowDiagram.tsx` y usá los nombres reales de las props — el componente ya las
declara para el modo `display`.

- [ ] **Step 3: Commit**

```bash
git add src/components/VacaInteractiva.tsx
git commit -m "$(cat <<'EOF'
feat(vaca): diagrama interactivo con selección de zona

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 5: Montarla en /productos y verificar

**Files:**
- Modify: `src/app/(site)/productos/page.tsx`

- [ ] **Step 1: Cargar los cortes y montar el componente**

Reemplazar el contenido de `src/app/(site)/productos/page.tsx` por:

```tsx
import { getProductosByCategoria, getCategorias, getCortesConProductos } from "@/db/queries";
import CatalogoClient from "@/components/CatalogoClient";
import VacaInteractiva from "@/components/VacaInteractiva";
import type { Metadata } from "next";
import { SITE_NAME } from "@/lib/site";

export const dynamic = "force-dynamic";
export const metadata: Metadata = {
  title: `Catálogo — ${SITE_NAME}`,
  description: "Todos nuestros cortes: vacuno, cerdo, pollo, achuras y embutidos. Consultá por WhatsApp.",
};

export default async function ProductosPage() {
  const [productos, categorias, cortes] = await Promise.all([
    getProductosByCategoria(),
    getCategorias(),
    getCortesConProductos(),
  ]);

  const zonas = cortes.map(({ corte, productos: items }) => ({
    slug: corte.slug,
    nombre: corte.nombre,
    path: corte.path,
    descripcion: corte.descripcion,
    productos: items,
  }));

  return (
    <>
      <VacaInteractiva zonas={zonas} />
      <CatalogoClient productos={productos} categorias={categorias} />
    </>
  );
}
```

- [ ] **Step 2: Verificar tipos, tests y build**

```bash
npx tsc --noEmit
npm test
npm run build
```
Expected: `tsc` sin salida; **137 tests** (131 + 6 de Task 1); build sin errores.

- [ ] **Step 3: Prueba manual en local**

```bash
docker compose up -d db
npm run dev -- -p 3002
```

Abrir `http://localhost:3002/productos` y verificar:

1. La vaca aparece arriba del catálogo, con las 10 zonas dibujadas.
2. Las zonas **sin productos** se ven mucho más tenues y el cursor NO cambia a mano sobre ellas;
   hacerles click no abre nada. Con los datos actuales, las que tienen productos son entraña
   (Matambre), cuadril (Cuadril) y bife-de-chorizo (Bife de Chorizo) — el resto está vacío.
3. Click en una zona con productos → se abre el panel con el nombre del corte, su descripción y
   las tarjetas de sus productos.
4. Click en la misma zona otra vez → el panel se cierra (toggle).
5. Click en el producto del panel → lleva a su ficha.
6. "Cerrar" cierra el panel.
7. Angostar la ventana a ~375px: el panel queda **debajo** del diagrama, no al costado, y sigue
   siendo usable.
8. El catálogo de abajo sigue funcionando igual: filtros por categoría, búsqueda y orden intactos.

- [ ] **Step 4: Verificar que no hay N+1 en el server**

Con el dev server corriendo, mirar la consola al cargar `/productos`: tiene que haber **una** query
a `cortes`, no once. Si el proyecto no loguea SQL, alcanza con confirmar que la página responde en
tiempos normales (`curl -o /dev/null -w "%{time_total}\n" http://localhost:3002/productos` bajo
1.5s en dev).

- [ ] **Step 5: Commit**

```bash
git add "src/app/(site)/productos/page.tsx"
git commit -m "$(cat <<'EOF'
feat(productos): la vaca interactiva arriba del catálogo

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

## Qué queda fuera de esta etapa

- **La ficha de producto no cambia.** Sigue mostrando su zona resaltada, sin interacción, como
  define el spec.
- **La home no lleva la vaca interactiva.** Sólo `/productos`.
- **El botón "+ Pedido" no aparece en el panel.** Las tarjetas del panel llevan a la ficha; el
  pedido se agrega desde ahí o desde el grid.
- **Migración 0009** (borrar `productos.cut_id`): independiente de esta etapa, ver PENDIENTES.
