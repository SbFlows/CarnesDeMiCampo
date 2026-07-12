# Fase 3A — Admin (base + upload + Ofertas) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Panel admin en `/admin` con login (better-auth), pipeline de subida de imágenes (sharp → WebP ≤200 KB, máx 1080px) servidas desde el volumen, y el ABM completo de **Ofertas** (carrusel 9:16): alta con drag&drop de imagen + vigencia + destacada, reordenar con preview, y settings de apariencia.

**Architecture:** El admin vive bajo `/admin` con un layout que verifica la sesión de better-auth server-side y redirige a `/admin/login` si no hay. Las mutaciones son **Server Actions** (Next 16) que re-chequean auth. Las imágenes se procesan con sharp en el server, se guardan en el dir de uploads (volumen `/app/uploads`) y se sirven por un Route Handler `/uploads/[...path]`. Como las páginas públicas son `force-dynamic`, los cambios del admin aparecen de inmediato (sin revalidación).

**Tech Stack:** Next.js 16.2 (Server Actions), better-auth 1.6 (ya instalado), sharp 0.35, Drizzle, Tailwind v4.

**Spec:** `docs/superpowers/specs/2026-07-10-rediseno-cdmc-design.md` §5-§6 (panel + ofertas)
**Repo:** `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web` (branch `main`). Prototipo (referencia admin, SOLO LECTURA): `/home/karim/Documentos/Sardi/liniersWebs/CarnesDeMiCampo` (`src/pages/AdminLoginPage.tsx`, `AdminPage.tsx`, `AdminProductoForm.tsx`, `src/components/admin/`, `src/hooks/useAuth.ts`).
**Prerequisito:** Fase 2 completa. `better-auth` configurado en `src/lib/auth.ts`, admin seed `admin@cdmc.test`. DB dev local en :5433.

**Convenciones:** Server Actions en archivos `"use server"`; cada action re-verifica sesión; pages/actions que tocan DB no se prerenderizan (dynamic). Sin exponer datos sensibles. Uploads con nombre `crypto.randomUUID()`.

---

### Task 1: Guard de auth + shell del admin + login/logout

**Files:**
- Create: `src/lib/auth-guard.ts`, `src/app/admin/layout.tsx`, `src/app/admin/login/page.tsx`, `src/app/admin/page.tsx`, `src/lib/auth-client.ts`
- Test: `src/lib/__tests__/auth-guard.test.ts`

- [ ] **Step 1: Cliente de better-auth (browser)**

`src/lib/auth-client.ts`:
```ts
import { createAuthClient } from "better-auth/react";
export const authClient = createAuthClient();
export const { signIn, signOut, useSession } = authClient;
```

- [ ] **Step 2: Helper server para exigir sesión**

`src/lib/auth-guard.ts`:
```ts
import { headers } from "next/headers";
import { redirect } from "next/navigation";
import { auth } from "./auth";

export async function getSessionOrNull() {
  return auth.api.getSession({ headers: await headers() });
}

export async function requireAdmin() {
  const session = await getSessionOrNull();
  if (!session) redirect("/admin/login");
  return session;
}
```

- [ ] **Step 3: Layout protegido**

`src/app/admin/layout.tsx` (Server Component):
```tsx
import { getSessionOrNull } from "@/lib/auth-guard";
import { redirect } from "next/navigation";
import Link from "next/link";

export const dynamic = "force-dynamic";

export default async function AdminLayout({ children }: { children: React.ReactNode }) {
  return <div className="min-h-screen bg-dark text-cream">{children}</div>;
}
```
(La verificación real de sesión se hace en cada page del admin con `requireAdmin()`, salvo `/admin/login`. El layout solo da el shell.)

- [ ] **Step 4: Página de login**

`src/app/admin/login/page.tsx` (`'use client'`): form email+password que llama `signIn.email({ email, password })` de `@/lib/auth-client`; on success `router.push("/admin")`; muestra error si falla. Portar estética de `../CarnesDeMiCampo/src/pages/AdminLoginPage.tsx`.

- [ ] **Step 5: Dashboard admin (home del panel)**

`src/app/admin/page.tsx` (Server Component): `await requireAdmin()`, luego un menú con tarjetas/links a: Ofertas (`/admin/ofertas`), Productos (`/admin/productos`), Sucursales (`/admin/sucursales`), Nosotros (`/admin/nosotros`), y un botón de logout (client component chico que llama `signOut()` y redirige a `/admin/login`). Filosofía "carnicero apurado": grande, claro, pocos botones.

- [ ] **Step 6: Test del guard (comportamiento)**

`src/lib/__tests__/auth-guard.test.ts`: test unitario simple que verifique que `requireAdmin` llama `redirect` cuando no hay sesión (mock de `auth.api.getSession` → null y de `next/navigation.redirect`). Si el mock resulta complejo, un test mínimo que confirme que el módulo exporta `requireAdmin`/`getSessionOrNull` es aceptable.

