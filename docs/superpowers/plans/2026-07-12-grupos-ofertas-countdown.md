# Grupos de ofertas con countdown Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Agrupar las ofertas por período; cada grupo tiene su vigencia y su countdown en vivo; la landing muestra una sub-sección por grupo vigente (título + countdown + carrusel).

**Architecture:** Tabla `grupos_oferta` (nombre + vigencia + orden). `ofertas.grupo_id` FK. La vigencia la manda el grupo (los campos de vigencia por-oferta quedan sin uso). Público: Server Component consulta grupos vigentes con sus ofertas; un client component por grupo (`GrupoOfertas`) muestra el countdown en vivo y se oculta al llegar a 0. Admin: CRUD de grupos + el form de oferta elige grupo en vez de fecha.

**Tech Stack:** Next 16.2, Drizzle, React client components, Tailwind. Sin migración de datos (las ofertas de prueba sin grupo se descartan).

**Spec:** `docs/superpowers/specs/2026-07-12-grupos-ofertas-countdown-design.md`
**Repo:** `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web`. DB dev :5433, admin `admin@cdmc.test`/`CarnesStaging2026`.

---

### Task 1: Schema — `grupos_oferta` + `ofertas.grupo_id`

**Files:** Modify `src/db/schema.ts`; migración drizzle.

- [ ] **Step 1: Tabla + FK**

En `src/db/schema.ts`, agregar (antes o después de `ofertas`):
```ts
export const gruposOferta = pgTable("grupos_oferta", {
  id: serial("id").primaryKey(),
  nombre: text("nombre").notNull(),
  vigenteDesde: timestamp("vigente_desde"),
  vigenteHasta: timestamp("vigente_hasta").notNull(),
  orden: integer("orden").notNull().default(0),
  activo: boolean("activo").notNull().default(true),
  createdAt: timestamp("created_at").notNull().defaultNow(),
});
```
En la tabla `ofertas`, agregar la columna:
```ts
  grupoId: integer("grupo_id").references(() => gruposOferta.id),
```

- [ ] **Step 2: Generar + aplicar migración (local)**

Run: `npx drizzle-kit generate && npx drizzle-kit migrate`
Verificar: `docker compose exec db psql -U cdmc -d cdmc -c '\d grupos_oferta'` y `\d ofertas` (columna `grupo_id`). Commit (incluye el archivo de migración).
```bash
git add -A && git commit -m "feat(db): grupos_oferta + ofertas.grupo_id"
```

### Task 2: Lib de countdown (TDD)

**Files:** Create `src/lib/countdown.ts`; Test `src/lib/__tests__/countdown.test.ts`.

- [ ] **Step 1: Tests (fallan)**

`src/lib/__tests__/countdown.test.ts`:
```ts
import { describe, it, expect } from "vitest";
import { grupoVigente, formatearRestante } from "@/lib/countdown";

describe("grupoVigente", () => {
  const base = { activo: true, vigenteDesde: null as Date | null, vigenteHasta: new Date("2026-07-20") };
  const ahora = new Date("2026-07-12T12:00:00");
  it("vigente entre fechas", () => expect(grupoVigente(base, ahora)).toBe(true));
  it("no vigente si inactivo", () => expect(grupoVigente({ ...base, activo: false }, ahora)).toBe(false));
  it("no vigente si venció", () => expect(grupoVigente({ ...base, vigenteHasta: new Date("2026-07-11") }, ahora)).toBe(false));
  it("no vigente antes del inicio", () => expect(grupoVigente({ ...base, vigenteDesde: new Date("2026-07-15") }, ahora)).toBe(false));
});

describe("formatearRestante", () => {
  it(">1 día → Nd Hh Mm", () => expect(formatearRestante((2 * 86400 + 6 * 3600 + 32 * 60) * 1000)).toBe("2d 06h 32m"));
  it("<1 día → hh:mm:ss", () => expect(formatearRestante((6 * 3600 + 32 * 60 + 10) * 1000)).toBe("06:32:10"));
  it("0 o negativo → 0", () => { expect(formatearRestante(0)).toBe("0"); expect(formatearRestante(-500)).toBe("0"); });
});
```

