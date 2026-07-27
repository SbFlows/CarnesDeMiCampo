# Editor de cortes (Etapa 2) — Implementation Plan

> **EJECUTADO Y COMPLETO — 26-jul-2026.** 14 commits `f53c783..5c1d629` en la rama
> `feat/editor-cortes`. 128 tests verdes, `tsc` limpio, `next build` OK.
> Ejecutado con subagentes (un implementador por tarea + revisión de spec y de calidad).
> Las revisiones encontraron tres cosas que el plan no anticipaba: cuatro agujeros en
> `validarPath` (comandos relativos en minúscula que evadían el chequeo de límites,
> subpaths múltiples, largo sin tope, cantidad impar de coordenadas), dos bugs de
> usabilidad en el editor (el resaltado saltaba de punto al insertar, y el arrastre no
> era deshacible) y el snapshot 0007 que faltaba. Todo corregido en la rama.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que el cliente defina sus propios cortes dibujándolos sobre la vaca desde `/admin/cortes`, en lugar de tenerlos escritos a mano en el código.

**Architecture:** los 10 cortes salen de `CowDiagram.tsx` y pasan a una tabla `cortes`; el componente deja de conocerlos y los recibe por props, así la misma vaca sirve al editor, al selector del panel y a la ficha pública. Toda la geometría (puntos ↔ path, validación, insertar/quitar puntos) vive en `src/lib/cortes.ts` como funciones puras testeables; el editor es un client component que sólo maneja estado e interacción. La escritura en base va a `src/db/cortes-repo.ts` para poder testearla con vitest, igual que se hizo con productos en la Etapa 1.

**Tech Stack:** Next 16 (App Router, server actions), Drizzle ORM sobre Postgres, SVG nativo (sin librería de dibujo), vitest, Tailwind v4.

**Spec:** `docs/superpowers/specs/2026-07-24-abm-productos-cortes-design.md` (Etapa 2 + sección "Modelo de datos").

---

## Antes de empezar

```bash
cd ~/Documentos/Sardi/liniersWebs/cdmc-web
docker compose up -d db      # Postgres dev en 5433
npm test                     # baseline: 78 tests verdes
git checkout -b feat/editor-cortes
```

## Dos desvíos del spec, decididos acá

1. **La tabla lleva `descripcion`.** El spec lista slug/nombre/path/orden/activo, pero el tooltip de la vaca en el sitio público hoy muestra `cut.description` (`CowDiagram.tsx:330`). Sin esa columna, pasar los cortes a la base haría perder texto que el visitante ya ve. Se agrega como campo editable.
2. **El editor dibuja sobre el viewBox de render (640×430), no 640×597.** El SVG se renderiza con `viewBox="0 0 640 430"` (`CowDiagram.tsx:228`) aunque la silueta esté definida en un espacio de 597 de alto: la franja de abajo (patas) queda recortada y no se ve nunca. Dibujar sobre 430 es WYSIWYG. La **validación** del servidor sigue aceptando hasta 597 como dice el spec, para no rechazar los paths existentes ni un dibujo hecho con otro encuadre.

## Estructura de archivos

**Se crean:**

| Archivo | Responsabilidad |
|---|---|
| `src/lib/cortes.ts` | geometría pura: puntos ↔ path, validación, insertar/quitar puntos, constantes del lienzo |
| `src/lib/__tests__/cortes.test.ts` | tests de la geometría y del validador |
| `drizzle/0007_cortes.sql` | tabla `cortes` + `productos.corte_id` + semilla de los 10 + backfill desde `cut_id` |
| `src/db/cortes-repo.ts` | escritura: crear, actualizar, borrar, setActivo, reordenar |
| `src/db/__tests__/cortes-repo.test.ts` | tests del repositorio contra la DB de dev |
| `src/app/admin/cortes/actions.ts` | server actions (auth + FormData + validación + revalidate) |
| `src/app/admin/cortes/EditorCortes.tsx` | el editor de dibujo (client) |
| `src/app/admin/cortes/CorteForm.tsx` | nombre + descripción + editor, compartido alta/edición |
| `src/app/admin/cortes/MiniCorte.tsx` | miniatura del corte dibujado, para la lista |
| `src/app/admin/cortes/BorrarCorteButton.tsx` | borrar avisando a cuántos productos afecta |
| `src/app/admin/cortes/ToggleCorteButton.tsx` | switch de activo |
| `src/app/admin/cortes/page.tsx` | lista de cortes |
| `src/app/admin/cortes/nuevo/page.tsx` | alta |
| `src/app/admin/cortes/[id]/editar/page.tsx` | edición |

**Se modifican:**

| Archivo | Cambio |
|---|---|
| `src/db/schema.ts` | tabla `cortes` + `productos.corteId` |
| `src/components/CowDiagram.tsx` | recibe `regiones` por props; se van los 10 cortes hardcodeados |
| `src/db/queries.ts` | `getCortes`, `getCortesActivos`, `getCorteById`, `getSlugsCortes`, `contarProductosDeCorte` |
| `src/app/(site)/producto/[slug]/page.tsx` | pasa `regiones` y usa `corteId` |
| `src/app/admin/productos/CortePicker.tsx` | recibe los cortes por props |
| `src/app/admin/productos/ProductoForm.tsx` | pasa los cortes al picker |
| `src/app/admin/productos/nuevo/page.tsx` y `[id]/editar/page.tsx` | cargan los cortes |
| `src/app/admin/productos/actions.ts` | guarda `corteId` (número) en vez de `cutId` (texto) |
| `src/app/admin/productos/page.tsx` | muestra el nombre del corte |
| `src/app/admin/page.tsx` y `src/components/AdminNav.tsx` | acceso a Cortes |

**No se toca:** `cowOutline` (es el lienzo, CC0), el pipeline de imágenes, `productos.cut_id` (se borra en la 0008, después de verificar staging).

---

### Task 1: Geometría y validación

**Files:**
- Create: `src/lib/cortes.ts`
- Test: `src/lib/__tests__/cortes.test.ts`

- [x] **Step 1: Escribir el test que falla**

```ts
// src/lib/__tests__/cortes.test.ts
import { describe, it, expect } from "vitest";
import {
  puntosAPath,
  pathAPuntos,
  validarPath,
  insertarPunto,
  quitarPunto,
  puntoMedio,
  LIENZO,
  MIN_PUNTOS,
  MAX_PUNTOS,
} from "@/lib/cortes";

const triangulo = [
  { x: 10, y: 20 },
  { x: 100, y: 20 },
  { x: 55, y: 90 },
];

describe("puntosAPath", () => {
  it("arma comandos M/L/Z", () => {
    expect(puntosAPath(triangulo)).toBe("M 10,20 L 100,20 L 55,90 Z");
  });
  it("redondea a un decimal para no guardar basura", () => {
    expect(puntosAPath([{ x: 1.26, y: 2.04 }, { x: 3, y: 4 }, { x: 5, y: 6 }])).toBe(
      "M 1.3,2 L 3,4 L 5,6 Z",
    );
  });
  it("menos de 3 puntos devuelve cadena vacía", () => {
    expect(puntosAPath([{ x: 1, y: 2 }])).toBe("");
  });
});

describe("pathAPuntos", () => {
  it("es la vuelta de puntosAPath", () => {
    expect(pathAPuntos(puntosAPath(triangulo))).toEqual(triangulo);
  });
  it("lee un path real de los cortes actuales", () => {
    const p = pathAPuntos("M 216,96 L 285,96 L 288,148 L 285,218 L 216,218 L 213,150 Z");
    expect(p).toHaveLength(6);
    expect(p[0]).toEqual({ x: 216, y: 96 });
    expect(p[5]).toEqual({ x: 213, y: 150 });
  });
  it("cadena vacía devuelve lista vacía", () => {
    expect(pathAPuntos("")).toEqual([]);
  });
});

describe("validarPath", () => {
  it("acepta una forma bien armada", () => {
    expect(validarPath(puntosAPath(triangulo))).toEqual({ ok: true });
  });

  it("acepta paths reales de los cortes que hoy están en el código", () => {
    const reales = [
      "M 216,96 L 285,96 L 288,148 L 285,218 L 216,218 L 213,150 Z",
      "M 348,97 L 446,98 L 449,152 L 445,172 L 348,170 L 344,152 Z",
      "M 474,205 L 556,211 L 575,258 L 582,322 L 575,384 L 540,405 L 490,400 L 474,360 L 467,294 L 464,250 Z",
    ];
    for (const p of reales) expect(validarPath(p)).toEqual({ ok: true });
  });

  it("rechaza comandos que no sean M/L/Z", () => {
    const r = validarPath("M 10,20 C 30,40 50,60 70,80 Z");
    expect(r.ok).toBe(false);
  });

  it("rechaza texto arbitrario (inyección)", () => {
    const r = validarPath('M 10,20 L 30,40 L 50,60 Z" onload="alert(1)');
    expect(r.ok).toBe(false);
  });

  it("rechaza menos de 3 puntos", () => {
    const r = validarPath("M 10,20 L 30,40 Z");
    expect(r.ok).toBe(false);
    if (!r.ok) expect(r.error).toContain("3");
  });

  it("rechaza más de 100 puntos", () => {
    const muchos = Array.from({ length: MAX_PUNTOS + 1 }, (_, i) => ({ x: i, y: i }));
    const r = validarPath(puntosAPath(muchos));
    expect(r.ok).toBe(false);
  });

  it("rechaza coordenadas fuera del lienzo", () => {
    expect(validarPath("M 10,20 L 700,20 L 55,90 Z").ok).toBe(false);
    expect(validarPath("M 10,20 L 100,20 L 55,900 Z").ok).toBe(false);
    expect(validarPath("M -5,20 L 100,20 L 55,90 Z").ok).toBe(false);
  });

  it("rechaza una forma sin cerrar", () => {
    expect(validarPath("M 10,20 L 100,20 L 55,90").ok).toBe(false);
  });

  it("rechaza cadena vacía", () => {
    expect(validarPath("   ").ok).toBe(false);
  });
});

describe("insertarPunto", () => {
  it("mete el punto después del índice dado", () => {
    const r = insertarPunto(triangulo, 0, { x: 55, y: 20 });
    expect(r).toHaveLength(4);
    expect(r[1]).toEqual({ x: 55, y: 20 });
  });
  it("no modifica el array original", () => {
    insertarPunto(triangulo, 0, { x: 1, y: 1 });
    expect(triangulo).toHaveLength(3);
  });
});

describe("quitarPunto", () => {
  it("saca el punto del índice", () => {
    expect(quitarPunto(triangulo, 1)).toEqual([triangulo[0], triangulo[2]]);
  });
  it("no baja de 3 puntos: con una forma mínima devuelve la misma", () => {
    expect(quitarPunto(triangulo, 0)).toHaveLength(3);
    const dos = [{ x: 1, y: 1 }, { x: 2, y: 2 }];
    expect(quitarPunto(dos, 0)).toEqual(dos);
  });
  it("con 4 puntos sí saca uno", () => {
    const cuadrado = [...triangulo, { x: 10, y: 90 }];
    expect(quitarPunto(cuadrado, 3)).toEqual(triangulo);
  });
});

describe("puntoMedio", () => {
  it("promedia las dos coordenadas", () => {
    expect(puntoMedio({ x: 0, y: 0 }, { x: 10, y: 20 })).toEqual({ x: 5, y: 10 });
  });
});

describe("LIENZO", () => {
  it("valida contra 640x597 y dibuja sobre 640x430", () => {
    expect(LIENZO.validacion).toEqual({ w: 640, h: 597 });
    expect(LIENZO.render).toEqual({ w: 640, h: 430 });
  });
  it("MIN_PUNTOS es 3", () => expect(MIN_PUNTOS).toBe(3));
});
```

