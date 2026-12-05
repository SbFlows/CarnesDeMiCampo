# Carrito → Pedido → WhatsApp por sucursal — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reinsertar en `cdmc-web` el flujo de pedido: el visitante arma una lista de cortes (sin precios, por kg o unidad) y la envía por WhatsApp a la sucursal que elige.

**Architecture:** Lógica pura en `src/lib/pedido.ts` (testeable). Estado global vía `PedidoProvider` (React Context + localStorage SSR-safe) montado en el layout `(site)`, que también recibe las sucursales (server) y renderiza el drawer. Componentes client: `BotonAgregarPedido`, ícono de carrito en Navbar, `PedidoDrawer` con checkout. Un campo nuevo `unidad` en `productos` (migración Drizzle) + su select en el ABM.

**Tech Stack:** Next.js 16 (App Router), React 19, Drizzle 0.45 + postgres, Tailwind v4, react-hook-form, motion, Vitest. Repo: `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web`.

**Nota de commits:** el plan marca commits por tarea (patrón del skill). Al EJECUTAR se respeta la preferencia del dueño: no commitear hasta que lo pida (se consolida al final).

---

### Task 1: Columna `unidad` en `productos` + migración

**Files:**
- Modify: `src/db/schema.ts` (tabla `productos`, ~línea 23-42)
- Create: `drizzle/0008_unidad.sql` (generada)

- [ ] **Step 1: Agregar la columna al schema**

En `src/db/schema.ts`, dentro de `productos`, junto a los demás campos (mismo estilo que `cutId`/`destacado`):

```ts
unidad: text("unidad").notNull().default("kg"), // 'kg' | 'unidad'
```

- [ ] **Step 2: Generar la migración**

Run: `cd /home/karim/Documentos/Sardi/liniersWebs/cdmc-web && npx drizzle-kit generate --name unidad`
Expected: crea `drizzle/0008_unidad.sql` con `ALTER TABLE "productos" ADD COLUMN "unidad" text DEFAULT 'kg' NOT NULL;` + entrada en `drizzle/meta/_journal.json` + snapshot.

- [ ] **Step 3: Aplicar en dev local**

Run: `cd /home/karim/Documentos/Sardi/liniersWebs/cdmc-web && npx drizzle-kit migrate`
Expected: aplica 0008 sin error. (En el VPS la aplica Franco a mano — DDL remoto lo veta el clasificador auto-mode.)

- [ ] **Step 4: Verificar typecheck**

Run: `cd /home/karim/Documentos/Sardi/liniersWebs/cdmc-web && npx tsc --noEmit`
Expected: EXIT 0 (todos los `$inferSelect` de productos ahora incluyen `unidad`).

- [ ] **Step 5: Commit** — `git add src/db/schema.ts drizzle/ && git commit -m "feat(db): campo unidad en productos (kg|unidad)"`

---

### Task 2: Select de unidad en el ABM de productos

**Files:**
- Modify: `src/app/admin/productos/ProductoForm.tsx` (después del bloque Categoría, ~línea 69)
- Modify: `src/app/admin/productos/actions.ts` (`camposComunes`, ~línea 43-55)

- [ ] **Step 1: Agregar el `<select name="unidad">` al form**

En `ProductoForm.tsx`, replicando el patrón del select de categoría, insertar un bloque nuevo (con su `<label>`):

```tsx
<div>
  <label className="mb-1.5 block text-[11px] font-medium uppercase tracking-wider text-cream/50">
    Unidad de venta
  </label>
  <select
    name="unidad"
    defaultValue={producto?.unidad ?? "kg"}
    className="w-full cursor-pointer border border-dark-border bg-dark-card px-3 py-2 text-sm text-cream focus:border-dorado focus:outline-none"
  >
    <option value="kg">Por kilo (kg)</option>
    <option value="unidad">Por unidad</option>
  </select>
</div>
```

- [ ] **Step 2: Persistir el campo en la server action**

En `actions.ts`, dentro de `camposComunes(formData)`, agregar una línea al objeto que se retorna:

```ts
unidad: texto(formData, "unidad") ?? "kg",
```

(No se toca `productos-repo.ts`: `crearEnDb`/`actualizarEnDb` spreadean `DatosProducto` = `$inferInsert`, que ya incluye `unidad`.)

- [ ] **Step 3: Verificar typecheck**