- [ ] **Step 2: Correr (falla)** — `npm test -- countdown` → FAIL (módulo no existe).

- [ ] **Step 3: Implementar `src/lib/countdown.ts`**
```ts
export interface GrupoVigencia { activo: boolean; vigenteDesde: Date | null; vigenteHasta: Date; }

export function grupoVigente(g: GrupoVigencia, ahora: Date = new Date()): boolean {
  if (!g.activo) return false;
  if (g.vigenteDesde && ahora < g.vigenteDesde) return false;
  return ahora <= g.vigenteHasta;
}

export function formatearRestante(ms: number): string {
  if (ms <= 0) return "0";
  const s = Math.floor(ms / 1000);
  const d = Math.floor(s / 86400);
  const h = Math.floor((s % 86400) / 3600);
  const m = Math.floor((s % 3600) / 60);
  const sec = s % 60;
  const p = (n: number) => String(n).padStart(2, "0");
  return d >= 1 ? `${d}d ${p(h)}h ${p(m)}m` : `${p(h)}:${p(m)}:${p(sec)}`;
}
```

- [ ] **Step 4: Correr (pasa) + commit**
Run: `npm test -- countdown` → PASS.
```bash
git add -A && git commit -m "feat(lib): countdown (grupoVigente + formatearRestante) con tests"
```

### Task 3: Queries de grupos

**Files:** Modify `src/db/queries.ts`; Test `src/db/__tests__/queries.test.ts` (agregar casos).

- [ ] **Step 1: Test (falla)**

Agregar a `queries.test.ts`:
```ts
import { getGruposVigentesConOfertas, getGruposActivos } from "@/db/queries";
describe("grupos de ofertas", () => {
  it("getGruposVigentesConOfertas devuelve un array (sin datos: vacío)", async () => {
    const r = await getGruposVigentesConOfertas();
    expect(Array.isArray(r)).toBe(true);
  });
  it("getGruposActivos devuelve un array", async () => {
    expect(Array.isArray(await getGruposActivos())).toBe(true);
  });
});
```

- [ ] **Step 2: Correr (falla)** — `npm test -- queries`.

- [ ] **Step 3: Implementar en `src/db/queries.ts`**

Agregar `gruposOferta` al import de `./schema`. Agregar:
```ts
export async function getGruposVigentesConOfertas() {
  const ahora = new Date();
  const grupos = await db.select().from(gruposOferta)
    .where(and(eq(gruposOferta.activo, true), gte(gruposOferta.vigenteHasta, ahora),
      or(isNull(gruposOferta.vigenteDesde), lte(gruposOferta.vigenteDesde, ahora))))
    .orderBy(asc(gruposOferta.orden), asc(gruposOferta.id));
  const out: { grupo: typeof grupos[number]; ofertas: (typeof ofertas.$inferSelect)[] }[] = [];
  for (const g of grupos) {
    const items = await db.select().from(ofertas)
      .where(and(eq(ofertas.grupoId, g.id), eq(ofertas.activa, true)))
      .orderBy(desc(ofertas.destacada), asc(ofertas.orden));
    if (items.length) out.push({ grupo: g, ofertas: items });
  }
  return out;
}

export async function getGruposActivos() {
  return db.select().from(gruposOferta).where(eq(gruposOferta.activo, true))
    .orderBy(asc(gruposOferta.orden), asc(gruposOferta.id));
}

export async function getAllGrupos() {
  return db.select().from(gruposOferta).orderBy(asc(gruposOferta.orden), desc(gruposOferta.createdAt));
}

export async function getGrupoById(id: number) {
  const r = await db.select().from(gruposOferta).where(eq(gruposOferta.id, id)).limit(1);
  return r[0];
}
```