- [x] **Step 2: Correr el test y verificar que falla**

Run: `npx vitest run src/lib/__tests__/cortes.test.ts`
Expected: FAIL — `Failed to resolve import "@/lib/cortes"`.

- [x] **Step 3: Escribir la implementación**

```ts
// src/lib/cortes.ts
// Geometría de las zonas de la vaca. Módulo puro (sin node ni "use server"):
// lo importan el editor del navegador y la validación del servidor.

export type Punto = { x: number; y: number };

/** El SVG se renderiza recortado a 430 de alto aunque la silueta esté definida
 *  sobre 597: se dibuja en `render` (lo que se ve) y se valida contra
 *  `validacion` (tolerante, acepta los paths viejos). */
export const LIENZO = {
  render: { w: 640, h: 430 },
  validacion: { w: 640, h: 597 },
} as const;

export const MIN_PUNTOS = 3;
export const MAX_PUNTOS = 100;

const redondear = (n: number) => Math.round(n * 10) / 10;

export function puntosAPath(puntos: Punto[]): string {
  if (puntos.length < MIN_PUNTOS) return "";
  const coords = puntos.map((p) => `${redondear(p.x)},${redondear(p.y)}`);
  return `M ${coords[0]} ${coords.slice(1).map((c) => `L ${c}`).join(" ")} Z`;
}

export function pathAPuntos(path: string): Punto[] {
  const nums = (path.match(/-?\d+(?:\.\d+)?/g) ?? []).map(Number);
  const puntos: Punto[] = [];
  for (let i = 0; i + 1 < nums.length; i += 2) puntos.push({ x: nums[i], y: nums[i + 1] });
  return puntos;
}

export type ResultadoValidacion = { ok: true } | { ok: false; error: string };

/** El path viaja del navegador al SVG público: se valida entero antes de guardar.
 *  Nada de "por las dudas lo dejamos pasar". */
export function validarPath(path: string): ResultadoValidacion {
  const limpio = path.trim();
  if (!limpio) return { ok: false, error: "Todavía no dibujaste la zona." };
  // Sólo M/L/Z, números, espacios, comas, puntos y signo menos.
  if (!/^[MLZmlz0-9\s,.-]+$/.test(limpio)) {
    return { ok: false, error: "El dibujo tiene caracteres que no corresponden." };
  }
  if (!/^m/i.test(limpio)) return { ok: false, error: "El dibujo tiene que arrancar con un punto." };
  if (!/z$/i.test(limpio)) return { ok: false, error: "La forma tiene que estar cerrada." };

  const puntos = pathAPuntos(limpio);
  if (puntos.length < MIN_PUNTOS) {
    return { ok: false, error: `Una zona necesita al menos ${MIN_PUNTOS} puntos.` };
  }
  if (puntos.length > MAX_PUNTOS) {
    return { ok: false, error: `Una zona no puede tener más de ${MAX_PUNTOS} puntos.` };
  }
  const { w, h } = LIENZO.validacion;
  for (const p of puntos) {
    if (!Number.isFinite(p.x) || !Number.isFinite(p.y)) {
      return { ok: false, error: "Hay coordenadas inválidas en el dibujo." };
    }
    if (p.x < 0 || p.x > w || p.y < 0 || p.y > h) {
      return { ok: false, error: "Hay puntos fuera del lienzo de la vaca." };
    }
  }
  return { ok: true };
}

/** Inserta `punto` justo después de `indice`. Devuelve un array nuevo. */
export function insertarPunto(puntos: Punto[], indice: number, punto: Punto): Punto[] {
  const copia = [...puntos];
  copia.splice(indice + 1, 0, punto);
  return copia;
}

/** Saca el punto de `indice`, salvo que eso deje la forma con menos de 3. */
export function quitarPunto(puntos: Punto[], indice: number): Punto[] {
  if (puntos.length <= MIN_PUNTOS) return puntos;
  return puntos.filter((_, i) => i !== indice);
}

export function puntoMedio(a: Punto, b: Punto): Punto {
  return { x: redondear((a.x + b.x) / 2), y: redondear((a.y + b.y) / 2) };
}
```

- [x] **Step 4: Correr el test y verificar que pasa**

Run: `npx vitest run src/lib/__tests__/cortes.test.ts`
Expected: PASS — 23 tests.

- [x] **Step 5: Commit**

```bash
git add src/lib/cortes.ts src/lib/__tests__/cortes.test.ts
git commit -m "$(cat <<'EOF'
feat(cortes): geometría y validación de las zonas de la vaca

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 2: Schema y migración 0007

**Files:**
- Modify: `src/db/schema.ts`
- Create: `drizzle/0007_cortes.sql`
- Modify: `drizzle/meta/_journal.json`

- [x] **Step 1: Agregar la tabla al schema**

En `src/db/schema.ts`, **antes** de `export const productos` (la FK necesita que `cortes` ya exista):

```ts
export const cortes = pgTable("cortes", {
  id: serial("id").primaryKey(),
  slug: text("slug").notNull().unique(),
  nombre: text("nombre").notNull(),
  path: text("path").notNull(),
  descripcion: text("descripcion"),
  orden: integer("orden").notNull().default(0),
  activo: boolean("activo").notNull().default(true),
  createdAt: timestamp("created_at").notNull().defaultNow(),
  updatedAt: timestamp("updated_at").notNull().defaultNow(),
});
```

Y dentro de `productos`, debajo de `cutId`:

```ts
  corteId: integer("corte_id").references(() => cortes.id, { onDelete: "set null" }),