Run: `npx tsc --noEmit`
Expected: EXIT 0.

- [ ] **Step 4: Verificación manual (dev)**

Levantar dev, ir a `/admin/productos/nuevo` y `/admin/productos/[id]/editar`: el select aparece, guarda y en edición muestra el valor guardado. (Login admin requerido.)

- [ ] **Step 5: Commit** — `git commit -am "feat(admin): selector de unidad (kg|unidad) en ABM productos"`

---

### Task 3: Lógica pura del pedido (`src/lib/pedido.ts`) + tests

**Files:**
- Create: `src/lib/pedido.ts`
- Test: `src/lib/__tests__/pedido.test.ts`

- [ ] **Step 1: Escribir los tests (fallan primero)**

```ts
import { describe, it, expect } from "vitest";
import {
  agregarItem, quitarItem, actualizarCantidad, cantidadItems,
  formatearCantidad, mensajePedido, PASO, type ItemPedido,
} from "@/lib/pedido";

const base = (over: Partial<ItemPedido> = {}): ItemPedido => ({
  id: 1, nombre: "Asado de tira", slug: "asado-de-tira", imagen: null, unidad: "kg", cantidad: 1, ...over,
});

describe("pedido — mutaciones", () => {
  it("agrega un item nuevo", () => {
    const r = agregarItem([], base(), 1.5);
    expect(r).toHaveLength(1);
    expect(r[0].cantidad).toBe(1.5);
  });
  it("suma cantidad si el item ya existe (match por id)", () => {
    const r = agregarItem([base({ cantidad: 1 })], base(), 0.5);
    expect(r).toHaveLength(1);
    expect(r[0].cantidad).toBe(1.5);
  });
  it("quita un item por id", () => {
    expect(quitarItem([base()], 1)).toHaveLength(0);
  });
  it("actualizar a 0 o menos quita el item", () => {
    expect(actualizarCantidad([base()], 1, 0)).toHaveLength(0);
  });
  it("actualizar setea la cantidad", () => {
    expect(actualizarCantidad([base()], 1, 3)[0].cantidad).toBe(3);
  });
  it("cantidadItems cuenta líneas distintas", () => {
    expect(cantidadItems([base(), base({ id: 2 })])).toBe(2);
  });
  it("PASO define 0,5 para kg y 1 para unidad", () => {
    expect(PASO.kg).toBe(0.5);
    expect(PASO.unidad).toBe(1);
  });
});

describe("pedido — formato", () => {
  it("formatea kg con coma decimal", () => {
    expect(formatearCantidad(base({ unidad: "kg", cantidad: 1.5 }))).toBe("1,5 kg");
    expect(formatearCantidad(base({ unidad: "kg", cantidad: 2 }))).toBe("2 kg");
  });
  it("formatea unidad en singular/plural", () => {
    expect(formatearCantidad(base({ unidad: "unidad", cantidad: 1 }))).toBe("1 unidad");
    expect(formatearCantidad(base({ unidad: "unidad", cantidad: 3 }))).toBe("3 unidades");
  });
});

describe("pedido — mensaje WhatsApp", () => {
  const items: ItemPedido[] = [
    base({ id: 1, nombre: "Asado de tira", unidad: "kg", cantidad: 1.5 }),
    base({ id: 2, nombre: "Pollo entero", unidad: "unidad", cantidad: 2 }),
  ];
  it("incluye cliente, sucursal e items", () => {
    const m = mensajePedido(items, { nombre: "Juan", sucursalNombre: "Casa Central" });
    expect(m).toContain("Pedido");
    expect(m).toContain("Cliente: Juan");
    expect(m).toContain("Sucursal: Casa Central");
    expect(m).toContain("• Asado de tira — 1,5 kg");
    expect(m).toContain("• Pollo entero — 2 unidades");
  });
  it("agrega notas solo si están", () => {
    expect(mensajePedido(items, { nombre: "J", sucursalNombre: "S", notas: "fino" })).toContain("Notas: fino");
    expect(mensajePedido(items, { nombre: "J", sucursalNombre: "S" })).not.toContain("Notas:");
  });
  it("lanza si el pedido está vacío", () => {
    expect(() => mensajePedido([], { nombre: "J", sucursalNombre: "S" })).toThrow();
  });
});
```

- [ ] **Step 2: Correr los tests → fallan**