- [ ] **Step 4: Correr (pasa) + commit**
```bash
git add -A && git commit -m "feat(db): queries de grupos de ofertas"
```

### Task 4: Landing — sub-sección por grupo con countdown

**Files:** Create `src/components/GrupoOfertas.tsx` (client); Rewrite `src/components/Ofertas.tsx` (server).

- [ ] **Step 1: `GrupoOfertas.tsx` (client, countdown + auto-hide)**
```tsx
'use client'
import { useEffect, useState } from 'react'
import { formatearRestante } from '@/lib/countdown'
import type { ofertas } from '@/db/schema'
import OfertasCarousel from './OfertasCarousel'

type Oferta = typeof ofertas.$inferSelect

export default function GrupoOfertas({
  nombre, vigenteHasta, items,
}: { nombre: string; vigenteHasta: string; items: Oferta[] }) {
  const end = new Date(vigenteHasta).getTime()
  const [ms, setMs] = useState<number | null>(null)
  useEffect(() => {
    const tick = () => setMs(end - Date.now())
    tick()
    const id = setInterval(tick, 1000)
    return () => clearInterval(id)
  }, [end])

  if (ms !== null && ms <= 0) return null // vencido → ocultar el grupo entero

  return (
    <div className="mb-8 last:mb-0">
      <div className="mb-3 flex items-end justify-between gap-4">
        <h3 className="font-heading text-lg font-bold text-cream sm:text-xl">{nombre}</h3>
        <span className="shrink-0 rounded-sm border border-dorado/30 bg-dorado/10 px-2.5 py-1 text-[11px] font-semibold tabular-nums text-dorado">
          ⏱ {ms === null ? '…' : `termina en ${formatearRestante(ms)}`}
        </span>
      </div>
      <OfertasCarousel ofertas={items} settings={{ autoplay: false }} />
    </div>
  )
}
```

- [ ] **Step 2: Rewrite `Ofertas.tsx` (server, mapea grupos)**
```tsx
import { getGruposVigentesConOfertas, getSiteSettings } from '@/db/queries'
import GrupoOfertas from './GrupoOfertas'

export default async function Ofertas() {
  const grupos = await getGruposVigentesConOfertas()
  if (grupos.length === 0) return null

  const settings = await getSiteSettings()
  const s = (settings['ofertas'] ?? {}) as { titulo?: unknown }
  const titulo = typeof s.titulo === 'string' && s.titulo.trim() ? s.titulo : 'Ofertas'

  return (
    <section id="ofertas" className="bg-dark-soft py-6 sm:py-8">
      <div className="mx-auto max-w-7xl px-6 lg:px-8">
        <div className="mb-5">
          <span className="text-[9px] font-medium uppercase tracking-[0.38em] text-dorado/70">Promociones</span>
          <h2 className="mt-1 font-heading text-xl font-bold text-cream sm:text-2xl">{titulo}</h2>
        </div>
        {grupos.map(({ grupo, ofertas: items }) => (
          <GrupoOfertas
            key={grupo.id}
            nombre={grupo.nombre}
            vigenteHasta={grupo.vigenteHasta.toISOString()}
            items={items}
          />
        ))}
      </div>
    </section>
  )
}
```
(El `OfertasCarousel` no cambia. `getSiteSettings` sigue dando el título general de la sección.)

- [ ] **Step 3: Build + commit**
Run: `npm run build && npx tsc --noEmit`.
```bash
git add -A && git commit -m "feat(home): ofertas por grupo con countdown en vivo (sub-sección por grupo)"
```

### Task 5: Admin — CRUD de grupos

**Files:** Create `src/app/admin/ofertas/grupos/actions.ts`, `grupos/page.tsx`, `grupos/[id]/editar/page.tsx`. Modify `src/app/admin/ofertas/page.tsx` (link a Grupos).

- [ ] **Step 1: Actions**