```

- [x] **Step 2: Escribir la migración a mano**

`drizzle-kit generate` no sabe de la semilla ni del backfill, así que el `.sql` se escribe
completo. Crear `drizzle/0007_cortes.sql`:

```sql
CREATE TABLE "cortes" (
	"id" serial PRIMARY KEY NOT NULL,
	"slug" text NOT NULL,
	"nombre" text NOT NULL,
	"path" text NOT NULL,
	"descripcion" text,
	"orden" integer DEFAULT 0 NOT NULL,
	"activo" boolean DEFAULT true NOT NULL,
	"created_at" timestamp DEFAULT now() NOT NULL,
	"updated_at" timestamp DEFAULT now() NOT NULL,
	CONSTRAINT "cortes_slug_unique" UNIQUE("slug")
);
--> statement-breakpoint
ALTER TABLE "productos" ADD COLUMN "corte_id" integer;--> statement-breakpoint
ALTER TABLE "productos" ADD CONSTRAINT "productos_corte_id_cortes_id_fk" FOREIGN KEY ("corte_id") REFERENCES "public"."cortes"("id") ON DELETE set null ON UPDATE no action;--> statement-breakpoint
INSERT INTO "cortes" ("slug","nombre","path","descripcion","orden") VALUES
('cogote','Cogote','M 216,96 L 285,96 L 288,148 L 285,218 L 216,218 L 213,150 Z','Zona del cuello. Rico en colágeno y tejido conectivo. Músculos cervicales.',0),
('paleta','Paleta','M 283,96 L 372,97 L 376,150 L 372,222 L 364,282 L 336,308 L 305,305 L 280,280 L 276,224 L 274,150 Z','Zona delantera superior. Músculos supraespinoso, infraespinoso y subescapular del hombro.',1),
('pecho','Pecho','M 218,222 L 282,220 L 282,280 L 338,308 L 380,314 L 382,370 L 370,428 L 284,430 L 240,406 L 216,372 L 212,300 Z','Zona inferior delantera. Músculos pectorales profundos. Entre las patas delanteras.',2),
('ojo-de-bife','Ojo de Bife','M 348,97 L 446,98 L 449,152 L 445,172 L 348,170 L 344,152 Z','Región dorsal, entre costillas 6 a 9. Músculo longissimus dorsi, trapecio y dorsal ancho.',3),
('bife-de-chorizo','Bife de Chorizo','M 443,98 L 515,100 L 519,150 L 515,175 L 443,173 L 439,152 Z','Región dorso-lumbar. Músculo longissimus dorsi, sobre las 6 vértebras lumbares y últimas 4 dorsales.',4),
('lomo','Lomo','M 440,175 L 518,177 L 521,224 L 518,272 L 440,270 L 436,226 Z','Región sublumbar, debajo de la columna. Músculos psoas mayor, psoas menor e ilíaco. El menos ejercitado del animal.',5),
('asado-de-tira','Asado de Tira','M 314,168 L 448,170 L 446,224 L 440,270 L 432,342 L 418,402 L 342,405 L 318,378 L 308,314 L 300,244 L 298,194 Z','Costillar completo, cortado transversalmente a las 13 costillas. Músculos pectorales e intercostales.',6),
('entrana','Entraña','M 400,272 L 490,274 L 492,315 L 490,358 L 400,360 L 396,316 Z','Porción muscular del diafragma. Inserciones costales desde cara interna de últimas costillas. Una sola por media res.',7),
('vacio','Vacío','M 474,205 L 556,211 L 575,258 L 582,322 L 575,384 L 540,405 L 490,400 L 474,360 L 467,294 L 464,250 Z','Región abdominal lateral. Músculos oblicuos, recto abdominal y transverso. Entre últimas costillas y cadera.',8),
('cuadril','Cuadril','M 510,100 L 576,107 L 602,150 L 606,202 L 598,260 L 564,270 L 533,262 L 513,222 L 507,160 Z','Zona de la cadera posterior. Músculo glúteo medio y bíceps femoral.',9);
--> statement-breakpoint
UPDATE "productos" p SET "corte_id" = c."id" FROM "cortes" c WHERE p."cut_id" = c."slug";
```

- [x] **Step 3: Registrar la migración en el journal**

En `drizzle/meta/_journal.json`, agregar al final del array `entries` (después de la entrada
`0006_banner_alto`), respetando la coma del elemento anterior:

```json
    {
      "idx": 7,
      "version": "7",
      "when": 1785110400000,
      "tag": "0007_cortes",
      "breakpoints": true
    }
```

- [x] **Step 4: Aplicar en local y verificar**

```bash
npx drizzle-kit migrate
docker compose exec -T db psql -U cdmc -d cdmc -c "select id,slug,nombre,orden from cortes order by orden"
docker compose exec -T db psql -U cdmc -d cdmc -c "select nombre, cut_id, corte_id from productos where cut_id is not null"
```

Expected: 10 filas en `cortes` (cogote … cuadril), y los 4 productos que tenían `cut_id`
ahora con `corte_id` cargado y coherente.

- [x] **Step 5: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [x] **Step 6: Commit**

```bash
git add src/db/schema.ts drizzle/0007_cortes.sql drizzle/meta/_journal.json
git commit -m "$(cat <<'EOF'
feat(cortes): tabla cortes + productos.corte_id con semilla de los 10 actuales

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 3: Queries de lectura

**Files:**
- Modify: `src/db/queries.ts` (agregar al final)
- Test: `src/db/__tests__/queries.test.ts` (agregar un `describe`)

- [x] **Step 1: Escribir el test que falla**

Agregar al final de `src/db/__tests__/queries.test.ts`:

```ts
describe("queries de cortes", () => {
  it("getCortes trae los 10 sembrados ordenados", async () => {
    const { getCortes } = await import("@/db/queries");
    const rows = await getCortes();
    expect(rows.length).toBeGreaterThanOrEqual(10);
    expect(rows[0].slug).toBe("cogote");
    expect(rows[0]).toHaveProperty("path");
  });
  it("getCortesActivos no trae los apagados", async () => {
    const { getCortesActivos } = await import("@/db/queries");
    for (const c of await getCortesActivos()) expect(c.activo).toBe(true);
  });
  it("getCorteById devuelve undefined si no existe", async () => {
    const { getCorteById } = await import("@/db/queries");
    expect(await getCorteById(999999)).toBeUndefined();
  });
  it("getSlugsCortes no repite", async () => {
    const { getSlugsCortes } = await import("@/db/queries");
    const s = await getSlugsCortes();
    expect(new Set(s).size).toBe(s.length);
  });
  it("contarProductosDeCorte devuelve un número", async () => {
    const { contarProductosDeCorte, getCortes } = await import("@/db/queries");
    const primero = (await getCortes())[0];
    expect(typeof (await contarProductosDeCorte(primero.id))).toBe("number");
  });
});
```

- [x] **Step 2: Correr el test y verificar que falla**

Run: `npx vitest run src/db/__tests__/queries.test.ts`
Expected: FAIL — `getCortes is not a function`.

- [x] **Step 3: Escribir la implementación**

Agregar al final de `src/db/queries.ts`. `cortes` hay que sumarlo al import de `./schema`
(la línea 2 del archivo) y `count` al import de `drizzle-orm` (línea 3):

```ts
export async function getCortes() {
  return db.select().from(cortes).orderBy(asc(cortes.orden), asc(cortes.id));
}

export async function getCortesActivos() {
  return db
    .select()
    .from(cortes)
    .where(eq(cortes.activo, true))
    .orderBy(asc(cortes.orden), asc(cortes.id));
}

export async function getCorteById(id: number) {
  return (await db.select().from(cortes).where(eq(cortes.id, id)).limit(1))[0];
}

export async function getSlugsCortes() {
  return (await db.select({ slug: cortes.slug }).from(cortes)).map((r) => r.slug);
}

/** Cuántos productos quedarían sin corte si se borra este. */
export async function contarProductosDeCorte(id: number) {
  const r = await db
    .select({ n: count() })
    .from(productos)
    .where(eq(productos.corteId, id));
  return Number(r[0]?.n ?? 0);
}
```

- [x] **Step 4: Correr el test y verificar que pasa**

Run: `npx vitest run src/db/__tests__/queries.test.ts`
Expected: PASS — los 5 nuevos incluidos.

- [x] **Step 5: Commit**

```bash
git add src/db/queries.ts src/db/__tests__/queries.test.ts
git commit -m "$(cat <<'EOF'
feat(cortes): queries de lectura

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 4: Repositorio de escritura

**Files:**
- Create: `src/db/cortes-repo.ts`
- Test: `src/db/__tests__/cortes-repo.test.ts`

- [x] **Step 1: Escribir el test que falla**

```ts
// src/db/__tests__/cortes-repo.test.ts
import { describe, it, expect, afterEach } from "vitest";
import { crearCorte, actualizarCorte, borrarCorte, setCorteActivo } from "@/db/cortes-repo";
import { getCorteById, getCortes } from "@/db/queries";
import { crearProducto, borrarProducto } from "@/db/productos-repo";
import { getProductoById } from "@/db/queries";

const cortesCreados: number[] = [];
const productosCreados: number[] = [];

afterEach(async () => {
  for (const id of productosCreados.splice(0)) await borrarProducto(id).catch(() => {});
  for (const id of cortesCreados.splice(0)) await borrarCorte(id).catch(() => {});
});

async function nuevoCorte(nombre = "Corte de prueba") {
  const id = await crearCorte({
    nombre,
    slug: `test-corte-${cortesCreados.length}-${nombre.toLowerCase().replace(/\W+/g, "-")}`,
    path: "M 10,20 L 100,20 L 55,90 Z",
    descripcion: "Zona de prueba",
    orden: 50,
    activo: true,
  });
  cortesCreados.push(id);
  return id;
}