- [ ] **Step 7: Verificación manual + build + commit**

Run: `npm run dev`, y con curl confirmar:
```bash
curl -sI localhost:3000/admin | grep -i location   # redirect a /admin/login sin sesión
```
Expected: redirect a login. Login con `admin@cdmc.test` / `CarnesStaging2026` (crear ese admin en local si no está: `DATABASE_URL=...5433 SEED_ADMINS=admin@cdmc.test:CarnesStaging2026 npm run seed:admins`) → entra a `/admin`.
Run: `npm run build && npx tsc --noEmit`.
```bash
git add -A && git commit -m "feat(admin): guard de sesión + shell + login/logout + dashboard"
```

### Task 2: Pipeline de imágenes (sharp) + serving

**Files:**
- Create: `src/lib/uploads.ts`, `src/app/uploads/[...path]/route.ts`
- Modify: `package.json` (sharp), `Dockerfile` (asegurar sharp en runner), `docker-compose.prod.yml` (UPLOADS_DIR), `.env.example`
- Test: `src/lib/__tests__/uploads.test.ts`

- [ ] **Step 1: Instalar sharp**

Run: `npm i sharp@^0.35.3`

- [ ] **Step 2: Test del procesamiento (falla primero)**

`src/lib/__tests__/uploads.test.ts`:
```ts
import { describe, it, expect } from "vitest";
import { procesarImagen } from "@/lib/uploads";
import sharp from "sharp";

describe("procesarImagen", () => {
  it("redimensiona a máx 1080px, WebP, <200KB", async () => {
    // imagen sintética grande
    const big = await sharp({ create: { width: 3000, height: 5333, channels: 3, background: "#8B0000" } }).jpeg().toBuffer();
    const out = await procesarImagen(big);
    const meta = await sharp(out).metadata();
    expect(meta.format).toBe("webp");
    expect(Math.max(meta.width!, meta.height!)).toBeLessThanOrEqual(1080);
    expect(out.length).toBeLessThan(200 * 1024);
  });
});
```

- [ ] **Step 3: Correr (falla)**

Run: `npm test -- uploads`
Expected: FAIL — `@/lib/uploads` no existe.

- [ ] **Step 4: Implementar `src/lib/uploads.ts`**

```ts
import sharp from "sharp";
import { promises as fs } from "node:fs";
import path from "node:path";
import { randomUUID } from "node:crypto";

const MAX = 1080;
const LIMIT = 200 * 1024;

export function uploadsDir() {
  return process.env.UPLOADS_DIR ?? path.join(process.cwd(), "uploads");
}

export async function procesarImagen(input: Buffer): Promise<Buffer> {
  const base = sharp(input).rotate().resize({ width: MAX, height: MAX, fit: "inside", withoutEnlargement: true });
  for (const q of [80, 70, 60, 50, 40]) {
    const out = await base.clone().webp({ quality: q }).toBuffer();
    if (out.length <= LIMIT) return out;
  }
  return base.clone().webp({ quality: 35 }).toBuffer();
}

export async function guardarImagen(input: Buffer): Promise<string> {
  const dir = uploadsDir();
  await fs.mkdir(dir, { recursive: true });
  const name = `${randomUUID()}.webp`;
  const out = await procesarImagen(input);
  await fs.writeFile(path.join(dir, name), out);
  return `/uploads/${name}`;
}
```

- [ ] **Step 5: Route handler para servir uploads**

`src/app/uploads/[...path]/route.ts`:
```ts
import { promises as fs } from "node:fs";
import path from "node:path";
import { uploadsDir } from "@/lib/uploads";

export const dynamic = "force-dynamic";

export async function GET(_req: Request, { params }: { params: Promise<{ path: string[] }> }) {
  const { path: parts } = await params;
  const safe = parts.filter((p) => p !== ".." && !p.includes("/"));
  const file = path.join(uploadsDir(), ...safe);
  try {
    const buf = await fs.readFile(file);
    const ext = path.extname(file).toLowerCase();
    const type = ext === ".webp" ? "image/webp" : ext === ".jpg" || ext === ".jpeg" ? "image/jpeg" : "application/octet-stream";
    return new Response(new Uint8Array(buf), { headers: { "Content-Type": type, "Cache-Control": "public, max-age=31536000, immutable" } });
  } catch {
    return new Response("Not found", { status: 404 });
  }
}
```

- [ ] **Step 6: Correr test (pasa)**

Run: `npm test -- uploads`
Expected: PASS.

- [ ] **Step 7: Config de entorno (UPLOADS_DIR) + Dockerfile**