`src/app/admin/ofertas/grupos/actions.ts`:
```ts
"use server";
import { db } from "@/db";
import { gruposOferta, ofertas } from "@/db/schema";
import { eq } from "drizzle-orm";
import { requireAdmin } from "@/lib/auth-guard";
import { uploadsDir } from "@/lib/uploads";
import { promises as fs } from "node:fs";
import path from "node:path";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

function parseFecha(v: FormDataEntryValue | null): Date | null {
  const s = (v as string) || "";
  return s ? new Date(s) : null;
}

export async function crearGrupo(formData: FormData) {
  await requireAdmin();
  const hasta = parseFecha(formData.get("vigenteHasta"));
  if (!hasta) throw new Error("Falta la fecha de fin");
  await db.insert(gruposOferta).values({
    nombre: (formData.get("nombre") as string) || "Grupo",
    vigenteDesde: parseFecha(formData.get("vigenteDesde")),
    vigenteHasta: hasta,
    orden: Number(formData.get("orden") || 0),
    activo: formData.get("activo") !== "off",
  });
  revalidatePath("/admin/ofertas/grupos"); revalidatePath("/");
  redirect("/admin/ofertas/grupos");
}

export async function actualizarGrupo(id: number, formData: FormData) {
  await requireAdmin();
  const hasta = parseFecha(formData.get("vigenteHasta"));
  if (!hasta) throw new Error("Falta la fecha de fin");
  await db.update(gruposOferta).set({
    nombre: (formData.get("nombre") as string) || "Grupo",
    vigenteDesde: parseFecha(formData.get("vigenteDesde")),
    vigenteHasta: hasta,
    orden: Number(formData.get("orden") || 0),
    activo: formData.get("activo") !== "off",
  }).where(eq(gruposOferta.id, id));
  revalidatePath("/admin/ofertas/grupos"); revalidatePath("/");
  redirect("/admin/ofertas/grupos");
}

export async function borrarGrupo(id: number) {
  await requireAdmin();
  // borrar archivos de las ofertas del grupo, luego las ofertas, luego el grupo
  const items = await db.select().from(ofertas).where(eq(ofertas.grupoId, id));
  for (const o of items) {
    for (const url of [o.imagen, o.poster]) {
      if (!url) continue;
      try { await fs.rm(path.join(uploadsDir(), path.basename(new URL(url, "http://x").pathname)), { force: true }); } catch {}
    }
  }
  await db.delete(ofertas).where(eq(ofertas.grupoId, id));
  await db.delete(gruposOferta).where(eq(gruposOferta.id, id));
  revalidatePath("/admin/ofertas/grupos"); revalidatePath("/admin/ofertas"); revalidatePath("/");
}
```

- [ ] **Step 2: Página de listado + form de alta**

`src/app/admin/ofertas/grupos/page.tsx` (server, `requireAdmin()`): usa `getAllGrupos()` (import de `@/db/queries`) y para cada grupo muestra nombre, estado (vigente/vencido según `vigenteHasta` vs `Date.now()`), orden, y links Editar / botón Borrar (form con `borrarGrupo.bind(null, g.id)` + `confirm` no es posible server-side → usar un client component chico de botón borrar con `window.confirm`). Incluir un **form de alta** (`action={crearGrupo}`): nombre, `vigenteDesde` (date/datetime-local opcional), `vigenteHasta` (datetime-local requerido), orden, checkbox activo. Botón "Crear grupo".

- [ ] **Step 3: Página de edición**

`src/app/admin/ofertas/grupos/[id]/editar/page.tsx` (server, `requireAdmin()`, `getGrupoById`, `notFound()` si no existe): form `action={actualizarGrupo.bind(null, g.id)}` precargado (fechas a formato `datetime-local` con `.toISOString().slice(0,16)`).

- [ ] **Step 4: Link a Grupos desde el admin de ofertas**

En `src/app/admin/ofertas/page.tsx`, agregar un link/botón visible "Grupos" → `/admin/ofertas/grupos` (junto a "+ Nueva oferta").