describe("cortes-repo", () => {
  it("crearCorte devuelve el id y el corte queda legible", async () => {
    const id = await nuevoCorte();
    const c = await getCorteById(id);
    expect(c?.nombre).toBe("Corte de prueba");
    expect(c?.path).toBe("M 10,20 L 100,20 L 55,90 Z");
  });

  it("actualizarCorte cambia solo lo enviado", async () => {
    const id = await nuevoCorte();
    await actualizarCorte(id, { nombre: "Renombrado", path: "M 1,1 L 2,2 L 3,3 Z" });
    const c = await getCorteById(id);
    expect(c?.nombre).toBe("Renombrado");
    expect(c?.path).toBe("M 1,1 L 2,2 L 3,3 Z");
    expect(c?.descripcion).toBe("Zona de prueba");
  });

  it("setCorteActivo prende y apaga", async () => {
    const id = await nuevoCorte();
    await setCorteActivo(id, false);
    expect((await getCorteById(id))?.activo).toBe(false);
  });

  it("borrarCorte deja los productos de ese corte sin corte, no los borra", async () => {
    const corteId = await nuevoCorte("Corte con producto");
    const prodId = await crearProducto({
      nombre: "Producto atado al corte",
      slug: `test-prod-corte-${Date.now()}`,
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
      activo: true,
      orden: 99,
    });
    productosCreados.push(prodId);

    await borrarCorte(corteId);
    cortesCreados.splice(cortesCreados.indexOf(corteId), 1);

    const p = await getProductoById(prodId);
    expect(p).toBeDefined();          // el producto sobrevive
    expect(p?.corteId).toBeNull();    // pero se queda sin corte
  });

  it("los 10 cortes sembrados siguen ahí después de las pruebas", async () => {
    const slugs = (await getCortes()).map((c) => c.slug);
    expect(slugs).toContain("asado-de-tira");
    expect(slugs).toContain("cuadril");
  });
});
```

- [x] **Step 2: Correr el test y verificar que falla**

Run: `npx vitest run src/db/__tests__/cortes-repo.test.ts`
Expected: FAIL — `Failed to resolve import "@/db/cortes-repo"`.

- [x] **Step 3: Escribir la implementación**

```ts
// src/db/cortes-repo.ts
import { db } from "@/db";
import { cortes } from "@/db/schema";
import { eq } from "drizzle-orm";

export type DatosCorte = typeof cortes.$inferInsert;

export async function crearCorte(datos: DatosCorte): Promise<number> {
  const [fila] = await db.insert(cortes).values(datos).returning({ id: cortes.id });
  return fila.id;
}

export async function actualizarCorte(id: number, cambios: Partial<DatosCorte>) {
  await db
    .update(cortes)
    .set({ ...cambios, updatedAt: new Date() })
    .where(eq(cortes.id, id));
}

/** La FK es ON DELETE SET NULL: los productos de este corte quedan sin corte,
 *  nunca se borran. */
export async function borrarCorte(id: number) {
  const [borrado] = await db.delete(cortes).where(eq(cortes.id, id)).returning();
  return borrado;
}

export async function setCorteActivo(id: number, valor: boolean) {
  await db
    .update(cortes)
    .set({ activo: valor, updatedAt: new Date() })
    .where(eq(cortes.id, id));
}

export async function reordenarCortes(ids: number[]) {
  await Promise.all(
    ids.map((id, i) => db.update(cortes).set({ orden: i }).where(eq(cortes.id, id))),
  );
}
```

- [x] **Step 4: Correr el test y verificar que pasa**

Run: `npx vitest run src/db/__tests__/cortes-repo.test.ts`
Expected: PASS — 5 tests. El `afterEach` deja la base como estaba (los 10 sembrados intactos).

- [x] **Step 5: Commit**

```bash
git add src/db/cortes-repo.ts src/db/__tests__/cortes-repo.test.ts
git commit -m "$(cat <<'EOF'
feat(cortes): repositorio de escritura con tests

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 5: CowDiagram recibe las regiones por props

El componente deja de saber cuáles son los cortes. Los 10 hardcodeados se van: su copia
autorizada ahora es la semilla de la migración 0007.

**Files:**
- Modify: `src/components/CowDiagram.tsx`
- Modify: `src/app/(site)/producto/[slug]/page.tsx`
- Modify: `src/app/admin/productos/CortePicker.tsx`

- [x] **Step 1: Cambiar el contrato del componente**

En `src/components/CowDiagram.tsx`:

1. Borrar por completo el bloque `export const cuts: CutRegion[] = [ ... ]` (líneas 126-192,
   desde el comentario `/** Argentine beef cuts mapped… */` hasta el `]` de cierre).
   **No tocar** `cowOutline`.

2. Dejar `CutRegion` con la descripción opcional:

```ts
export interface CutRegion {
  id: string
  name: string
  path: string
  description?: string | null
}
```

3. Agregar `regiones` a las props (el resto queda igual):

```ts
interface Props {
  /** Zonas a dibujar. Vienen de la tabla `cortes`. */
  regiones: CutRegion[]
  /** 'display' = modo normal de la landing (hover + tooltip).
   *  'selector' = modo admin: click selecciona un corte, se resalta en dorado. */
  mode?: 'display' | 'selector'
  activeCut?: string
  onCutClick?: (id: string) => void
  /** Solo válido en mode='selector': el cut_id actualmente seleccionado */
  selectedCut?: string
  onSelect?: (cutId: string) => void
  interactive?: boolean
}

export default function CowDiagram({
  regiones,
  mode = 'display',
  activeCut,
  onCutClick,
  selectedCut,
  onSelect,
  interactive = true,
}: Props) {
```

4. Reemplazar **todas** las referencias a la constante `cuts` por `regiones`. Son cuatro:
   - `const tooltipCut = cuts.find(...)` → `regiones.find(...)` (línea ~217)
   - `{cuts.filter(...)` dentro del `<g clipPath=…>` → `{regiones.filter(...)` (línea ~246)
   - `const cut = cuts.find(...)` en el bloque del label connector (línea ~290)
   - las dos `cuts.find(c => c.id === selectedCut)` / `=== hovered` del final (líneas ~343 y ~353)

- [x] **Step 2: Pasar las regiones desde la ficha pública**

En `src/app/(site)/producto/[slug]/page.tsx`:

Agregar `getCortesActivos` al import de `@/db/queries` que ya existe en el archivo, y dentro
del componente (antes de `const cowDiagramBlock`):

```tsx
  const cortesActivos = await getCortesActivos();
  const regiones = cortesActivos.map((c) => ({
    id: c.slug,
    name: c.nombre,
    path: c.path,
    description: c.descripcion,
  }));
```

Y cambiar la línea del componente (hoy `CowDiagram.tsx` se invoca en la 48):

```tsx
      <CowDiagram regiones={regiones} activeCut={producto.cutId} interactive={false} mode="display" />
```

(el `activeCut` sigue siendo el slug — se reconecta a `corteId` en la Task 10).

- [x] **Step 3: Pasar las regiones desde el selector del panel**

Reescribir `src/app/admin/productos/CortePicker.tsx` completo:

```tsx
"use client";

import { useState } from "react";
import CowDiagram, { type CutRegion } from "@/components/CowDiagram";

export default function CortePicker({
  inicial,
  regiones,
}: {
  inicial?: string | null;
  regiones: CutRegion[];
}) {
  const [cut, setCut] = useState<string | null>(inicial ?? null);
  const elegido = regiones.find((r) => r.id === cut);

  return (
    <div>
      <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
        Corte en la vaca
      </label>
      <p className="mb-3 text-[11px] text-cream/40">
        Tocá la zona de donde sale este producto. Se marca en dorado.
      </p>

      {regiones.length === 0 ? (
        <p className="border border-dashed border-dark-border px-4 py-6 text-center text-[11px] text-cream/30">
          Todavía no hay cortes dibujados.
        </p>
      ) : (
        <div className="border border-dark-border bg-dark-soft p-4">
          <CowDiagram
            regiones={regiones}
            mode="selector"
            selectedCut={cut ?? undefined}
            onSelect={setCut}
          />
        </div>
      )}

      <div className="mt-2 flex items-center justify-between">
        <span className="text-[11px] text-cream/50">
          {elegido ? `Seleccionado: ${elegido.name}` : "Sin corte asignado"}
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

      <input type="hidden" name="corteSlug" value={cut ?? ""} />
    </div>
  );
}
```

- [x] **Step 4: Enganchar el formulario de productos**

En `src/app/admin/productos/ProductoForm.tsx`:

Agregar el import del tipo (el componente no se usa acá, sólo se le pasa la prop al picker):

```tsx
import type { CutRegion } from "@/components/CowDiagram";
```

En la firma del componente, sumar `regiones: CutRegion[]` a las props y pasarla:

```tsx
      <CortePicker inicial={producto?.cutId} regiones={regiones} />
```

En `src/app/admin/productos/nuevo/page.tsx` y `src/app/admin/productos/[id]/editar/page.tsx`,
cargar los cortes y pasarlos (agregar `getCortesActivos` al import de `@/db/queries`):

```tsx
  const cortesActivos = await getCortesActivos();
  const regiones = cortesActivos.map((c) => ({
    id: c.slug,
    name: c.nombre,
    path: c.path,
    description: c.descripcion,
  }));
```

y en el JSX del formulario agregar `regiones={regiones}` junto a las props que ya tiene.

- [x] **Step 5: Verificar tipos y tests**

```bash
npx tsc --noEmit
npm test
```
Expected: `tsc` sin salida; tests igual que antes (ninguno tocaba `cuts`).

- [x] **Step 6: Verificar a ojo que el sitio no cambió**

```bash
docker compose up -d db && npm run dev -- -p 3002
```
Abrir `http://localhost:3002/producto/asado-de-tira`: la vaca tiene que verse **igual que
antes**, con la zona del asado resaltada. Si aparece vacía, la semilla de la 0007 no corrió.