- `.env.example`: agregar `UPLOADS_DIR=` (vacío = ./uploads local).
- `docker-compose.prod.yml`: en `cdmc-app.environment` agregar `UPLOADS_DIR: /app/uploads` (el volumen ya está montado ahí).
- `Dockerfile`: confirmar que `sharp` queda en `node_modules` del runner. Con `output: standalone`, el trace incluye sharp si es dependency. Verificar que el runner sea glibc (`node:22-slim`, ya lo es). Si el standalone no copiara el binario nativo de sharp, agregar en el stage runner: `COPY --from=builder /app/node_modules/sharp ./node_modules/sharp` (solo si hace falta — probar primero sin esto).

- [ ] **Step 8: Build + commit**

Run: `npm run build && npx tsc --noEmit`
```bash
git add -A && git commit -m "feat(uploads): pipeline sharp (WebP<=200KB, 1080px) + route de serving + config"
```

### Task 3: ABM de Ofertas (server actions + UI)

**Files:**
- Create: `src/app/admin/ofertas/actions.ts` (`"use server"`), `src/app/admin/ofertas/page.tsx`, `src/app/admin/ofertas/OfertasAdmin.tsx` (client), `src/app/admin/ofertas/nueva/page.tsx`
- Modify: `src/db/queries.ts` (agregar `getAllOfertas` para admin — incluye no vigentes)

- [ ] **Step 1: Query admin de ofertas**

Agregar a `src/db/queries.ts`:
```ts
export async function getAllOfertas() {
  return db.select().from(ofertas).orderBy(desc(ofertas.destacada), asc(ofertas.orden), desc(ofertas.createdAt));
}
```

- [ ] **Step 2: Server Actions**

`src/app/admin/ofertas/actions.ts`:
```ts
"use server";
import { db } from "@/db";
import { ofertas } from "@/db/schema";
import { eq } from "drizzle-orm";
import { requireAdmin } from "@/lib/auth-guard";
import { guardarImagen } from "@/lib/uploads";
import { revalidatePath } from "next/cache";

export async function crearOferta(formData: FormData) {
  await requireAdmin();
  const file = formData.get("imagen") as File | null;
  if (!file || file.size === 0) throw new Error("Falta la imagen");
  const imagen = await guardarImagen(Buffer.from(await file.arrayBuffer()));
  const titulo = (formData.get("titulo") as string) || null;
  const vigenteHasta = new Date(formData.get("vigenteHasta") as string);
  const vd = formData.get("vigenteDesde") as string;
  const vigenteDesde = vd ? new Date(vd) : null;
  const destacada = formData.get("destacada") === "on";
  await db.insert(ofertas).values({ imagen, titulo, vigenteHasta, vigenteDesde, destacada });
  revalidatePath("/admin/ofertas");
  revalidatePath("/");
}

export async function borrarOferta(id: number) {
  await requireAdmin();
  await db.delete(ofertas).where(eq(ofertas.id, id));
  revalidatePath("/admin/ofertas");
  revalidatePath("/");
}

export async function toggleDestacada(id: number, valor: boolean) {
  await requireAdmin();
  await db.update(ofertas).set({ destacada: valor }).where(eq(ofertas.id, id));
  revalidatePath("/admin/ofertas");
  revalidatePath("/");
}

export async function reordenarOfertas(ids: number[]) {
  await requireAdmin();
  await Promise.all(ids.map((id, i) => db.update(ofertas).set({ orden: i }).where(eq(ofertas.id, id))));
  revalidatePath("/admin/ofertas");
  revalidatePath("/");
}
```

- [ ] **Step 3: Página de alta (form con drag&drop + vigencia default +7d)**

`src/app/admin/ofertas/nueva/page.tsx` — server component con `await requireAdmin()` que renderiza un form (`action={crearOferta}`) con: input file (drag&drop, preview client de la imagen 9:16 antes de subir), título opcional, `vigenteDesde` opcional, `vigenteHasta` (default hoy+7 días, input date), checkbox destacada, botón "Publicar oferta". El drag&drop + preview es un client component chico. Vigencia default se calcula server-side (pasar `defaultHasta` como prop).

- [ ] **Step 4: Página de listado + reordenar + preview**

`src/app/admin/ofertas/page.tsx` (server, `await requireAdmin()`, `getAllOfertas()`) + `OfertasAdmin.tsx` (client): grid de cards 9:16 con la imagen, estado (vigente/vencida por fecha), botones destacar/borrar, y **reordenar por drag&drop** (llama `reordenarOfertas(ids)`), con un **preview** de cómo queda el carrusel (reusar `OfertasCarousel` de la Fase 2A en modo preview, o una vista compacta). Botón "+ Nueva oferta".

- [ ] **Step 5: Verificación end-to-end (local) + build + commit**