- [ ] **Step 5: Build + commit**
Run: `npm run build && npx tsc --noEmit`.
```bash
git add -A && git commit -m "feat(admin): CRUD de grupos de ofertas (con borrado en cascada de placas)"
```

### Task 6: Admin — el form de oferta elige grupo (en vez de fecha)

**Files:** Modify `src/app/admin/ofertas/actions.ts`, `nueva/page.tsx`, `[id]/editar/page.tsx`.

- [ ] **Step 1: Actions usan `grupoId`**

En `crearOferta` y `actualizarOferta` (`src/app/admin/ofertas/actions.ts`): **quitar** el manejo de `vigenteDesde`/`vigenteHasta`; **leer** `grupoId = Number(formData.get("grupoId"))` y guardarlo en el insert/update (`grupoId`). En `crearOferta`, validar que `grupoId` sea un número válido (si no, `throw new Error("Elegí un grupo")`). El resto (media, destacada, orden, crop) queda igual.

- [ ] **Step 2: `nueva/page.tsx` con selector de grupo**

En `src/app/admin/ofertas/nueva/page.tsx` (server): `const grupos = await getGruposActivos()`. Si `grupos.length === 0`, mostrar un mensaje "Primero creá un grupo" con link a `/admin/ofertas/grupos`. Si hay, **reemplazar los inputs de fecha** por:
```tsx
<label className="...">Grupo</label>
<select name="grupoId" required className="...">
  {grupos.map((g) => <option key={g.id} value={g.id}>{g.nombre}</option>)}
</select>
```
Mantener el resto del form (MediaInput, título, destacada, orden, submit).

- [ ] **Step 3: `[id]/editar/page.tsx` con selector de grupo**

Igual que el alta pero el `<select name="grupoId">` con `defaultValue={String(oferta.grupoId ?? "")}`. Quitar los inputs de fecha. `getGruposActivos()` para las opciones. Mantener el cuadro único de media (con "Ajustar encuadre") y demás campos.

- [ ] **Step 4: Build + commit**
Run: `npm run build && npx tsc --noEmit && npm test`.
```bash
git add -A && git commit -m "feat(admin): oferta elige grupo (reemplaza vigencia por-oferta)"
```

### Task 7: Deploy a staging + verificación (coordinador)

- [ ] **Step 1: Push + migración en staging (túnel) + limpiar ofertas viejas**

`git push`. Migración por túnel SSH a `cdmc-db` (`drizzle-kit migrate`) ANTES del redeploy. Limpiar las ofertas de prueba sin grupo: `delete from ofertas;` (y sus archivos de `/uploads`) para arrancar limpio.

- [ ] **Step 2: Redeploy cuidando n8n**
```bash
ssh ... 'cd /opt/cdmc-src && git pull && docker compose -f docker-compose.prod.yml up -d --build'
```

- [ ] **Step 3: Verificar**
- Admin: crear 2 grupos con vencimientos distintos (uno < 1 día, otro > 1 día) + subir 1-2 placas a cada uno.
- Home: aparecen 2 sub-secciones, cada una con su countdown (una en `hh:mm:ss`, otra en `Nd Hh Mm`), placas correctas.
- Poner un grupo con `vigente_hasta` en el pasado → su sub-sección no aparece. n8n intacto.

---

## Criterio de cierre
- [x] `grupos_oferta` + `ofertas.grupo_id` migrados (0003) + `vigente_hasta` nullable (0004)
- [x] Landing: una sub-sección por grupo vigente, con countdown en vivo (formato adaptativo) que oculta el grupo al llegar a 0
- [x] Admin: CRUD de grupos (borrado en cascada de placas) + el form de oferta elige grupo
- [x] `npm test` verde (34)
- [x] n8n intacto

**COMPLETO (2026-07-12).** Vivo en cdmc.sbflows.com con datos de demo (2 grupos + 4 placas). Bug propio del plan corregido en ejecución: checkbox `activo` (`formData.has`); y `ofertas.vigente_hasta` pasó a nullable (la vigencia la manda el grupo).