- [x] **Step 7: Commit**

```bash
git add src/components/CowDiagram.tsx "src/app/(site)/producto/[slug]/page.tsx" src/app/admin/productos/CortePicker.tsx src/app/admin/productos/ProductoForm.tsx src/app/admin/productos/nuevo/page.tsx "src/app/admin/productos/[id]/editar/page.tsx"
git commit -m "$(cat <<'EOF'
refactor(cortes): CowDiagram recibe las zonas por props en vez de tenerlas fijas

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 6: Server actions de cortes

**Files:**
- Create: `src/app/admin/cortes/actions.ts`

No lleva test automático: `revalidatePath` y `redirect` necesitan contexto de request. Lo
testeable (validación del path, slug único) ya está cubierto por las Tasks 1 y 4.

- [x] **Step 1: Escribir el archivo completo**

```ts
// src/app/admin/cortes/actions.ts
"use server";
import { requireAdmin } from "@/lib/auth-guard";
import { getCorteById, getSlugsCortes } from "@/db/queries";
import {
  crearCorte as crearEnDb,
  actualizarCorte as actualizarEnDb,
  borrarCorte as borrarEnDb,
  setCorteActivo,
  type DatosCorte,
} from "@/db/cortes-repo";
import { validarPath } from "@/lib/cortes";
import { slugify } from "@/lib/slug";
import { siguienteSlugLibre } from "@/lib/producto-form";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

function texto(formData: FormData, campo: string): string | null {
  const v = formData.get(campo);
  return typeof v === "string" && v.trim() ? v.trim() : null;
}

function refrescar() {
  revalidatePath("/admin/cortes");
  revalidatePath("/admin/productos");
  revalidatePath("/productos");
  revalidatePath("/");
}

/** Valida nombre y dibujo. Devuelve el mensaje de error, o null si está todo bien. */
function revisar(nombre: string | null, path: string | null): string | null {
  if (!nombre) return "Poné un nombre para el corte";
  if (!path) return "Todavía no dibujaste la zona.";
  const r = validarPath(path);
  return r.ok ? null : r.error;
}

export async function crearCorteAction(formData: FormData) {
  await requireAdmin();
  const nombre = texto(formData, "nombre");
  const path = texto(formData, "path");
  const error = revisar(nombre, path);
  if (error) throw new Error(error);

  const slug = siguienteSlugLibre(slugify(nombre!), await getSlugsCortes());
  const datos: DatosCorte = {
    nombre: nombre!,
    slug,
    path: path!,
    descripcion: texto(formData, "descripcion"),
    orden: Number(formData.get("orden")) || 0,
    activo: formData.get("activo") === "on",
  };
  await crearEnDb(datos);

  refrescar();
  redirect("/admin/cortes");
}

export async function actualizarCorteAction(id: number, formData: FormData) {
  await requireAdmin();
  const actual = await getCorteById(id);
  if (!actual) throw new Error("Corte no encontrado");

  const nombre = texto(formData, "nombre");
  const path = texto(formData, "path");
  const error = revisar(nombre, path);
  if (error) throw new Error(error);

  await actualizarEnDb(id, {
    nombre: nombre!,
    slug: siguienteSlugLibre(slugify(nombre!), await getSlugsCortes(), actual.slug),
    path: path!,
    descripcion: texto(formData, "descripcion"),
    orden: Number(formData.get("orden")) || actual.orden,
    activo: formData.get("activo") === "on",
  });

  refrescar();
  redirect("/admin/cortes");
}

export async function borrarCorteAction(id: number) {
  await requireAdmin();
  await borrarEnDb(id);
  refrescar();
}

export async function toggleCorteActivoAction(id: number, valor: boolean) {
  await requireAdmin();
  await setCorteActivo(id, valor);
  refrescar();
}
```

- [x] **Step 2: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [x] **Step 3: Commit**

```bash
git add src/app/admin/cortes/actions.ts
git commit -m "$(cat <<'EOF'
feat(admin/cortes): server actions con validación del dibujo

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 7: El editor de dibujo

El corazón de la etapa. Dos modos: mientras la forma no está cerrada se dibuja (cada click
suma un punto); una vez cerrada se corrige (arrastrar puntos, agregar en el medio de un lado,
borrar el seleccionado). Sin librerías: SVG nativo y `getScreenCTM()` para pasar de píxeles de
pantalla a coordenadas del lienzo.

**Files:**
- Create: `src/app/admin/cortes/EditorCortes.tsx`

- [x] **Step 1: Escribir el componente**