Run: `npx vitest run src/lib/__tests__/pedido.test.ts`
Expected: FAIL ("Cannot find module '@/lib/pedido'").

- [ ] **Step 3: Implementar `src/lib/pedido.ts`**

```ts
// Lógica pura del pedido (sin React, sin precios). Testeable.
export type Unidad = "kg" | "unidad";

export interface ItemPedido {
  id: number;
  nombre: string;
  slug: string;
  imagen: string | null;
  unidad: Unidad;
  cantidad: number;
}

export const PASO: Record<Unidad, number> = { kg: 0.5, unidad: 1 };
export const MINIMO: Record<Unidad, number> = { kg: 0.5, unidad: 1 };

const round3 = (n: number) => Math.round(n * 1000) / 1000;

export function agregarItem(items: ItemPedido[], item: ItemPedido, cantidad: number): ItemPedido[] {
  const existe = items.find((i) => i.id === item.id);
  if (existe) {
    return items.map((i) => (i.id === item.id ? { ...i, cantidad: round3(i.cantidad + cantidad) } : i));
  }
  return [...items, { ...item, cantidad: round3(cantidad) }];
}

export function quitarItem(items: ItemPedido[], id: number): ItemPedido[] {
  return items.filter((i) => i.id !== id);
}

export function actualizarCantidad(items: ItemPedido[], id: number, cantidad: number): ItemPedido[] {
  if (cantidad <= 0) return quitarItem(items, id);
  return items.map((i) => (i.id === id ? { ...i, cantidad: round3(cantidad) } : i));
}

export function cantidadItems(items: ItemPedido[]): number {
  return items.length;
}

export function formatearCantidad(item: ItemPedido): string {
  if (item.unidad === "kg") {
    const txt = String(item.cantidad).replace(".", ",");
    return `${txt} kg`;
  }
  return `${item.cantidad} ${item.cantidad === 1 ? "unidad" : "unidades"}`;
}

export function mensajePedido(
  items: ItemPedido[],
  datos: { nombre?: string; sucursalNombre?: string; notas?: string },
): string {
  if (items.length === 0) throw new Error("El pedido está vacío");
  const lineas: string[] = ["🥩 *Pedido — Carnes de Mi Campo*"];
  if (datos.nombre) lineas.push(`Cliente: ${datos.nombre}`);
  if (datos.sucursalNombre) lineas.push(`Sucursal: ${datos.sucursalNombre}`);
  lineas.push("");
  for (const it of items) lineas.push(`• ${it.nombre} — ${formatearCantidad(it)}`);
  lineas.push("");
  if (datos.notas) lineas.push(`Notas: ${datos.notas}`);
  return lineas.join("\n").trim();
}
```

- [ ] **Step 4: Correr los tests → pasan**

Run: `npx vitest run src/lib/__tests__/pedido.test.ts`
Expected: PASS (todos).

- [ ] **Step 5: Commit** — `git add src/lib/pedido.ts src/lib/__tests__/pedido.test.ts && git commit -m "feat(pedido): lógica pura del pedido + tests"`

---

### Task 4: `PedidoProvider` (Context + localStorage SSR-safe)

**Files:**
- Create: `src/components/pedido/PedidoProvider.tsx`
- Modify: `src/app/(site)/layout.tsx`

- [ ] **Step 1: Crear el provider**

`src/components/pedido/PedidoProvider.tsx`:

```tsx
"use client";

import { createContext, useContext, useEffect, useState, type ReactNode } from "react";
import {
  agregarItem, quitarItem, actualizarCantidad, cantidadItems, type ItemPedido,
} from "@/lib/pedido";
import type { sucursales } from "@/db/schema";

type Sucursal = typeof sucursales.$inferSelect;

type Ctx = {
  items: ItemPedido[];
  sucursales: Sucursal[];
  abierto: boolean;
  abrir: () => void;
  cerrar: () => void;
  agregar: (item: ItemPedido, cantidad: number) => void;
  quitar: (id: number) => void;
  actualizar: (id: number, cantidad: number) => void;
  vaciar: () => void;
  total: number;
};

const PedidoCtx = createContext<Ctx | null>(null);
const STORAGE_KEY = "cdmc-pedido";

export function usePedido(): Ctx {
  const ctx = useContext(PedidoCtx);
  if (!ctx) throw new Error("usePedido debe usarse dentro de PedidoProvider");
  return ctx;
}

export default function PedidoProvider({
  sucursales, children,
}: { sucursales: Sucursal[]; children: ReactNode }) {
  const [items, setItems] = useState<ItemPedido[]>([]);
  const [abierto, setAbierto] = useState(false);
  const [hidratado, setHidratado] = useState(false);

  // Hidratar desde localStorage tras el mount (SSR-safe).
  useEffect(() => {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) setItems(JSON.parse(raw));
    } catch {}
    setHidratado(true);
  }, []);

  // Persistir solo después de hidratar (no pisar con [] en el primer render).
  useEffect(() => {
    if (!hidratado) return;
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(items)); } catch {}
  }, [items, hidratado]);

  const value: Ctx = {
    items,
    sucursales,
    abierto,
    abrir: () => setAbierto(true),
    cerrar: () => setAbierto(false),
    agregar: (item, cantidad) => { setItems((p) => agregarItem(p, item, cantidad)); setAbierto(true); },
    quitar: (id) => setItems((p) => quitarItem(p, id)),
    actualizar: (id, cantidad) => setItems((p) => actualizarCantidad(p, id, cantidad)),
    vaciar: () => setItems([]),
    total: cantidadItems(items),
  };

  return <PedidoCtx.Provider value={value}>{children}</PedidoCtx.Provider>;
}
```

- [ ] **Step 2: Montar el provider en el layout `(site)`**

En `src/app/(site)/layout.tsx`: importar `getSucursalesActivas` y `PedidoProvider`, traer sucursales, y envolver el árbol. Reemplazar el cuerpo del return:

```tsx
import { getSucursalesActivas } from "@/db/queries";
import PedidoProvider from "@/components/pedido/PedidoProvider";
// ...
export default async function SiteLayout({ children }: { children: React.ReactNode }) {
  const [session, sucs] = await Promise.all([getSessionOrNull(), getSucursalesActivas()]);
  return (
    <PedidoProvider sucursales={sucs}>
      <JsonLd data={organizationLd()} />
      <Navbar isAdmin={!!session} />
      {children}
      <Footer />
      <WhatsAppFAB />
    </PedidoProvider>
  );
}
```

- [ ] **Step 3: Verificar typecheck y home**

Run: `npx tsc --noEmit` (Expected: EXIT 0). Levantar dev y confirmar que la home carga 200 (el provider no rompe SSR).

- [ ] **Step 4: Commit** — `git add -A && git commit -m "feat(pedido): PedidoProvider (context + localStorage) montado en layout"`

---

### Task 5: `BotonAgregarPedido` (stepper para ficha + quick-add)

**Files:**
- Create: `src/components/pedido/BotonAgregarPedido.tsx`

- [ ] **Step 1: Crear el componente (dos modos)**

`src/components/pedido/BotonAgregarPedido.tsx`:

```tsx
"use client";

import { useState } from "react";
import { usePedido } from "./PedidoProvider";
import { PASO, MINIMO, type ItemPedido, type Unidad } from "@/lib/pedido";

type ProdMin = { id: number; nombre: string; slug: string; imagen: string | null; unidad: string };

function toItem(p: ProdMin, cantidad: number): ItemPedido {
  return { id: p.id, nombre: p.nombre, slug: p.slug, imagen: p.imagen, unidad: (p.unidad as Unidad) ?? "kg", cantidad };
}

// Modo "quick": un botón que agrega la cantidad mínima. Modo "full": stepper + botón.
export default function BotonAgregarPedido({ producto, variant = "full" }: { producto: ProdMin; variant?: "full" | "quick" }) {
  const { agregar } = usePedido();
  const unidad = ((producto.unidad as Unidad) ?? "kg");
  const paso = PASO[unidad];
  const min = MINIMO[unidad];
  const [cantidad, setCantidad] = useState(min);
  const [hecho, setHecho] = useState(false);

  const feedback = () => { setHecho(true); setTimeout(() => setHecho(false), 1600); };

  if (variant === "quick") {
    return (
      <button
        type="button"
        onClick={(e) => { e.preventDefault(); e.stopPropagation(); agregar(toItem(producto, min), min); feedback(); }}
        aria-label={`Agregar ${producto.nombre} al pedido`}
        className="flex min-h-[36px] items-center justify-center gap-1 bg-dorado px-3 text-[10px] font-semibold uppercase tracking-wider text-dark transition-colors hover:bg-dorado-light"
      >
        {hecho ? "✓ Agregado" : "+ Pedido"}
      </button>
    );
  }

  const label = unidad === "kg" ? "kg" : "u.";
  const cantTxt = unidad === "kg" ? String(cantidad).replace(".", ",") : String(cantidad);

  return (
    <div className="mt-6 flex flex-col gap-3 sm:flex-row sm:items-stretch">
      <div className="flex items-center border border-dark-border">
        <button type="button" aria-label="Restar"
          onClick={() => setCantidad((c) => Math.max(min, Math.round((c - paso) * 1000) / 1000))}
          className="flex h-11 w-11 items-center justify-center text-lg text-cream/70 hover:text-cream">−</button>
        <span className="min-w-[72px] text-center text-sm text-cream">{cantTxt} {label}</span>
        <button type="button" aria-label="Sumar"
          onClick={() => setCantidad((c) => Math.round((c + paso) * 1000) / 1000)}
          className="flex h-11 w-11 items-center justify-center text-lg text-cream/70 hover:text-cream">+</button>
      </div>
      <button type="button"
        onClick={() => { agregar(toItem(producto, cantidad), cantidad); feedback(); }}
        className="flex min-h-[44px] flex-1 items-center justify-center gap-2 bg-dorado px-6 text-[11px] font-semibold uppercase tracking-wider text-dark transition-all hover:bg-dorado-light">
        {hecho ? "✓ Agregado al pedido" : "Agregar al pedido"}
      </button>
    </div>
  );
}
```

- [ ] **Step 2: Verificar typecheck**

Run: `npx tsc --noEmit`
Expected: EXIT 0.

- [ ] **Step 3: Commit** — `git add -A && git commit -m "feat(pedido): BotonAgregarPedido (stepper + quick-add)"`

---

### Task 6: Ficha de producto — reemplazar "Consultar" por "Agregar al pedido"

**Files:**
- Modify: `src/app/(site)/producto/[slug]/page.tsx` (bloque ~146-164; imports ~7-8)

- [ ] **Step 1: Reemplazar el bloque de CTAs**

Sustituir el `<div className="mt-6 flex flex-col gap-2 sm:flex-row">…</div>` (el que tiene el `<a>` "Consultar por WhatsApp" + Link "Ver todos los cortes") por:

```tsx
<BotonAgregarPedido
  producto={{ id: producto.id, nombre: producto.nombre, slug: producto.slug, imagen: producto.imagen, unidad: producto.unidad }}
/>
<Link
  href="/productos"
  className="mt-3 inline-flex cursor-pointer items-center justify-center border border-dark-border px-6 py-3 text-[11px] font-semibold uppercase tracking-wider text-cream/55 transition-all hover:border-cream/30 hover:text-cream"
>
  Ver todos los cortes
</Link>
```

- [ ] **Step 2: Ajustar imports**

Agregar `import BotonAgregarPedido from "@/components/pedido/BotonAgregarPedido";`. Quitar `waLink, mensajeConsultaProducto` de `@/lib/whatsapp` y `WA_BASE` de `@/lib/site` si quedan sin uso (dejar `SITE_NAME` si se usa en metadata). Eliminar la línea `const waUrl = waLink(...)`.

- [ ] **Step 3: Verificar typecheck**

Run: `npx tsc --noEmit`
Expected: EXIT 0 (sin imports sin usar).

- [ ] **Step 4: Verificación manual**

En `/producto/[slug]`: el stepper respeta la unidad del producto (kg → ½; unidad → 1); "Agregar al pedido" abre el drawer con el item.

- [ ] **Step 5: Commit** — `git commit -am "feat(pedido): ficha de producto usa Agregar al pedido"`

---

### Task 7: Quick-add en `ProductoCard`

**Files:**
- Modify: `src/components/ProductoCard.tsx`

- [ ] **Step 1: Agregar el botón quick-add sobre la card**

Dentro del `<motion.div>` externo (fuera del `<Link>`), agregar en la esquina superior de la imagen un `BotonAgregarPedido variant="quick"`. Como el `<Link>` envuelve todo, el botón va posicionado `absolute` y ya frena la propagación internamente:

```tsx
import BotonAgregarPedido from "@/components/pedido/BotonAgregarPedido";
// ...
<div className="absolute right-2 top-2 z-10">
  <BotonAgregarPedido
    producto={{ id: p.id, nombre: p.nombre, slug: p.slug, imagen: p.imagen, unidad: p.unidad }}
    variant="quick"
  />
</div>
```

Colocarlo dentro del `<motion.div>` que ya es `relative` (o agregar `relative` al contenedor). Verificar que el `<Link>` siga cubriendo la card y el botón quede por encima (`z-10`).

- [ ] **Step 2: Verificar typecheck**

Run: `npx tsc --noEmit`
Expected: EXIT 0.

- [ ] **Step 3: Verificación manual**

En `/productos`: al tocar "+ Pedido" en una card se agrega el item (mínimo) y abre el drawer, sin navegar a la ficha.

- [ ] **Step 4: Commit** — `git commit -am "feat(pedido): quick-add en cards del catálogo"`

---

### Task 8: Ícono de carrito + badge en Navbar

**Files:**
- Modify: `src/components/Navbar.tsx` (bloque desktop ~71-90, bloque mobile ~93-117)

- [ ] **Step 1: Crear un sub-componente de botón de carrito**

Al inicio de `Navbar.tsx` (ya es client) o inline, un botón que usa el context:

```tsx
import { usePedido } from "@/components/pedido/PedidoProvider";
// dentro del componente Navbar:
const { total, abrir } = usePedido();
```

Y un elemento reutilizable (definir una vez, usar en desktop y mobile):

```tsx
const BotonPedido = (
  <button type="button" onClick={abrir} aria-label="Ver tu pedido"
    className="relative flex h-11 w-11 items-center justify-center text-cream/80 transition-colors hover:text-cream">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.6">
      <path d="M6 6h15l-1.5 9h-12z" /><circle cx="9" cy="20" r="1" /><circle cx="18" cy="20" r="1" /><path d="M6 6L5 3H2" />
    </svg>
    {total > 0 && (
      <span className="absolute -right-0.5 -top-0.5 flex h-4 min-w-4 items-center justify-center rounded-full bg-dorado px-1 text-[10px] font-bold text-dark">
        {total}
      </span>
    )}
  </button>
);
```

- [ ] **Step 2: Insertar en desktop y mobile**

- Desktop: dentro de `<div className="hidden items-center gap-6 md:flex lg:gap-8">` (~71-90), agregar `{BotonPedido}` (antes o después del botón "Panel").
- Mobile: dentro de `<div className="flex items-center gap-4 md:hidden">` (~93-117), agregar `{BotonPedido}` a la izquierda del hamburger.

- [ ] **Step 3: Verificar typecheck**

Run: `npx tsc --noEmit`
Expected: EXIT 0.

- [ ] **Step 4: Commit** — `git commit -am "feat(pedido): ícono de carrito con badge en Navbar"`

---

### Task 9: `PedidoDrawer` + checkout (WhatsApp por sucursal)

**Files:**
- Create: `src/components/pedido/PedidoDrawer.tsx`
- Modify: `src/components/pedido/PedidoProvider.tsx` (renderizar el drawer)

- [ ] **Step 1: Crear el drawer con las dos vistas (pedido / checkout)**

`src/components/pedido/PedidoDrawer.tsx`:

```tsx
"use client";

import { useState } from "react";
import { useForm } from "react-hook-form";
import { AnimatePresence, motion } from "motion/react";
import { usePedido } from "./PedidoProvider";
import { PASO, formatearCantidad, mensajePedido } from "@/lib/pedido";
import { waLink } from "@/lib/whatsapp";
import { WA_BASE } from "@/lib/site";

type FormValues = { nombre: string; sucursal_id: string; notas?: string };

export default function PedidoDrawer() {
  const { items, sucursales, abierto, cerrar, actualizar, quitar, vaciar } = usePedido();
  const [vista, setVista] = useState<"pedido" | "checkout">("pedido");
  const [enviado, setEnviado] = useState(false);
  const { register, handleSubmit, formState: { errors } } = useForm<FormValues>();

  const onSubmit = (v: FormValues) => {
    const suc = sucursales.find((s) => String(s.id) === v.sucursal_id);
    const mensaje = mensajePedido(items, {
      nombre: v.nombre.trim(),
      sucursalNombre: suc?.nombre,
      notas: v.notas?.trim() || undefined,
    });
    window.open(waLink(suc?.whatsapp ?? WA_BASE, mensaje), "_blank", "noopener,noreferrer");
    vaciar();
    setEnviado(true);
  };

  const cerrarTodo = () => { cerrar(); setVista("pedido"); setEnviado(false); };

  return (
    <AnimatePresence>
      {abierto && (
        <>
          <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            onClick={cerrarTodo} className="fixed inset-0 z-50 bg-dark/70 backdrop-blur-sm" />
          <motion.aside initial={{ x: "100%" }} animate={{ x: 0 }} exit={{ x: "100%" }}
            transition={{ type: "tween", duration: 0.28 }}
            className="fixed right-0 top-0 z-50 flex h-full w-full max-w-md flex-col bg-dark-soft shadow-2xl">
            <header className="flex items-center justify-between border-b border-dark-border px-5 py-4">
              <h2 className="font-heading text-lg font-bold text-cream">Tu pedido</h2>
              <button onClick={cerrarTodo} aria-label="Cerrar" className="h-9 w-9 text-cream/60 hover:text-cream">✕</button>
            </header>

            {enviado ? (
              <div className="flex flex-1 flex-col items-center justify-center gap-4 px-6 text-center">
                <p className="text-[10px] uppercase tracking-[0.3em] text-dorado/70">Pedido enviado</p>
                <p className="max-w-xs text-sm text-cream/60">Te abrimos WhatsApp con el detalle. La sucursal confirma disponibilidad.</p>
                <button onClick={cerrarTodo} className="mt-2 border border-dark-border px-6 py-2.5 text-[11px] uppercase tracking-wider text-cream/70 hover:text-cream">Cerrar</button>
              </div>
            ) : items.length === 0 ? (
              <div className="flex flex-1 items-center justify-center px-6 text-center text-sm text-cream/50">
                Todavía no agregaste cortes a tu pedido.
              </div>
            ) : vista === "pedido" ? (
              <>
                <div className="flex-1 overflow-y-auto px-5 py-4">
                  {items.map((it) => (
                    <div key={it.id} className="flex items-center gap-3 border-b border-dark-border py-3">
                      <div className="min-w-0 flex-1">
                        <p className="truncate text-sm text-cream">{it.nombre}</p>
                        <p className="text-[11px] text-warm">{formatearCantidad(it)}</p>
                      </div>
                      <div className="flex items-center border border-dark-border">
                        <button aria-label="Restar" onClick={() => actualizar(it.id, Math.round((it.cantidad - PASO[it.unidad]) * 1000) / 1000)} className="h-8 w-8 text-cream/70 hover:text-cream">−</button>
                        <button aria-label="Sumar" onClick={() => actualizar(it.id, Math.round((it.cantidad + PASO[it.unidad]) * 1000) / 1000)} className="h-8 w-8 text-cream/70 hover:text-cream">+</button>
                      </div>
                      <button aria-label="Quitar" onClick={() => quitar(it.id)} className="h-8 w-8 text-cream/40 hover:text-dorado">✕</button>
                    </div>
                  ))}
                </div>
                <footer className="border-t border-dark-border px-5 py-4">
                  <button onClick={() => setVista("checkout")} className="w-full bg-dorado px-6 py-3 text-[11px] font-semibold uppercase tracking-wider text-dark hover:bg-dorado-light">Continuar →</button>
                  <button onClick={vaciar} className="mt-2 w-full py-2 text-[11px] uppercase tracking-wider text-cream/40 hover:text-cream/70">Vaciar pedido</button>
                </footer>
              </>
            ) : (
              <form onSubmit={handleSubmit(onSubmit)} className="flex flex-1 flex-col gap-4 overflow-y-auto p-5">
                <div>
                  <label className="mb-1.5 block text-[10px] uppercase tracking-[0.18em] text-cream/45">Nombre</label>
                  <input {...register("nombre", { required: "Ingresá tu nombre" })} className="w-full border border-dark-border bg-dark px-3 py-2.5 text-sm text-cream outline-none focus:border-dorado/50" placeholder="Juan Pérez" />
                  {errors.nombre && <p className="mt-1 text-[10px] text-red-400">{errors.nombre.message}</p>}
                </div>
                <div>
                  <label className="mb-1.5 block text-[10px] uppercase tracking-[0.18em] text-cream/45">Sucursal de retiro</label>
                  <select {...register("sucursal_id", { required: "Elegí una sucursal" })} className="w-full cursor-pointer border border-dark-border bg-dark px-3 py-2.5 text-sm text-cream outline-none focus:border-dorado/50" defaultValue="">
                    <option value="">Seleccionar sucursal</option>
                    {sucursales.map((s) => <option key={s.id} value={s.id}>{s.nombre}</option>)}
                  </select>
                  {errors.sucursal_id && <p className="mt-1 text-[10px] text-red-400">{errors.sucursal_id.message}</p>}
                </div>
                <div>
                  <label className="mb-1.5 block text-[10px] uppercase tracking-[0.18em] text-cream/45">Notas (opcional)</label>
                  <textarea {...register("notas")} rows={2} className="w-full resize-none border border-dark-border bg-dark px-3 py-2.5 text-sm text-cream outline-none focus:border-dorado/50" placeholder="Cortar fino, sin grasa, etc." />
                </div>
                <div className="mt-auto flex flex-col gap-2">
                  <button type="submit" className="flex items-center justify-center gap-2 bg-[#25D366] px-6 py-3.5 text-xs font-semibold uppercase tracking-wider text-white hover:brightness-110">Consultar por WhatsApp →</button>
                  <button type="button" onClick={() => setVista("pedido")} className="py-2 text-[11px] uppercase tracking-wider text-cream/40 hover:text-cream/70">← Volver al pedido</button>
                </div>
              </form>
            )}
          </motion.aside>
        </>
      )}
    </AnimatePresence>
  );
}
```