Con `npm run dev` + login admin: subir una imagen de prueba → aparece en `/admin/ofertas` y en la home (`/`) como card 9:16; marcar destacada → va primera; borrar → desaparece; el archivo se sirve por `/uploads/...`. Verificá que la imagen subida pese <200KB y sea webp.
Run: `npm run build && npx tsc --noEmit`.
```bash
git add -A && git commit -m "feat(admin): ABM de ofertas (alta con sharp, destacada, reordenar drag&drop, preview)"
```

### Task 4: Settings del carrusel de Ofertas

**Files:**
- Create: `src/app/admin/ofertas/settings-actions.ts` (`"use server"`)
- Modify: `src/app/admin/ofertas/page.tsx` (agregar panel de settings), `src/components/Ofertas.tsx` (alinear keys)

- [ ] **Step 1: Action para guardar settings**

`src/app/admin/ofertas/settings-actions.ts`:
```ts
"use server";
import { db } from "@/db";
import { siteSettings } from "@/db/schema";
import { requireAdmin } from "@/lib/auth-guard";
import { revalidatePath } from "next/cache";

export async function guardarOfertasSettings(formData: FormData) {
  await requireAdmin();
  const value = {
    titulo: (formData.get("titulo") as string) || "Ofertas de la semana",
    subtitulo: (formData.get("subtitulo") as string) || "",
    autoplay: formData.get("autoplay") === "on",
  };
  await db.insert(siteSettings).values({ key: "ofertas", value })
    .onConflictDoUpdate({ target: siteSettings.key, set: { value } });
  revalidatePath("/admin/ofertas");
  revalidatePath("/");
}
```

- [ ] **Step 2: Alinear el reader público**

En `src/components/Ofertas.tsx`: leer `settings["ofertas"]` (el objeto `{titulo, subtitulo, autoplay}`) con defaults. Ajustar `readSetting` para usar la key `"ofertas"` (coincide con el action). Esto cierra el pendiente de alineación de keys.

- [ ] **Step 3: Panel de settings en el admin**

En `/admin/ofertas`, agregar un form (`action={guardarOfertasSettings}`) con: título, subtítulo, checkbox autoplay. Pre-cargado con los valores actuales (`getSiteSettings()`).

- [ ] **Step 4: Verificación + build + commit**

Cambiar el título en el admin → se refleja en la home. Activar autoplay → el carrusel público autoplayea.
Run: `npm run build && npx tsc --noEmit`.
```bash
git add -A && git commit -m "feat(admin): settings del carrusel de ofertas (título/subtítulo/autoplay)"
```

### Task 5: Deploy a staging + verificación (coordinador)

**Files:** ninguno.

- [ ] **Step 1: Push + migraciones (si el schema cambió)**

`git push`. (Fase 3A no agrega tablas nuevas — usa `ofertas`/`site_settings` existentes — así que NO hay migración. Si algún action requiriera columnas nuevas, correr migración por túnel.)

- [ ] **Step 2: Redeploy (coordinador, cuidando n8n)**

```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'cd /opt/cdmc-src && git pull && docker compose -f docker-compose.prod.yml up -d --build'
```

- [ ] **Step 3: Verificar en staging**

```bash
curl -sI https://cdmc.sbflows.com/admin | head -1          # 200 (login) o redirect
curl -sI https://n8n.sbflows.com | head -1                 # n8n intacto
```
Login en `https://cdmc.sbflows.com/admin/login` con el admin de staging → subir una oferta de prueba → verificar que aparece en la home y que la imagen se sirve por `/uploads/...` con <200KB. Confirmar que el volumen `/opt/cdmc/uploads` persiste la imagen (sobrevive a redeploy).

---

## Criterio de cierre de Fase 3A

- [x] `/admin` protegido (redirect a login sin sesión); login/logout funcionan (verificado staging)
- [x] Pipeline sharp: WebP ≤200KB, máx 1080px, servida por `/uploads/...` (verificado en contenedor de prod)
- [x] ABM ofertas completo: alta (imagen 9:16 + vigencia default +7d + destacada), reordenar drag&drop con preview, borrar, destacar
- [x] Settings del carrusel (título/subtítulo/autoplay) reflejados en la home
- [x] Cambios del admin visibles de inmediato en el sitio público (force-dynamic)
- [x] Uploads persisten en el volumen; n8n intacto. **FIX aplicado:** `chown 999:999 /opt/cdmc/uploads` (el contenedor no-root no podía escribir el bind mount — ver SOP).
- [x] `npm test` verde (21 tests)

**FASE 3A COMPLETA (2026-07-12).** Panel de ofertas operativo en cdmc.sbflows.com/admin. **Gotcha de deploy documentado:** el dir de uploads del host debe ser chown 999:999.

**Sigue Fase 3B:** ABM de productos/categorías, edición de sucursales/horarios, bloques de "Nosotros".