```tsx
// src/app/admin/cortes/EditorCortes.tsx
"use client";

import { useCallback, useEffect, useRef, useState } from "react";
import { cowOutline } from "@/components/CowDiagram";
import {
  LIENZO,
  MAX_PUNTOS,
  MIN_PUNTOS,
  type Punto,
  insertarPunto,
  pathAPuntos,
  puntoMedio,
  puntosAPath,
  quitarPunto,
  validarPath,
} from "@/lib/cortes";

/** Otras zonas ya dibujadas, para no pisarlas sin darse cuenta. */
export type ZonaFondo = { id: number; path: string; nombre: string };

export default function EditorCortes({
  pathInicial = "",
  otrasZonas = [],
}: {
  pathInicial?: string;
  otrasZonas?: ZonaFondo[];
}) {
  const svgRef = useRef<SVGSVGElement>(null);
  const [puntos, setPuntos] = useState<Punto[]>(() => pathAPuntos(pathInicial));
  const [cerrada, setCerrada] = useState(pathInicial.trim().length > 0);
  const [seleccionado, setSeleccionado] = useState<number | null>(null);
  const [arrastrando, setArrastrando] = useState<number | null>(null);
  const [historial, setHistorial] = useState<Punto[][]>([]);

  const path = puntosAPath(puntos);
  const validacion = puntos.length >= MIN_PUNTOS ? validarPath(path) : null;

  const recordar = useCallback((previos: Punto[]) => {
    setHistorial((h) => [...h.slice(-49), previos]);
  }, []);

  // píxeles de pantalla → coordenadas del viewBox
  const aCoords = useCallback((clientX: number, clientY: number): Punto | null => {
    const svg = svgRef.current;
    const ctm = svg?.getScreenCTM();
    if (!svg || !ctm) return null;
    const pt = svg.createSVGPoint();
    pt.x = clientX;
    pt.y = clientY;
    const p = pt.matrixTransform(ctm.inverse());
    return { x: Math.round(p.x * 10) / 10, y: Math.round(p.y * 10) / 10 };
  }, []);

  const clickLienzo = (e: React.MouseEvent<SVGSVGElement>) => {
    if (cerrada || puntos.length >= MAX_PUNTOS) return;
    const p = aCoords(e.clientX, e.clientY);
    if (!p) return;
    recordar(puntos);
    setPuntos([...puntos, p]);
  };

  const cerrar = () => {
    if (puntos.length < MIN_PUNTOS) return;
    setCerrada(true);
    setSeleccionado(null);
  };

  const deshacer = () => {
    setHistorial((h) => {
      if (!h.length) return h;
      setPuntos(h[h.length - 1]);
      return h.slice(0, -1);
    });
  };

  const empezarDeCero = () => {
    recordar(puntos);
    setPuntos([]);
    setCerrada(false);
    setSeleccionado(null);
  };

  // arrastre de un punto: los listeners van en window para no perder el drag
  // si el puntero se escapa del svg
  useEffect(() => {
    if (arrastrando === null) return;
    const mover = (e: MouseEvent) => {
      const p = aCoords(e.clientX, e.clientY);
      if (!p) return;
      setPuntos((prev) => prev.map((q, i) => (i === arrastrando ? p : q)));
    };
    const soltar = () => setArrastrando(null);
    window.addEventListener("mousemove", mover);
    window.addEventListener("mouseup", soltar);
    return () => {
      window.removeEventListener("mousemove", mover);
      window.removeEventListener("mouseup", soltar);
    };
  }, [arrastrando, aCoords]);

  // Supr borra el punto seleccionado
  useEffect(() => {
    const tecla = (e: KeyboardEvent) => {
      if (seleccionado === null) return;
      if (e.key !== "Delete" && e.key !== "Backspace") return;
      const activo = document.activeElement?.tagName;
      if (activo === "INPUT" || activo === "TEXTAREA") return; // no robarle el borrar al form
      e.preventDefault();
      recordar(puntos);
      setPuntos(quitarPunto(puntos, seleccionado));
      setSeleccionado(null);
    };
    window.addEventListener("keydown", tecla);
    return () => window.removeEventListener("keydown", tecla);
  }, [seleccionado, puntos, recordar]);

  const agregarEnLado = (indice: number) => {
    const a = puntos[indice];
    const b = puntos[(indice + 1) % puntos.length];
    recordar(puntos);
    setPuntos(insertarPunto(puntos, indice, puntoMedio(a, b)));
  };

  return (
    <div>
      {/* Dibujar polígonos con el dedo es impreciso: en celular sólo se avisa. */}
      <p className="border border-dorado/30 bg-dorado/10 px-4 py-3 text-[11px] leading-snug text-dorado md:hidden">
        Para dibujar la zona entrá desde una computadora. Desde el celular podés cambiarle el
        nombre, prenderla o apagarla, pero no dibujarla.
      </p>

      <div className="hidden md:block">
        <div className="mb-3 flex flex-wrap items-center gap-2">
          <span className="text-[10px] uppercase tracking-[0.2em] text-cream/40">
            {cerrada ? "Corregir" : "Dibujar"}
          </span>
          <span className="text-[11px] text-cream/40">
            {cerrada
              ? "Arrastrá un punto para moverlo, tocá un rombo para agregar uno, Supr borra el elegido."
              : "Hacé click sobre la vaca para ir poniendo los puntos del contorno."}
          </span>
        </div>

        <div className="relative border border-dark-border bg-dark-soft">
          <svg
            ref={svgRef}
            viewBox={`0 0 ${LIENZO.render.w} ${LIENZO.render.h}`}
            className="w-full"
            style={{ cursor: cerrada ? "default" : "crosshair", maxHeight: "60vh" }}
            onClick={clickLienzo}
            onDoubleClick={cerrar}
          >
            <path
              d={cowOutline}
              fill="rgba(192,144,64,0.06)"
              stroke="rgba(192,144,64,0.22)"
              strokeWidth="1.4"
              strokeLinejoin="round"
            />

            {/* zonas ya existentes, apagadas, como referencia */}
            {otrasZonas.map((z) => (
              <path key={z.id} d={z.path} fill="rgba(240,232,214,0.05)" stroke="rgba(240,232,214,0.12)" strokeWidth="0.8" />
            ))}

            {/* la forma en construcción */}
            {puntos.length >= 2 && (
              <path
                d={cerrada ? path : `M ${puntos.map((p) => `${p.x},${p.y}`).join(" L ")}`}
                fill={cerrada ? "rgba(192,144,64,0.35)" : "none"}
                stroke="#C09040"
                strokeWidth="1.6"
                strokeLinejoin="round"
              />
            )}

            {/* rombos para agregar un punto en el medio de cada lado */}
            {cerrada &&
              puntos.map((p, i) => {
                const medio = puntoMedio(p, puntos[(i + 1) % puntos.length]);
                return (
                  <rect
                    key={`medio-${i}`}
                    x={medio.x - 3}
                    y={medio.y - 3}
                    width={6}
                    height={6}
                    transform={`rotate(45 ${medio.x} ${medio.y})`}
                    fill="#0f0d0a"
                    stroke="#C09040"
                    strokeWidth="1"
                    style={{ cursor: "copy" }}
                    onClick={(e) => {
                      e.stopPropagation();
                      agregarEnLado(i);
                    }}
                  />
                );
              })}

            {/* los puntos */}
            {puntos.map((p, i) => (
              <circle
                key={`p-${i}`}
                cx={p.x}
                cy={p.y}
                r={seleccionado === i ? 6 : 4.5}
                fill={seleccionado === i ? "#F0E8D6" : "#C09040"}
                stroke="#0f0d0a"
                strokeWidth="1.2"
                style={{ cursor: cerrada ? "grab" : "pointer" }}
                onMouseDown={(e) => {
                  if (!cerrada) return;
                  e.stopPropagation();
                  setSeleccionado(i);
                  setArrastrando(i);
                }}
                onClick={(e) => e.stopPropagation()}
              />
            ))}
          </svg>
        </div>

        <div className="mt-3 flex flex-wrap items-center gap-2">
          {!cerrada && (
            <button
              type="button"
              onClick={cerrar}
              disabled={puntos.length < MIN_PUNTOS}
              className="cursor-pointer border border-campo bg-campo px-3 py-1.5 text-[10px] font-semibold uppercase tracking-[0.15em] text-cream transition-colors hover:bg-campo-light disabled:cursor-not-allowed disabled:opacity-40"
            >
              Cerrar forma
            </button>
          )}
          <button
            type="button"
            onClick={deshacer}
            disabled={!historial.length}
            className="cursor-pointer border border-dark-border px-3 py-1.5 text-[10px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:border-dorado hover:text-dorado disabled:cursor-not-allowed disabled:opacity-40"
          >
            Deshacer
          </button>
          {seleccionado !== null && cerrada && (
            <button
              type="button"
              onClick={() => {
                recordar(puntos);
                setPuntos(quitarPunto(puntos, seleccionado));
                setSeleccionado(null);
              }}
              className="cursor-pointer border border-dark-border px-3 py-1.5 text-[10px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:border-red-400/60 hover:text-red-400"
            >
              Borrar punto
            </button>
          )}
          <button
            type="button"
            onClick={empezarDeCero}
            className="cursor-pointer text-[10px] uppercase tracking-[0.15em] text-cream/35 transition-colors hover:text-red-400"
          >
            Empezar de nuevo
          </button>

          <span className="ml-auto text-[11px] tabular-nums text-cream/35">
            {puntos.length} / {MAX_PUNTOS} puntos
          </span>
        </div>

        {validacion && !validacion.ok && (
          <p className="mt-2 text-[11px] text-red-400">{validacion.error}</p>
        )}
      </div>

      <input type="hidden" name="path" value={cerrada ? path : ""} />
    </div>
  );
}
```

- [x] **Step 2: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida. Si se queja de `cowOutline`, confirmá que `CowDiagram.tsx` lo siga
exportando (`export const cowOutline`) — la Task 5 borra `cuts`, no `cowOutline`.

- [x] **Step 3: Commit**

```bash
git add src/app/admin/cortes/EditorCortes.tsx
git commit -m "$(cat <<'EOF'
feat(admin/cortes): editor de dibujo sobre la vaca

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 8: Formulario y páginas de alta y edición

**Files:**
- Create: `src/app/admin/cortes/CorteForm.tsx`
- Create: `src/app/admin/cortes/nuevo/page.tsx`
- Create: `src/app/admin/cortes/[id]/editar/page.tsx`

- [x] **Step 1: Escribir el formulario compartido**

```tsx
// src/app/admin/cortes/CorteForm.tsx
import EditorCortes, { type ZonaFondo } from "./EditorCortes";
import SubmitButton from "../ofertas/SubmitButton";
import type { cortes } from "@/db/schema";

type Corte = typeof cortes.$inferSelect;

const campoBase =
  "w-full border-b border-dark-border bg-transparent pb-2 text-sm text-cream placeholder-cream/20 focus:border-dorado focus:outline-none";