- [ ] **Step 2: Renderizar el drawer en el provider**

En `PedidoProvider.tsx`, importar `PedidoDrawer` y renderizarlo junto a children:

```tsx
import PedidoDrawer from "./PedidoDrawer";
// ...
return (
  <PedidoCtx.Provider value={value}>
    {children}
    <PedidoDrawer />
  </PedidoCtx.Provider>
);
```

- [ ] **Step 3: Verificar typecheck**

Run: `npx tsc --noEmit`
Expected: EXIT 0.

- [ ] **Step 4: Verificación manual E2E**

Agregar cortes (ficha + quick-add), abrir drawer, editar cantidades, ir a checkout, elegir sucursal, confirmar → se abre WhatsApp con el mensaje formateado al número de la sucursal, el pedido se vacía y aparece la pantalla de éxito.

- [ ] **Step 5: Commit** — `git add -A && git commit -m "feat(pedido): drawer con lista + checkout que abre WhatsApp por sucursal"`

---

### Task 10: Verificación final

- [ ] **Step 1: Typecheck** — Run: `npx tsc --noEmit` — Expected: EXIT 0.
- [ ] **Step 2: Tests** — Run: `npx vitest run` — Expected: los tests de `pedido` pasan; sin regresiones nuevas (el fallo preexistente de `getProductosAdmin` por datos locales no cuenta).
- [ ] **Step 3: Build** — Run: `npm run build` — Expected: compila sin error (opcional si el entorno de build no alcanza la DB; si falla por DB, basta tsc+tests).
- [ ] **Step 4: Revisión manual responsive** del drawer y botones en 375px / 768px / 1024px.
- [ ] **Step 5: Commit final / push** según indique el dueño.

---

## Self-review (cobertura vs spec)

- Sin precios → lógica y mensaje sin precio/total ✓ (Task 3).
- Solo WhatsApp, sin persistencia → sin tabla pedidos; el checkout hace `window.open(wa.me)` ✓ (Task 9).
- Cantidad por kg/unidad → campo `unidad` + `PASO`/`MINIMO` + stepper adaptado + formato ✓ (Tasks 1, 3, 5).
- Terminología "pedido" ✓. "Agregar al pedido" reemplaza "Consultar" en ficha ✓ (Task 6). Quick-add mínimo en cards ✓ (Task 7). FAB WhatsApp global se mantiene ✓ (Task 4 no lo quita).
- WhatsApp por sucursal (`sucursal.whatsapp` con fallback `WA_BASE`) ✓ (Task 9).
- Sin teléfono del cliente ✓ (Task 9, form solo nombre/sucursal/notas).
- ABM: select unidad ✓ (Task 2). Migración ✓ (Task 1).
- Tests de la lógica pura ✓ (Task 3).