export default function CorteForm({
  accion,
  corte,
  otrasZonas,
  textoBoton,
}: {
  accion: (formData: FormData) => void | Promise<void>;
  corte?: Corte;
  otrasZonas: ZonaFondo[];
  textoBoton: string;
}) {
  return (
    <form action={accion} className="space-y-8">
      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Nombre del corte
        </label>
        <input
          type="text"
          name="nombre"
          required
          defaultValue={corte?.nombre ?? ""}
          placeholder="Ej: Matambre"
          className={campoBase}
        />
      </div>

      <div>
        <label className="mb-1.5 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Descripción (opcional)
        </label>
        <textarea
          name="descripcion"
          rows={3}
          defaultValue={corte?.descripcion ?? ""}
          placeholder="Qué músculo es, de qué parte sale…"
          className={campoBase}
        />
        <p className="mt-1 text-[11px] text-cream/30">
          Se muestra en el sitio cuando el visitante pasa por encima de la zona.
        </p>
      </div>

      <div>
        <label className="mb-3 block text-[10px] uppercase tracking-[0.2em] text-cream/40">
          Zona en la vaca
        </label>
        <EditorCortes pathInicial={corte?.path ?? ""} otrasZonas={otrasZonas} />
      </div>

      <div className="flex flex-wrap items-center gap-6">
        <label className="flex cursor-pointer items-center gap-2 text-sm text-cream/70">
          <input
            type="checkbox"
            name="activo"
            defaultChecked={corte?.activo ?? true}
            className="h-4 w-4 cursor-pointer accent-dorado"
          />
          Visible en el sitio
        </label>
        <label className="flex items-center gap-2 text-sm text-cream/70">
          Orden
          <input
            type="number"
            name="orden"
            defaultValue={corte?.orden ?? 0}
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
// src/app/admin/cortes/nuevo/page.tsx
import Link from "next/link";
import { requireAdmin } from "@/lib/auth-guard";
import { getCortes } from "@/db/queries";
import { crearCorteAction } from "../actions";
import CorteForm from "../CorteForm";

export const dynamic = "force-dynamic";

export default async function NuevoCortePage() {
  await requireAdmin();
  const todos = await getCortes();
  const otrasZonas = todos.map((c) => ({ id: c.id, path: c.path, nombre: c.nombre }));

  return (
    <div className="mx-auto max-w-3xl px-6 py-10">
      <header className="mb-8 flex items-center justify-between border-b border-dark-border pb-6">
        <div>
          <div className="mb-3 h-[2px] w-10 bg-dorado" />
          <h1 className="font-display text-3xl font-light italic text-cream">Nuevo corte</h1>
        </div>
        <Link
          href="/admin/cortes"
          className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50 transition-colors hover:text-dorado"
        >
          ← Volver
        </Link>
      </header>

      <CorteForm accion={crearCorteAction} otrasZonas={otrasZonas} textoBoton="Crear corte" />
    </div>
  );
}
```

- [x] **Step 3: Escribir la página de edición**

```tsx
// src/app/admin/cortes/[id]/editar/page.tsx
import Link from "next/link";
import { notFound } from "next/navigation";
import { requireAdmin } from "@/lib/auth-guard";
import { getCorteById, getCortes } from "@/db/queries";
import { actualizarCorteAction } from "../../actions";
import CorteForm from "../../CorteForm";

export const dynamic = "force-dynamic";

export default async function EditarCortePage({ params }: { params: Promise<{ id: string }> }) {
  await requireAdmin();
  const { id } = await params;
  const corte = await getCorteById(Number(id));
  if (!corte) notFound();

  const todos = await getCortes();
  const otrasZonas = todos
    .filter((c) => c.id !== corte.id) // la propia se dibuja como forma editable, no de fondo
    .map((c) => ({ id: c.id, path: c.path, nombre: c.nombre }));

  return (
    <div className="mx-auto max-w-3xl px-6 py-10">
      <header className="mb-8 flex items-center justify-between border-b border-dark-border pb-6">
        <div>
          <div className="mb-3 h-[2px] w-10 bg-dorado" />
          <h1 className="font-display text-3xl font-light italic text-cream">{corte.nombre}</h1>
        </div>
        <Link
          href="/admin/cortes"
          className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50 transition-colors hover:text-dorado"
        >
          ← Volver
        </Link>
      </header>

      <CorteForm
        accion={actualizarCorteAction.bind(null, corte.id)}
        corte={corte}
        otrasZonas={otrasZonas}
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
git add src/app/admin/cortes/CorteForm.tsx src/app/admin/cortes/nuevo "src/app/admin/cortes/[id]"
git commit -m "$(cat <<'EOF'
feat(admin/cortes): formulario compartido + páginas de alta y edición

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 9: Lista de cortes

**Files:**
- Create: `src/app/admin/cortes/MiniCorte.tsx`
- Create: `src/app/admin/cortes/ToggleCorteButton.tsx`
- Create: `src/app/admin/cortes/BorrarCorteButton.tsx`
- Create: `src/app/admin/cortes/page.tsx`

- [x] **Step 1: Miniatura del corte**

```tsx
// src/app/admin/cortes/MiniCorte.tsx
import { cowOutline } from "@/components/CowDiagram";
import { LIENZO } from "@/lib/cortes";

/** Silueta chica con la zona pintada, para reconocer el corte de un vistazo. */
export default function MiniCorte({ path }: { path: string }) {
  return (
    <svg
      viewBox={`0 0 ${LIENZO.render.w} ${LIENZO.render.h}`}
      className="h-12 w-[72px] shrink-0"
      aria-hidden
    >
      <path d={cowOutline} fill="rgba(240,232,214,0.05)" stroke="rgba(240,232,214,0.15)" strokeWidth="2" />
      <path d={path} fill="#C09040" opacity={0.75} />
    </svg>
  );
}
```

- [x] **Step 2: Switch de activo**

```tsx
// src/app/admin/cortes/ToggleCorteButton.tsx
"use client";

import { useTransition } from "react";

export default function ToggleCorteButton({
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

- [x] **Step 3: Borrar avisando el impacto**

```tsx
// src/app/admin/cortes/BorrarCorteButton.tsx
"use client";

import { useTransition } from "react";

export default function BorrarCorteButton({
  nombre,
  productosAfectados,
  onBorrar,
}: {
  nombre: string;
  productosAfectados: number;
  onBorrar: () => Promise<void>;
}) {
  const [pending, startTransition] = useTransition();

  const aviso =
    productosAfectados === 0
      ? `¿Borrar "${nombre}"? No lo usa ningún producto.`
      : `¿Borrar "${nombre}"? ${productosAfectados} ${
          productosAfectados === 1 ? "producto queda" : "productos quedan"
        } sin corte asignado. Los productos NO se borran.`;

  return (
    <button
      type="button"
      disabled={pending}
      onClick={() => {
        if (!window.confirm(aviso)) return;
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

- [x] **Step 4: La lista**

```tsx
// src/app/admin/cortes/page.tsx
import Link from "next/link";
import { requireAdmin } from "@/lib/auth-guard";
import { getCortes, contarProductosDeCorte } from "@/db/queries";
import { borrarCorteAction, toggleCorteActivoAction } from "./actions";
import MiniCorte from "./MiniCorte";
import ToggleCorteButton from "./ToggleCorteButton";
import BorrarCorteButton from "./BorrarCorteButton";

export const dynamic = "force-dynamic";

export default async function CortesAdminPage() {
  await requireAdmin();
  const items = await getCortes();
  const usos = await Promise.all(items.map((c) => contarProductosDeCorte(c.id)));

  return (
    <div className="mx-auto max-w-4xl px-6 py-10">
      <header className="mb-8 flex items-end justify-between border-b border-dark-border pb-6">
        <div>
          <div className="mb-3 h-[2px] w-10 bg-dorado" />
          <h1 className="font-display text-3xl font-light italic text-cream">Cortes</h1>
          <p className="mt-2 text-[11px] text-cream/40">
            {items.length} zonas dibujadas sobre la vaca
          </p>
        </div>
        <Link
          href="/admin/cortes/nuevo"
          className="cursor-pointer border border-campo bg-campo px-3 py-1.5 text-[10px] font-semibold uppercase tracking-[0.15em] text-cream transition-colors hover:bg-campo-light"
        >
          ＋ Nuevo corte
        </Link>
      </header>

      {items.length === 0 ? (
        <p className="border border-dashed border-dark-border px-4 py-10 text-center text-xs text-cream/30">
          Todavía no hay cortes — dibujá el primero
        </p>
      ) : (
        <ul className="divide-y divide-dark-border border border-dark-border">
          {items.map((c, i) => (
            <li key={c.id} className="flex items-center gap-4 bg-dark-soft p-3">
              <MiniCorte path={c.path} />

              <div className="min-w-0 flex-1">
                <p className="truncate text-sm text-cream">{c.nombre}</p>
                <p className="mt-0.5 truncate text-[11px] text-cream/40">
                  orden {c.orden} · {usos[i]} {usos[i] === 1 ? "producto" : "productos"}
                </p>
              </div>

              <div className="flex shrink-0 items-center gap-4">
                <div className="flex items-center gap-1.5">
                  <span className="text-[9px] uppercase tracking-wider text-cream/35">Visible</span>
                  <ToggleCorteButton
                    activo={c.activo}
                    etiqueta={`Mostrar ${c.nombre} en el sitio`}
                    onToggle={toggleCorteActivoAction.bind(null, c.id)}
                  />
                </div>

                <div className="flex gap-1">
                  <Link
                    href={`/admin/cortes/${c.id}/editar`}
                    aria-label={`Editar ${c.nombre}`}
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
                  <BorrarCorteButton
                    nombre={c.nombre}
                    productosAfectados={usos[i]}
                    onBorrar={borrarCorteAction.bind(null, c.id)}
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

- [x] **Step 5: Verificar tipos**

Run: `npx tsc --noEmit`
Expected: sin salida.

- [x] **Step 6: Commit**

```bash
git add src/app/admin/cortes/page.tsx src/app/admin/cortes/MiniCorte.tsx src/app/admin/cortes/ToggleCorteButton.tsx src/app/admin/cortes/BorrarCorteButton.tsx
git commit -m "$(cat <<'EOF'
feat(admin/cortes): lista con miniatura, switch y borrado con aviso de impacto

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 10: Reconectar el ABM de productos a `corte_id`

Hasta acá el panel de productos sigue guardando el slug en `cut_id`. Se pasa a la FK.

**Files:**
- Modify: `src/app/admin/productos/actions.ts`
- Modify: `src/app/admin/productos/ProductoForm.tsx`
- Modify: `src/app/admin/productos/page.tsx`
- Modify: `src/db/queries.ts`
- Modify: `src/app/(site)/producto/[slug]/page.tsx`

- [x] **Step 1: Guardar la FK en las actions**

En `src/app/admin/productos/actions.ts`:

Agregar el import de la query de cortes junto a los que ya están:

```ts
import { getCortes } from "@/db/queries";
```

Reemplazar la línea `cutId: texto(formData, "cutId"),` dentro de `camposComunes` — como ahora
hay que resolver un slug contra la base, `camposComunes` pasa a ser `async`:

```ts
async function camposComunes(formData: FormData) {
  const categoriaId = Number(formData.get("categoriaId"));
  const corteSlug = texto(formData, "corteSlug");
  const corte = corteSlug ? (await getCortes()).find((c) => c.slug === corteSlug) : undefined;
  return {
    nombre: texto(formData, "nombre") ?? "",
    categoriaId: Number.isFinite(categoriaId) && categoriaId > 0 ? categoriaId : null,
    badge: texto(formData, "badge"),
    descripcion: texto(formData, "descripcion"),
    metodos: parsearMetodos(formData.get("metodos")),
    coccion: texto(formData, "coccion"),
    historia: texto(formData, "historia"),
    proTip: texto(formData, "proTip"),
    corteId: corte?.id ?? null,
    destacado: formData.get("destacado") === "on",
    activo: formData.get("activo") === "on",
  };
}
```

Y en las dos actions que la llaman, agregar el `await`:

```ts
  const comunes = await camposComunes(formData);
```

(está en `crearProductoAction` y en `actualizarProductoAction`).

- [x] **Step 2: El formulario manda el slug del corte elegido**

En `src/app/admin/productos/ProductoForm.tsx`, el `CortePicker` tiene que arrancar con el slug
del corte actual, no con `cutId`. Cambiar la prop `producto` para que reciba también el slug:
la página de edición se lo pasa resuelto. Reemplazar la línea del picker por:

```tsx
      <CortePicker inicial={corteSlugInicial} regiones={regiones} />
```

y agregar `corteSlugInicial` a las props del componente:

```tsx
  corteSlugInicial?: string | null;
```

En `src/app/admin/productos/[id]/editar/page.tsx`, resolver el slug antes de renderizar:

```tsx
  const corteActual = producto.corteId
    ? cortesActivos.find((c) => c.id === producto.corteId)
    : undefined;
```

y pasar `corteSlugInicial={corteActual?.slug ?? null}` al `ProductoForm`.

En `src/app/admin/productos/nuevo/page.tsx` no hace falta pasarla (queda `undefined`).

- [x] **Step 3: La lista muestra el nombre del corte**

En `src/db/queries.ts`, dentro de `getProductosAdmin`, reemplazar `cutId: productos.cutId,` por
el nombre del corte vía join (agregar el `leftJoin` debajo del de categorías):

```ts
export async function getProductosAdmin() {
  return db
    .select({
      id: productos.id,
      nombre: productos.nombre,
      slug: productos.slug,
      imagen: productos.imagen,
      corteNombre: cortes.nombre,
      destacado: productos.destacado,
      activo: productos.activo,
      orden: productos.orden,
      categoriaNombre: categorias.nombre,
    })
    .from(productos)
    .leftJoin(categorias, eq(productos.categoriaId, categorias.id))
    .leftJoin(cortes, eq(productos.corteId, cortes.id))
    .orderBy(productos.orden, productos.id);
}
```

En `src/app/admin/productos/page.tsx`, la línea que hoy dice `{p.cutId ?? "sin corte"}` pasa a:

```tsx
                  {p.categoriaNombre ?? "Sin categoría"} · {p.corteNombre ?? "sin corte"}
```

En `src/db/__tests__/queries.test.ts`, el test `getProductosAdmin incluye inactivos…` sigue
valiendo tal cual (chequea `categoriaNombre`). No hace falta tocarlo.

- [x] **Step 4: La ficha pública resuelve el corte por FK**

En `src/app/(site)/producto/[slug]/page.tsx`, reemplazar el bloque del diagrama:

```tsx
  const corteDelProducto = producto.corteId
    ? cortesActivos.find((c) => c.id === producto.corteId)
    : undefined;

  const cowDiagramBlock = corteDelProducto ? (
    <div className="mt-6 border border-dark-border bg-dark-card p-5">
      <div className="mb-3 flex items-center gap-3">
        <div className="h-px w-8 bg-dorado" />
        <span className="text-[10px] font-medium uppercase tracking-[0.2em] text-dorado/70">
          Ubicación del corte
        </span>
      </div>
      <CowDiagram
        regiones={regiones}
        activeCut={corteDelProducto.slug}
        interactive={false}
        mode="display"
      />
    </div>
  ) : null;
```

- [x] **Step 5: Verificar tipos y tests**

```bash
npx tsc --noEmit
npm test
```
Expected: `tsc` sin salida; tests verdes. El test de `productos-repo` que usa `cutId: "vacio"`
sigue pasando porque la columna `cut_id` todavía existe (se borra en la 0008).

- [x] **Step 6: Commit**

```bash
git add src/app/admin/productos src/db/queries.ts "src/app/(site)/producto/[slug]/page.tsx"
git commit -m "$(cat <<'EOF'
feat(productos): el corte se guarda por clave foránea en vez de texto suelto

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

---

### Task 11: Navegación y verificación end-to-end

**Files:**
- Modify: `src/app/admin/page.tsx`
- Modify: `src/components/AdminNav.tsx`

- [x] **Step 1: Tarjeta en el dashboard**

En `src/app/admin/page.tsx`, agregar al array `secciones`, después de la de Productos:

```ts
  { href: "/admin/cortes", titulo: "Cortes", desc: "Zonas de la vaca", listo: true },
```

- [x] **Step 2: Link en la barra del panel**

En `src/components/AdminNav.tsx`, después del link "Productos":

```tsx
          <Link
            href="/admin/cortes"
            className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:text-dorado"
          >
            Cortes
          </Link>
```

- [x] **Step 3: Verificar tipos y suite completa**

```bash
npx tsc --noEmit
npm test
npm run build
```
Expected: `tsc` sin salida; **111 tests** = 78 previos + 23 (Task 1) + 5 (Task 3) + 5 (Task 4).
Si el número no coincide, revisar qué archivo de test quedó sin correr.
`npm run build` tiene que compilar sin errores y listar `/admin/cortes` entre las rutas.

- [x] **Step 4: Prueba manual en local**

```bash
docker compose up -d db
npm run dev -- -p 3002
```

Con `BETTER_AUTH_URL=http://localhost:3002` en `.env.local`. Entrar a
`http://localhost:3002/admin/cortes` y verificar:

1. La lista muestra los **10 cortes sembrados**, cada uno con su miniatura reconocible y la
   cantidad de productos que lo usan (asado-de-tira y los otros 3 migrados deberían marcar 1).
2. "Nuevo corte" → nombre "Matambre", hacer 5-6 clicks sobre el costado de la vaca →
   "Cerrar forma" → Crear. Vuelve a la lista y aparece con su miniatura.
3. Editar ese corte → arrastrar un punto: la forma se deforma en vivo. Tocar un rombo del medio
   de un lado: aparece un punto nuevo. Seleccionar un punto y apretar Supr: se borra. Deshacer
   vuelve atrás. Guardar.
4. Ir a `/admin/productos/nuevo`: la vaca del selector ahora incluye "Matambre" y se puede
   elegir. Crear un producto con ese corte.
5. Abrir la ficha pública de ese producto: se ve la vaca con la zona de Matambre resaltada y,
   al pasar el mouse, el tooltip con su descripción.
6. Apagar "Visible" en Matambre → desaparece del selector del panel y de la vaca pública.
7. Borrar Matambre → el aviso dice cuántos productos quedan sin corte; al confirmar, el
   producto **sigue existiendo** y en la lista de productos figura "sin corte".
8. Con las DevTools, forzar un path inválido y enviar:
   ```js
   document.querySelector('input[name=path]').value = 'M 10,20 C 30,40 50,60 70,80 Z';
   document.querySelector('form button[type=submit]').click();
   ```
   Tiene que fallar con el mensaje del validador, no guardarse.

- [x] **Step 5: Commit**

```bash
git add src/app/admin/page.tsx src/components/AdminNav.tsx
git commit -m "$(cat <<'EOF'
feat(admin): acceso a Cortes desde el panel y la navegación

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

- [x] **Step 6: Deploy a staging**

Esta etapa **sí lleva migración**, así que el deploy no es el redeploy común. Según el SOP, el
clasificador de auto-mode veta el DDL remoto: **Franco corre estos comandos con `!`**.

Primero calcular el hash que espera el ledger de drizzle:

```bash
sha256sum drizzle/0007_cortes.sql
```

Después, en el VPS (reemplazando `<SHA>` por ese valor y `<WHEN>` por el `when` del journal):

```bash
git push origin main

ssh -i ~/.ssh/id_hostinger root@187.127.32.55 "docker exec -i cdmc-db psql -U cdmc -d cdmc" < drizzle/0007_cortes.sql

ssh -i ~/.ssh/id_hostinger root@187.127.32.55 "docker exec cdmc-db psql -U cdmc -d cdmc -c \"INSERT INTO drizzle.__drizzle_migrations (hash, created_at) VALUES ('<SHA>', <WHEN>)\""

ssh -i ~/.ssh/id_hostinger root@187.127.32.55 "set -e; cd /opt/cdmc-src; git -c core.sshCommand='ssh -i /root/.ssh/cdmc_deploy' pull --ff-only; docker compose -f docker-compose.prod.yml build cdmc-app; docker compose -f docker-compose.prod.yml up -d cdmc-app"
```

Verificar después:

```bash
curl -s -o /dev/null -w "home:%{http_code}\n" https://cdmc.sbflows.com/
curl -s -o /dev/null -w "cortes:%{http_code}\n" https://cdmc.sbflows.com/admin/cortes   # 307 sin sesión
```

Y en staging, con sesión: que `/admin/cortes` liste los 10 y que una ficha de producto siga
mostrando su zona.

---

## Qué queda fuera de esta etapa

- **La vaca interactiva pública** (Etapa 3): tocar una zona en `/productos` y ver qué productos
  salen de ahí, con `getCortesConProductos()` sin N+1.
- **Migración 0008**: eliminar `productos.cut_id`, recién después de verificar la 0007 en
  staging. Hasta entonces la columna queda como red de seguridad para poder volver atrás.
- **Reordenar cortes arrastrando**: `reordenarCortes` queda en el repositorio (testeada) pero el
  `orden` se edita a mano en el formulario, igual que en productos.
- **Dibujar desde el celular**: decisión del spec, el canvas muestra un aviso.
