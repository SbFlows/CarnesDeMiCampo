# Panel de usuarios (dueño/editor) + Visitas — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Un solo login en `cdmc.sbflows.com/admin` con dos roles (`dueño`/`editor`), donde el
dueño puede crear/borrar usuarios, resetear contraseñas, y ver las visitas del sitio (Umami) —
sin depender del panel separado de la agencia.

**Architecture:** Se activa el plugin `admin` de better-auth (ya empaquetado, nunca usado) sobre
la tabla `user` existente. Dos páginas nuevas bajo `/admin`, ambas gateadas por un guard
`requireDueño()` nuevo. La lectura de Umami se porta desde `sbflows/backend/src/umami.js`
(patrón ya probado en producción) a un módulo propio de este repo, reusando la misma cuenta
Umami de solo lectura.

**Tech Stack:** Next.js 16 (App Router, Server Actions), better-auth 1.6.23 + su plugin `admin`,
Drizzle ORM + Postgres, Vitest.

**Repo:** `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web` (todas las rutas de este plan son
relativas a ahí, salvo que digan lo contrario).

**Spec:** `CarnesDeMiCampo/docs/superpowers/specs/2026-08-27-panel-usuarios-visitas-design.md`

---

### Task 1: Renombrar `requireAdmin` → `requireSesion`

El guard hoy se llama `requireAdmin()` pero solo comprueba que haya sesión — no hay concepto de
rol. Una vez que agreguemos `dueño`/`editor`, ese nombre pasa a ser engañoso (un `editor` no es
admin, pero sigue debiendo pasar por esta función para Productos/Cortes/Ofertas). Se renombra
ANTES de tocar nada más, para hacer el resto de los cambios sobre una base ya clara.

**Files:**
- Modify: `src/lib/auth-guard.ts`
- Modify: `src/lib/__tests__/auth-guard.test.ts`
- Modify (mecánico, mismo texto): `src/middleware.ts`, `src/app/admin/page.tsx`,
  `src/app/admin/ofertas/settings-actions.ts`, `src/app/admin/cortes/actions.ts`,
  `src/app/admin/ofertas/grupos/[id]/editar/page.tsx`, `src/app/admin/cortes/[id]/editar/page.tsx`,
  `src/app/admin/ofertas/actions.ts`, `src/app/admin/ofertas/[id]/editar/page.tsx`,
  `src/app/admin/cortes/page.tsx`, `src/app/admin/ofertas/page.tsx`,
  `src/app/admin/ofertas/nueva/page.tsx`, `src/app/admin/productos/actions.ts`,
  `src/app/admin/ofertas/grupos/actions.ts`, `src/app/admin/productos/page.tsx`,
  `src/app/admin/productos/[id]/editar/page.tsx`, `src/app/admin/productos/nuevo/page.tsx`,
  `src/app/admin/cortes/nuevo/page.tsx`, `src/app/admin/ofertas/grupos/page.tsx`

- [ ] **Step 1: Renombrar en todo el repo con sed**

```bash
cd /home/karim/Documentos/Sardi/liniersWebs/cdmc-web
grep -rl "requireAdmin" src/ | xargs sed -i 's/requireAdmin/requireSesion/g'
```

- [ ] **Step 2: Verificar que no quedó ningún rastro**

Run: `grep -rn "requireAdmin" src/`
Expected: sin resultados (el comando no imprime nada, exit code 1).

- [ ] **Step 3: Correr los tests para confirmar que el rename no rompió nada**

Run: `npm run test -- auth-guard`
Expected: los 3 tests existentes pasan, ahora nombrados sobre `requireSesion`.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "refactor(auth): renombrar requireAdmin a requireSesion

Va a convivir con un requireDueño() nuevo — el nombre viejo ya no
describe lo que hace (cualquier sesión pasa, no solo un admin)."
```

---

### Task 2: Generador de contraseñas (TDD)

**Files:**
- Create: `src/lib/password.ts`
- Test: `src/lib/__tests__/password.test.ts`

- [ ] **Step 1: Escribir el test que falla**

```ts
// src/lib/__tests__/password.test.ts
import { describe, it, expect } from "vitest";
import { generarPassword, ALFABETO_PASSWORD } from "../password";

describe("generarPassword", () => {
  it("genera 24 caracteres por default", () => {
    expect(generarPassword()).toHaveLength(24);
  });

  it("respeta el largo pedido", () => {
    expect(generarPassword(40)).toHaveLength(40);
  });

  it("solo usa caracteres del alfabeto seguro (sin 0/O/1/l/I)", () => {
    const p = generarPassword(200);
    expect([...p].every((c) => ALFABETO_PASSWORD.includes(c))).toBe(true);
  });

  it("genera valores distintos en llamadas sucesivas", () => {
    expect(generarPassword()).not.toBe(generarPassword());
  });
});
```

- [ ] **Step 2: Correr el test y confirmar que falla**

Run: `npm run test -- password`
Expected: FAIL — `Cannot find module '../password'`

- [ ] **Step 3: Implementación mínima**

```ts
// src/lib/password.ts
import { randomBytes } from "node:crypto";

// Sin 0/O/1/l/I: esta contraseña se comparte a mano (WhatsApp, de palabra) y esos
// pares se confunden al tipear.
export const ALFABETO_PASSWORD = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnpqrstuvwxyz23456789";

export function generarPassword(longitud = 24): string {
  const bytes = randomBytes(longitud);
  let resultado = "";
  for (let i = 0; i < longitud; i++) {
    resultado += ALFABETO_PASSWORD[bytes[i] % ALFABETO_PASSWORD.length];
  }
  return resultado;
}
```

- [ ] **Step 4: Correr el test y confirmar que pasa**

Run: `npm run test -- password`
Expected: PASS, 4 tests.

- [ ] **Step 5: Commit**

```bash
git add src/lib/password.ts src/lib/__tests__/password.test.ts
git commit -m "feat(auth): generador de contraseñas al azar (24 chars, alfabeto sin ambigüedades)"
```

---

### Task 3: Rol de usuario en el schema + plugin `admin` de better-auth

**Files:**
- Modify: `src/db/auth-schema.ts`
- Modify: `src/lib/auth.ts`

- [ ] **Step 1: Agregar los campos que trae el plugin `admin` a la tabla `user`**

En `src/db/auth-schema.ts`, reemplazar la definición de `user`:

```ts
export const user = pgTable("user", {
  id: text("id").primaryKey(),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  emailVerified: boolean("email_verified").default(false).notNull(),
  image: text("image"),
  role: text("role").notNull().default("editor"),
  banned: boolean("banned").default(false),
  banReason: text("ban_reason"),
  banExpires: timestamp("ban_expires"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at")
    .defaultNow()
    .$onUpdate(() => /* @__PURE__ */ new Date())
    .notNull(),
});
```

(el resto del archivo —`session`, `account`, `verification`, las `relations`— no cambia)

- [ ] **Step 2: Activar el plugin en `src/lib/auth.ts`**

```ts
import { betterAuth } from "better-auth";
import { admin } from "better-auth/plugins";
import { drizzleAdapter } from "better-auth/adapters/drizzle";
import { db } from "@/db";

export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: "pg" }),
  emailAndPassword: {
    enabled: true,
    // el registro público queda cerrado; solo el seed puede crear usuarios
    disableSignUp: process.env.ALLOW_SIGNUP !== "true",
  },
  session: { expiresIn: 60 * 60 * 24 * 7 },
  advanced: {
    ipAddress: {
      trustedProxies: ["172.16.3.0/24", "172.16.1.0/24"],
    },
  },
  plugins: [
    admin({
      defaultRole: "editor",
      adminRoles: ["dueño"],
    }),
  ],
});
```

- [ ] **Step 3: Verificar que el proyecto compila (todavía sin migración, esto es solo TS)**

Run: `npx tsc --noEmit`
Expected: sin errores nuevos relacionados a `auth.ts`/`auth-schema.ts`. (Puede haber errores
preexistentes de DB si no hay Postgres local — ignorar esos, son de otras partes del proyecto.)

- [ ] **Step 4: Commit**

```bash
git add src/db/auth-schema.ts src/lib/auth.ts
git commit -m "feat(auth): activar plugin admin de better-auth con roles dueño/editor

Agrega role/banned/banReason/banExpires a la tabla user. Sin migración
todavía — va en el próximo commit para poder revisarla aparte."
```

---

### Task 4: Migración de Drizzle

**Files:**
- Create: `drizzle/0012_add_user_role.sql` (nombre exacto lo decide drizzle-kit)

- [ ] **Step 1: Generar la migración**

```bash
cd /home/karim/Documentos/Sardi/liniersWebs/cdmc-web
npx drizzle-kit generate --name=add_user_role
```

Expected: crea `drizzle/0012_add_user_role.sql` con 4 `ALTER TABLE "user" ADD COLUMN ...` (role,
banned, ban_reason, ban_expires) y actualiza `drizzle/meta/_journal.json`.

- [ ] **Step 2: Leer el SQL generado y confirmar que solo toca `user`**

Run: `cat drizzle/0012_add_user_role.sql`
Expected: 4 líneas `ALTER TABLE`, nada de `DROP` ni de otras tablas.

- [ ] **Step 3: Commit**

```bash
git add drizzle/
git commit -m "feat(auth): migración — role/banned/ban_reason/ban_expires en user"
```

**Nota para el deploy (no es parte de este task, es DDL en producción):** esta migración la
corre Franco con `!` en el VPS, mismo patrón que las anteriores (0007, 0009, etc.). Después de
aplicarla hay que promover al usuario existente:
```sql
UPDATE "user" SET role = 'dueño' WHERE email = 'admin@cdmc.test';
```

---

### Task 5: Guard `requireDueño()` (TDD)

**Files:**
- Modify: `src/lib/auth-guard.ts`
- Modify: `src/lib/__tests__/auth-guard.test.ts`

- [ ] **Step 1: Extender el test (que ahora falla porque `requireDueño` no existe)**

Reemplazar el contenido completo de `src/lib/__tests__/auth-guard.test.ts`:

```ts
import { describe, it, expect, vi, beforeEach } from "vitest";

const getSession = vi.fn();

vi.mock("next/headers", () => ({
  headers: vi.fn(async () => new Headers()),
}));

vi.mock("next/navigation", () => ({
  redirect: vi.fn((url: string) => {
    throw new Error(`REDIRECT:${url}`);
  }),
}));

vi.mock("../auth", () => ({
  auth: { api: { getSession: (...args: unknown[]) => getSession(...args) } },
}));

import { getSessionOrNull, requireSesion, requireDueño } from "../auth-guard";

describe("auth-guard", () => {
  beforeEach(() => getSession.mockReset());

  it("exporta las funciones del guard", () => {
    expect(typeof getSessionOrNull).toBe("function");
    expect(typeof requireSesion).toBe("function");
    expect(typeof requireDueño).toBe("function");
  });

  it("requireSesion redirige a /admin/login cuando no hay sesión", async () => {
    getSession.mockResolvedValue(null);
    await expect(requireSesion()).rejects.toThrow("REDIRECT:/admin/login");
  });

  it("requireSesion devuelve la sesión cuando existe (cualquier rol)", async () => {
    const session = { user: { email: "editor@cdmc.test", role: "editor" } };
    getSession.mockResolvedValue(session);
    await expect(requireSesion()).resolves.toBe(session);
  });

  it("requireDueño redirige a /admin/login cuando no hay sesión", async () => {
    getSession.mockResolvedValue(null);
    await expect(requireDueño()).rejects.toThrow("REDIRECT:/admin/login");
  });

  it("requireDueño redirige a /admin cuando el rol es editor", async () => {
    getSession.mockResolvedValue({ user: { email: "editor@cdmc.test", role: "editor" } });
    await expect(requireDueño()).rejects.toThrow("REDIRECT:/admin");
  });

  it("requireDueño devuelve la sesión cuando el rol es dueño", async () => {
    const session = { user: { email: "dueno@cdmc.test", role: "dueño" } };
    getSession.mockResolvedValue(session);
    await expect(requireDueño()).resolves.toBe(session);
  });
});
```

- [ ] **Step 2: Correr el test y confirmar que falla**

Run: `npm run test -- auth-guard`
Expected: FAIL — `requireDueño` no está exportado por `../auth-guard`.

- [ ] **Step 3: Implementar `requireDueño`**

```ts
// src/lib/auth-guard.ts
import { headers } from "next/headers";
import { redirect } from "next/navigation";
import { auth } from "./auth";

export async function getSessionOrNull() {
  return auth.api.getSession({ headers: await headers() });
}

export async function requireSesion() {
  const session = await getSessionOrNull();
  if (!session) redirect("/admin/login");
  return session;
}

export async function requireDueño() {
  const session = await requireSesion();
  if (session.user.role !== "dueño") redirect("/admin");
  return session;
}
```

- [ ] **Step 4: Correr el test y confirmar que pasa**

Run: `npm run test -- auth-guard`
Expected: PASS, 6 tests.

- [ ] **Step 5: Commit**

```bash
git add src/lib/auth-guard.ts src/lib/__tests__/auth-guard.test.ts
git commit -m "feat(auth): guard requireDueño — default-deny para las rutas de admin real"
```

---

### Task 6: `seed-admins.ts` crea el dueño con rol

Hoy usa `signUpEmail` (registro público) forzando `ALLOW_SIGNUP=true`. Con el plugin admin
activo, mejor usar `createUser` directamente — soporta pasar `role` y no depende de
`disableSignUp`.

**Files:**
- Modify: `scripts/seed-admins.ts`
- Modify: `package.json:7` (script `seed:admins`)
- Modify: `.env.example`

- [ ] **Step 1: Reescribir el script**

```ts
// scripts/seed-admins.ts
import "dotenv/config";
import { auth } from "../src/lib/auth";

async function main() {
  const pares = (process.env.SEED_ADMINS ?? "").split(",").filter(Boolean);
  if (!pares.length) throw new Error("SEED_ADMINS vacío (formato: email:password,email:password)");
  for (const par of pares) {
    const [email, password] = par.split(":");
    await auth.api.createUser({ body: { email, password, name: email.split("@")[0], role: "dueño" } });
    console.log(`dueño creado: ${email}`);
  }
}
main().then(() => process.exit(0));
```

- [ ] **Step 2: Sacar el `ALLOW_SIGNUP=true` del script npm (ya no hace falta)**

En `package.json`, cambiar:
```json
"seed:admins": "ALLOW_SIGNUP=true tsx scripts/seed-admins.ts",
```
por:
```json
"seed:admins": "tsx scripts/seed-admins.ts",
```

- [ ] **Step 3: Actualizar el comentario de `.env.example`**

Cambiar la línea de comentario sobre `SEED_ADMINS` de:
```
# Solo para scripts/seed-admins.ts. Usar una contraseña larga y generada, y BORRAR esta línea
# del .env del servidor una vez que el usuario quedó creado (queda en texto plano).
```
a:
```
# Solo para scripts/seed-admins.ts — crea el/los primeros usuarios con rol "dueño". Usuarios
# nuevos después de eso se crean desde /admin/usuarios, no por acá. Usar una contraseña larga y
# generada, y BORRAR esta línea del .env del servidor una vez que el usuario quedó creado (queda
# en texto plano).
```

- [ ] **Step 4: Commit**

```bash
git add scripts/seed-admins.ts package.json .env.example
git commit -m "feat(auth): seed-admins.ts crea el dueño vía createUser (con rol)"
```

---

### Task 7: Server actions de `/admin/usuarios`

**Files:**
- Create: `src/app/admin/usuarios/actions.ts`

- [ ] **Step 1: Implementar las 3 acciones**

```ts
// src/app/admin/usuarios/actions.ts
"use server";

import { headers } from "next/headers";
import { revalidatePath } from "next/cache";
import { auth } from "@/lib/auth";
import { requireDueño } from "@/lib/auth-guard";
import { generarPassword } from "@/lib/password";

export async function crearUsuario(formData: FormData): Promise<{ password: string }> {
  await requireDueño();
  const email = ((formData.get("email") as string) || "").trim();
  const name = ((formData.get("name") as string) || "").trim();
  const role = formData.get("role") === "dueño" ? "dueño" : "editor";
  if (!email || !name) throw new Error("Falta email o nombre");

  const password = generarPassword();
  await auth.api.createUser({
    body: { email, name, password, role },
    headers: await headers(),
  });
  revalidatePath("/admin/usuarios");
  return { password };
}

export async function resetearPassword(userId: string): Promise<{ password: string }> {
  await requireDueño();
  const password = generarPassword();
  await auth.api.setUserPassword({
    body: { userId, newPassword: password },
    headers: await headers(),
  });
  return { password };
}

export async function borrarUsuario(userId: string): Promise<void> {
  const session = await requireDueño();
  if (session.user.id === userId) throw new Error("No podés borrarte a vos mismo");
  await auth.api.revokeUserSessions({ body: { userId }, headers: await headers() });
  await auth.api.removeUser({ body: { userId }, headers: await headers() });
  revalidatePath("/admin/usuarios");
}
```

Nota: `revokeUserSessions` va ANTES que `removeUser` a propósito — si algún día se agrega
soft-delete, el usuario borrado no debe seguir con sesiones vivas ni un segundo.

No lleva test dedicado: es orquestación fina sobre `auth.api.*` (ya cubierto por los tests del
propio better-auth) + `generarPassword` (ya testeado en Task 2) — mismo criterio que el resto de
`actions.ts` del proyecto (ninguno tiene test propio, ver `ofertas/grupos/actions.ts`).

- [ ] **Step 2: Verificar que compila**

Run: `npx tsc --noEmit`
Expected: sin errores nuevos en `src/app/admin/usuarios/actions.ts`.

- [ ] **Step 3: Commit**

```bash
git add src/app/admin/usuarios/actions.ts
git commit -m "feat(admin): server actions de usuarios — crear, resetear password, borrar"
```

---

### Task 8: UI de `/admin/usuarios`

**Files:**
- Create: `src/app/admin/usuarios/page.tsx`
- Create: `src/app/admin/usuarios/PasswordReveal.tsx`
- Create: `src/app/admin/usuarios/CrearUsuarioForm.tsx`
- Create: `src/app/admin/usuarios/UsuarioRow.tsx`

- [ ] **Step 1: `PasswordReveal.tsx` — muestra una contraseña generada, una sola vez**

```tsx
// src/app/admin/usuarios/PasswordReveal.tsx
"use client";

import { useState } from "react";

export default function PasswordReveal({
  password,
  titulo,
  onCerrar,
}: {
  password: string;
  titulo: string;
  onCerrar: () => void;
}) {
  const [copiado, setCopiado] = useState(false);

  async function copiar() {
    await navigator.clipboard.writeText(password);
    setCopiado(true);
    setTimeout(() => setCopiado(false), 2000);
  }

  return (
    <div className="border border-dorado/40 bg-dorado/5 p-5">
      <p className="text-[11px] font-semibold uppercase tracking-[0.15em] text-dorado/70">{titulo}</p>
      <p className="mt-2 text-[11px] text-cream/50">
        Esta contraseña se muestra una sola vez. Copiala y pasásela al usuario ahora.
      </p>
      <div className="mt-3 flex items-center gap-2">
        <code className="flex-1 select-all border border-dark-border bg-dark px-3 py-2 text-sm text-cream">
          {password}
        </code>
        <button
          type="button"
          onClick={copiar}
          className="cursor-pointer border border-dark-border px-3 py-2 text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/70 transition-colors hover:border-dorado hover:text-dorado"
        >
          {copiado ? "Copiado" : "Copiar"}
        </button>
      </div>
      <button
        type="button"
        onClick={onCerrar}
        className="mt-4 cursor-pointer text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/40 hover:text-cream/70"
      >
        Listo, cerrar
      </button>
    </div>
  );
}
```

- [ ] **Step 2: `CrearUsuarioForm.tsx`**

```tsx
// src/app/admin/usuarios/CrearUsuarioForm.tsx
"use client";

import { useState, useTransition } from "react";
import { crearUsuario } from "./actions";
import PasswordReveal from "./PasswordReveal";

export default function CrearUsuarioForm() {
  const [pending, startTransition] = useTransition();
  const [passwordGenerada, setPasswordGenerada] = useState<string | null>(null);
  const [error, setError] = useState<string | null>(null);

  function onSubmit(formData: FormData) {
    setError(null);
    startTransition(async () => {
      try {
        const { password } = await crearUsuario(formData);
        setPasswordGenerada(password);
      } catch (e) {
        setError(e instanceof Error ? e.message : "No se pudo crear el usuario");
      }
    });
  }

  if (passwordGenerada) {
    return (
      <PasswordReveal
        password={passwordGenerada}
        titulo="Usuario creado"
        onCerrar={() => setPasswordGenerada(null)}
      />
    );
  }

  return (
    <form action={onSubmit} className="grid max-w-lg gap-5">
      <label className="grid gap-1.5">
        <span className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50">Nombre</span>
        <input
          type="text"
          name="name"
          required
          className="border border-dark-border bg-dark-card px-3 py-2 text-sm text-cream placeholder-cream/20 focus:border-dorado focus:outline-none"
        />
      </label>
      <label className="grid gap-1.5">
        <span className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50">Email</span>
        <input
          type="email"
          name="email"
          required
          className="border border-dark-border bg-dark-card px-3 py-2 text-sm text-cream placeholder-cream/20 focus:border-dorado focus:outline-none"
        />
      </label>
      <label className="grid max-w-[200px] gap-1.5">
        <span className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/50">Rol</span>
        <select
          name="role"
          defaultValue="editor"
          className="cursor-pointer border border-dark-border bg-dark-card px-3 py-2 text-sm text-cream focus:border-dorado focus:outline-none"
        >
          <option value="editor">Editor</option>
          <option value="dueño">Dueño</option>
        </select>
      </label>
      {error && <p className="text-xs text-red-400">{error}</p>}
      <button
        type="submit"
        disabled={pending}
        className="cursor-pointer justify-self-start border border-campo bg-campo px-4 py-2 text-[11px] font-semibold uppercase tracking-[0.15em] text-cream transition-colors hover:bg-campo-light disabled:cursor-not-allowed disabled:opacity-60"
      >
        {pending ? "Creando…" : "Crear usuario"}
      </button>
    </form>
  );
}
```

- [ ] **Step 3: `UsuarioRow.tsx`**

```tsx
// src/app/admin/usuarios/UsuarioRow.tsx
"use client";

import { useState, useTransition } from "react";
import { resetearPassword, borrarUsuario } from "./actions";
import PasswordReveal from "./PasswordReveal";

export default function UsuarioRow({
  usuario,
  esUnoMismo,
}: {
  usuario: { id: string; email: string; name: string; role: string | null };
  esUnoMismo: boolean;
}) {
  const [pending, startTransition] = useTransition();
  const [passwordGenerada, setPasswordGenerada] = useState<string | null>(null);
  const [borrado, setBorrado] = useState(false);

  function onResetear() {
    startTransition(async () => {
      const { password } = await resetearPassword(usuario.id);
      setPasswordGenerada(password);
    });
  }

  function onBorrar() {
    if (!window.confirm(`¿Borrar a "${usuario.name}"? No se puede deshacer.`)) return;
    startTransition(async () => {
      await borrarUsuario(usuario.id);
      setBorrado(true);
    });
  }

  if (borrado) return null;

  return (
    <li className="flex flex-col gap-3 bg-dark-soft p-3 sm:flex-row sm:items-center sm:justify-between">
      <div className="min-w-0">
        <p className="truncate text-sm text-cream">
          {usuario.name} <span className="text-cream/40">· {usuario.role ?? "editor"}</span>
        </p>
        <p className="truncate text-[11px] text-cream/40">{usuario.email}</p>
      </div>
      {passwordGenerada ? (
        <PasswordReveal
          password={passwordGenerada}
          titulo="Contraseña reseteada"
          onCerrar={() => setPasswordGenerada(null)}
        />
      ) : (
        <div className="flex shrink-0 gap-2">
          <button
            type="button"
            disabled={pending}
            onClick={onResetear}
            className="cursor-pointer border border-dark-border px-3 py-1.5 text-[10px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:border-dorado hover:text-dorado disabled:cursor-not-allowed disabled:opacity-40"
          >
            Resetear contraseña
          </button>
          {!esUnoMismo && (
            <button
              type="button"
              disabled={pending}
              onClick={onBorrar}
              className="cursor-pointer border border-dark-border px-3 py-1.5 text-[10px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:border-red-400/60 hover:text-red-400 disabled:cursor-not-allowed disabled:opacity-40"
            >
              Borrar
            </button>
          )}
        </div>
      )}
    </li>
  );
}
```

- [ ] **Step 4: `page.tsx`**

```tsx
// src/app/admin/usuarios/page.tsx
import { requireDueño } from "@/lib/auth-guard";
import { db } from "@/db";
import { user } from "@/db/schema";
import { desc } from "drizzle-orm";
import CrearUsuarioForm from "./CrearUsuarioForm";
import UsuarioRow from "./UsuarioRow";

export const dynamic = "force-dynamic";

export default async function UsuariosPage() {
  const session = await requireDueño();
  const usuarios = await db
    .select({ id: user.id, email: user.email, name: user.name, role: user.role })
    .from(user)
    .orderBy(desc(user.createdAt));

  return (
    <div className="mx-auto max-w-3xl px-6 py-10">
      <header className="mb-8 border-b border-dark-border pb-6">
        <div className="mb-3 h-[2px] w-10 bg-dorado" />
        <h1 className="font-display text-3xl text-cream">Usuarios</h1>
        <p className="mt-2 text-[11px] text-cream/40">{usuarios.length} con acceso al panel</p>
      </header>

      <section className="mb-10">
        <h2 className="mb-5 text-[11px] uppercase tracking-[0.2em] text-cream/40">Nuevo usuario</h2>
        <CrearUsuarioForm />
      </section>

      <section>
        <h2 className="mb-5 text-[11px] uppercase tracking-[0.2em] text-cream/40">Usuarios existentes</h2>
        <ul className="divide-y divide-dark-border border border-dark-border">
          {usuarios.map((u) => (
            <UsuarioRow key={u.id} usuario={u} esUnoMismo={u.id === session.user.id} />
          ))}
        </ul>
      </section>
    </div>
  );
}
```

- [ ] **Step 5: Verificar que compila**

Run: `npx tsc --noEmit`
Expected: sin errores nuevos en `src/app/admin/usuarios/`.

- [ ] **Step 6: Commit**

```bash
git add src/app/admin/usuarios/
git commit -m "feat(admin): página /admin/usuarios — crear, resetear password, borrar"
```

---

### Task 9: Cliente de Umami portado (TDD)

**Files:**
- Create: `src/lib/umami.ts`
- Test: `src/lib/__tests__/umami.test.ts`

Porta el patrón de `sbflows/backend/src/umami.js` (login con usuario/contraseña, cache de token
30 min, reintento en 401) a este repo — mismas 3 credenciales, ya probadas en producción.

- [ ] **Step 1: Escribir los tests que fallan**

```ts
// src/lib/__tests__/umami.test.ts
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import { umamiGet, umamiHabilitado, _resetTokenParaTests } from "../umami";

describe("umami", () => {
  const envOriginal = { ...process.env };

  beforeEach(() => {
    process.env.UMAMI_URL = "https://stats.sbflows.com";
    process.env.UMAMI_USER = "test-user";
    process.env.UMAMI_PASSWORD = "test-pass";
    _resetTokenParaTests();
    vi.stubGlobal("fetch", vi.fn());
  });

  afterEach(() => {
    process.env = { ...envOriginal };
    vi.unstubAllGlobals();
  });

  it("umamiHabilitado es true con las 3 env vars puestas", () => {
    expect(umamiHabilitado()).toBe(true);
  });

  it("umamiHabilitado es false si falta una env var", () => {
    delete process.env.UMAMI_PASSWORD;
    expect(umamiHabilitado()).toBe(false);
  });

  it("hace login antes de la primera consulta y reusa el token después", async () => {
    const fetchMock = fetch as unknown as ReturnType<typeof vi.fn>;
    fetchMock
      .mockResolvedValueOnce({ ok: true, json: async () => ({ token: "abc123" }) })
      .mockResolvedValueOnce({ ok: true, json: async () => ({ pageviews: { value: 10 } }) })
      .mockResolvedValueOnce({ ok: true, json: async () => ({ pageviews: { value: 12 } }) });

    await umamiGet("/websites/x/stats");
    await umamiGet("/websites/x/stats");

    expect(fetchMock).toHaveBeenCalledTimes(3);
    const segundaLlamada = fetchMock.mock.calls[1][1] as RequestInit;
    expect((segundaLlamada.headers as Record<string, string>).Authorization).toBe("Bearer abc123");
  });

  it("si la API devuelve 401, pide un token nuevo y reintenta una vez", async () => {
    const fetchMock = fetch as unknown as ReturnType<typeof vi.fn>;
    fetchMock
      .mockResolvedValueOnce({ ok: true, json: async () => ({ token: "primero" }) })
      .mockResolvedValueOnce({ ok: false, status: 401 })
      .mockResolvedValueOnce({ ok: true, json: async () => ({ token: "segundo" }) })
      .mockResolvedValueOnce({ ok: true, json: async () => ({ pageviews: { value: 5 } }) });

    const resultado = await umamiGet<{ pageviews: { value: number } }>("/websites/x/stats");

    expect(resultado.pageviews.value).toBe(5);
    expect(fetchMock).toHaveBeenCalledTimes(4);
    const ultimaLlamada = fetchMock.mock.calls[3][1] as RequestInit;
    expect((ultimaLlamada.headers as Record<string, string>).Authorization).toBe("Bearer segundo");
  });

  it("lanza un error legible si la API responde con error no-401", async () => {
    const fetchMock = fetch as unknown as ReturnType<typeof vi.fn>;
    fetchMock
      .mockResolvedValueOnce({ ok: true, json: async () => ({ token: "abc" }) })
      .mockResolvedValueOnce({ ok: false, status: 500 });

    await expect(umamiGet("/websites/x/stats")).rejects.toThrow("umami /websites/x/stats 500");
  });
});
```

- [ ] **Step 2: Correr los tests y confirmar que fallan**

Run: `npm run test -- umami`
Expected: FAIL — `Cannot find module '../umami'`

- [ ] **Step 3: Implementación**

```ts
// src/lib/umami.ts
interface UmamiToken {
  valor: string;
  expira: number;
}

let token: UmamiToken | null = null;

function config() {
  const url = process.env.UMAMI_URL;
  const usuario = process.env.UMAMI_USER;
  const password = process.env.UMAMI_PASSWORD;
  if (!url || !usuario || !password) return null;
  return { url, usuario, password };
}

export function umamiHabilitado(): boolean {
  return config() !== null;
}

async function pedirToken(): Promise<string> {
  const cfg = config();
  if (!cfg) throw new Error("Umami no configurado (faltan UMAMI_URL/USER/PASSWORD)");
  const res = await fetch(`${cfg.url}/api/auth/login`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ username: cfg.usuario, password: cfg.password }),
    signal: AbortSignal.timeout(10_000),
  });
  if (!res.ok) throw new Error(`umami login ${res.status}`);
  const { token: t } = (await res.json()) as { token: string };
  token = { valor: t, expira: Date.now() + 30 * 60_000 };
  return token.valor;
}

async function autorizacion(): Promise<string> {
  if (token && token.expira > Date.now() + 60_000) return token.valor;
  return pedirToken();
}

export async function umamiGet<T>(
  ruta: string,
  params: Record<string, string | number | undefined> = {},
): Promise<T> {
  const cfg = config();
  if (!cfg) throw new Error("Umami no configurado (faltan UMAMI_URL/USER/PASSWORD)");
  const url = new URL(`${cfg.url}/api${ruta}`);
  for (const [k, v] of Object.entries(params)) {
    if (v !== undefined) url.searchParams.set(k, String(v));
  }
  let res = await fetch(url, {
    headers: { Authorization: `Bearer ${await autorizacion()}` },
    signal: AbortSignal.timeout(15_000),
  });
  if (res.status === 401) {
    token = null;
    res = await fetch(url, {
      headers: { Authorization: `Bearer ${await autorizacion()}` },
      signal: AbortSignal.timeout(15_000),
    });
  }
  if (!res.ok) throw new Error(`umami ${ruta} ${res.status}`);
  return res.json() as Promise<T>;
}

// Solo para tests: resetea el token cacheado en memoria entre casos.
export function _resetTokenParaTests(): void {
  token = null;
}
```

- [ ] **Step 4: Correr los tests y confirmar que pasan**

Run: `npm run test -- umami`
Expected: PASS, 5 tests.

- [ ] **Step 5: Commit**

```bash
git add src/lib/umami.ts src/lib/__tests__/umami.test.ts
git commit -m "feat(visitas): cliente de Umami portado de sbflows (login, cache, reintento 401)"
```

---

### Task 10: `getVisitasCdmc` — KPIs de un solo sitio

**IMPORTANTE — verificar antes de dar por buena la forma de los datos:** las interfaces de abajo
(`stats`, `pageviews`, `metrics`, `active`) están armadas a partir de la documentación pública de
la API de Umami y de cómo las consume `sbflows/backend/src/analytics.js`, pero **no se verificó
contra una respuesta real en esta sesión** (se intentó y el intento de `curl` con la contraseña
en la línea de comando lo bloqueó el clasificador de seguridad de Claude Code — correctamente).
Antes del Step 3, confirmar la forma real:

```bash
# En la máquina dev, sin pegar la contraseña en el historial de bash:
set +o history 2>/dev/null
read -rsp "UMAMI_PASSWORD: " UMAMI_PW; echo
TOKEN=$(curl -s -X POST https://stats.sbflows.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"panel-sbflows\",\"password\":\"$UMAMI_PW\"}" | python3 -c "import sys,json;print(json.load(sys.stdin)['token'])")
unset UMAMI_PW
curl -s "https://stats.sbflows.com/api/websites" -H "Authorization: Bearer $TOKEN" | python3 -m json.tool
# con el website_id de cdmc (columna umami_website_id en sitios_cliente de sbflows, slug='cdmc'):
curl -s "https://stats.sbflows.com/api/websites/<ID>/active" -H "Authorization: Bearer $TOKEN" | python3 -m json.tool
```

Si algún campo no coincide con lo escrito abajo, ajustar las interfaces de este Task antes de
seguir — no es opcional, evita que `/admin/visitas` muestre `undefined` en silencio.

**Files:**
- Create: `src/lib/visitas.ts`

- [ ] **Step 1: Implementación**

```ts
// src/lib/visitas.ts
import { umamiGet, umamiHabilitado } from "./umami";

interface StatValor {
  value: number;
  prev: number;
}

interface VisitasStats {
  pageviews: StatValor;
  visitors: StatValor;
  visits: StatValor;
  bounces: StatValor;
  totaltime: StatValor;
}

interface VisitasResumen {
  habilitado: boolean;
  stats: VisitasStats | null;
  pageviews: Array<{ x: string; y: number }>;
  topPaginas: Array<{ x: string; y: number }>;
  referrers: Array<{ x: string; y: number }>;
  dispositivos: Array<{ x: string; y: number }>;
  eventos: Array<{ x: string; y: number }>;
  activos: number;
}

const EVENTOS_SEGUIDOS = ["wsp_click", "pedido_enviado", "contacto_enviado", "tel_click", "maps_click"];

export async function getVisitasCdmc(desde: number, hasta: number): Promise<VisitasResumen> {
  if (!umamiHabilitado()) {
    return {
      habilitado: false,
      stats: null,
      pageviews: [],
      topPaginas: [],
      referrers: [],
      dispositivos: [],
      eventos: [],
      activos: 0,
    };
  }

  const websiteId = process.env.UMAMI_WEBSITE_ID;
  if (!websiteId) throw new Error("Falta UMAMI_WEBSITE_ID");

  const params = { startAt: desde, endAt: hasta };

  const [stats, pageviewsResp, topPaginas, referrers, dispositivos, eventosResp, activos] = await Promise.all([
    umamiGet<VisitasStats>(`/websites/${websiteId}/stats`, params),
    umamiGet<{ pageviews: Array<{ x: string; y: number }> }>(`/websites/${websiteId}/pageviews`, {
      ...params,
      unit: "day",
      timezone: "America/Argentina/Mendoza",
    }),
    umamiGet<Array<{ x: string; y: number }>>(`/websites/${websiteId}/metrics`, { ...params, type: "path" }),
    umamiGet<Array<{ x: string; y: number }>>(`/websites/${websiteId}/metrics`, { ...params, type: "referrer" }),
    umamiGet<Array<{ x: string; y: number }>>(`/websites/${websiteId}/metrics`, { ...params, type: "device" }),
    umamiGet<Array<{ x: string; y: number }>>(`/websites/${websiteId}/metrics`, { ...params, type: "event" }),
    umamiGet<Array<{ x: number; y: number }>>(`/websites/${websiteId}/active`)
      .then((r) => r?.[0]?.y ?? 0)
      .catch(() => 0),
  ]);

  return {
    habilitado: true,
    stats,
    pageviews: pageviewsResp.pageviews,
    topPaginas,
    referrers,
    dispositivos,
    eventos: eventosResp.filter((e) => EVENTOS_SEGUIDOS.includes(e.x)),
    activos,
  };
}
```

No lleva test dedicado: es orquestación (`Promise.all` de llamadas ya cubiertas por
`umami.test.ts`) sin lógica propia más allá del filtro de `EVENTOS_SEGUIDOS`, que se verifica de
forma más útil mirando `/admin/visitas` con datos reales en Task 12.

- [ ] **Step 2: Verificar que compila**

Run: `npx tsc --noEmit`
Expected: sin errores nuevos en `src/lib/visitas.ts`.

- [ ] **Step 3: Commit**

```bash
git add src/lib/visitas.ts
git commit -m "feat(visitas): getVisitasCdmc — KPIs de un solo sitio sobre el cliente de Umami"
```

---

### Task 11: UI de `/admin/visitas`

**Files:**
- Create: `src/app/admin/visitas/page.tsx`

- [ ] **Step 1: Implementación**

Sin librería de gráficos nueva (no hay ninguna en el proyecto hoy) — tiles numéricos + tabla para
la serie diaria. Si más adelante se quiere un gráfico de verdad, es una mejora aparte.

```tsx
// src/app/admin/visitas/page.tsx
import { requireDueño } from "@/lib/auth-guard";
import { getVisitasCdmc } from "@/lib/visitas";

export const dynamic = "force-dynamic";

function Tile({ label, value }: { label: string; value: number | string }) {
  return (
    <div className="border border-dark-border bg-dark-card p-4">
      <p className="text-[10px] uppercase tracking-[0.2em] text-cream/40">{label}</p>
      <p className="mt-1 font-heading text-2xl text-cream">{value}</p>
    </div>
  );
}

export default async function VisitasPage() {
  await requireDueño();
  const hasta = Date.now();
  const desde = hasta - 30 * 24 * 60 * 60 * 1000; // últimos 30 días
  const datos = await getVisitasCdmc(desde, hasta);

  return (
    <div className="mx-auto max-w-4xl px-6 py-10">
      <header className="mb-8 border-b border-dark-border pb-6">
        <div className="mb-3 h-[2px] w-10 bg-dorado" />
        <h1 className="font-display text-3xl text-cream">Visitas</h1>
        <p className="mt-2 text-[11px] text-cream/40">Últimos 30 días</p>
      </header>

      {!datos.habilitado ? (
        <p className="border border-dashed border-dark-border px-4 py-10 text-center text-xs text-cream/30">
          Umami no está configurado en este servidor (faltan las variables de entorno).
        </p>
      ) : (
        <>
          <div className="grid grid-cols-2 gap-3 sm:grid-cols-4">
            <Tile label="Visitantes" value={datos.stats?.visitors.value ?? 0} />
            <Tile label="Visitas" value={datos.stats?.visits.value ?? 0} />
            <Tile label="Páginas vistas" value={datos.stats?.pageviews.value ?? 0} />
            <Tile label="Ahora mismo" value={datos.activos} />
          </div>

          <div className="mt-8 grid gap-8 sm:grid-cols-2">
            <section>
              <h2 className="mb-3 text-[11px] uppercase tracking-[0.2em] text-cream/40">Páginas más vistas</h2>
              <ul className="divide-y divide-dark-border border border-dark-border text-sm">
                {datos.topPaginas.slice(0, 10).map((p) => (
                  <li key={p.x} className="flex justify-between px-3 py-2 text-cream/70">
                    <span className="truncate">{p.x}</span>
                    <span className="text-cream/40">{p.y}</span>
                  </li>
                ))}
              </ul>
            </section>

            <section>
              <h2 className="mb-3 text-[11px] uppercase tracking-[0.2em] text-cream/40">
                Eventos (WhatsApp, pedidos, contacto)
              </h2>
              <ul className="divide-y divide-dark-border border border-dark-border text-sm">
                {datos.eventos.map((e) => (
                  <li key={e.x} className="flex justify-between px-3 py-2 text-cream/70">
                    <span className="truncate">{e.x}</span>
                    <span className="text-cream/40">{e.y}</span>
                  </li>
                ))}
                {datos.eventos.length === 0 && (
                  <li className="px-3 py-2 text-cream/30">Sin eventos en el período</li>
                )}
              </ul>
            </section>
          </div>
        </>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Verificar que compila**

Run: `npx tsc --noEmit`
Expected: sin errores nuevos en `src/app/admin/visitas/`.

- [ ] **Step 3: Commit**

```bash
git add src/app/admin/visitas/
git commit -m "feat(admin): página /admin/visitas — KPIs de Umami, solo dueño"
```

---

### Task 12: Nav y dashboard conscientes del rol

**Files:**
- Modify: `src/app/admin/layout.tsx`
- Modify: `src/components/AdminNav.tsx`
- Modify: `src/app/admin/page.tsx`

- [ ] **Step 1: `AdminLayout` pasa el rol a `AdminNav`**

```tsx
// src/app/admin/layout.tsx
import AdminNav from "@/components/AdminNav";
import { getSessionOrNull } from "@/lib/auth-guard";

export const dynamic = "force-dynamic";

export default async function AdminLayout({ children }: { children: React.ReactNode }) {
  const session = await getSessionOrNull();

  if (!session) {
    return <div className="min-h-screen bg-dark text-cream">{children}</div>;
  }

  return (
    <div className="min-h-screen bg-dark text-cream">
      <AdminNav esDueño={session.user.role === "dueño"} />
      <main>{children}</main>
    </div>
  );
}
```

- [ ] **Step 2: `AdminNav` muestra Usuarios/Visitas solo si `esDueño`**

```tsx
// src/components/AdminNav.tsx
import Link from "next/link";
import LogoutButton from "@/app/admin/LogoutButton";

export default function AdminNav({ esDueño }: { esDueño: boolean }) {
  return (
    <header className="sticky top-0 z-40 h-16 border-b border-dark-border bg-dark/95 backdrop-blur-md">
      <div className="mx-auto flex h-full max-w-5xl items-center justify-between px-6">
        <Link
          href="/admin"
          className="font-heading text-sm uppercase tracking-[0.15em] text-cream transition-colors hover:text-dorado"
        >
          🥩 Panel · Carnes de Mi Campo
        </Link>
        <div className="flex items-center gap-4">
          <Link
            href="/admin/productos"
            className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:text-dorado"
          >
            Productos
          </Link>
          <Link
            href="/admin/cortes"
            className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:text-dorado"
          >
            Cortes
          </Link>
          {esDueño && (
            <>
              <Link
                href="/admin/visitas"
                className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:text-dorado"
              >
                Visitas
              </Link>
              <Link
                href="/admin/usuarios"
                className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:text-dorado"
              >
                Usuarios
              </Link>
            </>
          )}
          <Link
            href="/"
            className="text-[11px] font-semibold uppercase tracking-[0.15em] text-cream/60 transition-colors hover:text-dorado"
          >
            Ver sitio ↗
          </Link>
          <LogoutButton />
        </div>
      </div>
    </header>
  );
}
```

- [ ] **Step 3: Dashboard `/admin` — activar las secciones y ocultarlas si no sos dueño**

```tsx
// src/app/admin/page.tsx
import Link from "next/link";
import { requireSesion } from "@/lib/auth-guard";

export const dynamic = "force-dynamic";

const secciones = [
  { href: "/admin/ofertas", titulo: "Ofertas", desc: "Carrusel de la semana", listo: true, soloDueño: false },
  { href: "/admin/productos", titulo: "Productos", desc: "Catálogo, fotos y cortes", listo: true, soloDueño: false },
  { href: "/admin/cortes", titulo: "Cortes", desc: "Zonas de la vaca", listo: true, soloDueño: false },
  { href: "/admin/visitas", titulo: "Visitas", desc: "Métricas del sitio (Umami)", listo: true, soloDueño: true },
  { href: "/admin/usuarios", titulo: "Usuarios", desc: "Crear, borrar, resetear contraseñas", listo: true, soloDueño: true },
  { href: "/admin/sucursales", titulo: "Sucursales", desc: "Direcciones y horarios", listo: false, soloDueño: false },
  { href: "/admin/nosotros", titulo: "Nosotros", desc: "Historia y valores", listo: false, soloDueño: false },
];

export default async function AdminDashboard() {
  const session = await requireSesion();
  const esDueño = session.user.role === "dueño";
  const visibles = secciones.filter((s) => !s.soloDueño || esDueño);

  return (
    <div className="mx-auto max-w-3xl px-6 py-10">
      <header className="mb-10 border-b border-dark-border pb-6">
        <div className="mb-3 h-[2px] w-10 bg-dorado" />
        <h1 className="font-display text-3xl text-cream">Panel Admin</h1>
        <p className="mt-1 text-[11px] uppercase tracking-[0.2em] text-cream/40">
          {session.user.email}
        </p>
      </header>

      <nav className="grid grid-cols-1 gap-4 sm:grid-cols-2">
        {visibles.map((s) =>
          s.listo ? (
            <Link
              key={s.href}
              href={s.href}
              className="group border border-dark-border bg-dark-card p-6 transition-colors hover:border-dorado"
            >
              <h2 className="font-heading text-xl text-cream transition-colors group-hover:text-dorado">
                {s.titulo}
              </h2>
              <p className="mt-1 text-sm text-cream/50">{s.desc}</p>
            </Link>
          ) : (
            <div
              key={s.href}
              className="cursor-not-allowed border border-dark-border/50 bg-dark-card/40 p-6"
              aria-disabled
            >
              <div className="flex items-center gap-2">
                <h2 className="font-heading text-xl text-cream/40">{s.titulo}</h2>
                <span className="rounded-full border border-cream/15 px-2 py-0.5 text-[9px] uppercase tracking-widest text-cream/40">
                  Próximamente
                </span>
              </div>
              <p className="mt-1 text-sm text-cream/30">{s.desc}</p>
            </div>
          ),
        )}
      </nav>
    </div>
  );
}
```

- [ ] **Step 4: Verificar que compila**

Run: `npx tsc --noEmit`
Expected: sin errores nuevos.

- [ ] **Step 5: Commit**

```bash
git add src/app/admin/layout.tsx src/components/AdminNav.tsx src/app/admin/page.tsx
git commit -m "feat(admin): nav y dashboard muestran Visitas/Usuarios solo al dueño"
```

---

### Task 13: Documentar las env vars nuevas

**Files:**
- Modify: `.env.example`

- [ ] **Step 1: Agregar el bloque de Umami**

Agregar al final de `.env.example`:

```
# Lectura de Umami para /admin/visitas — misma cuenta de solo lectura que ya usa panel.sbflows.com
# (ver Sardi/sbflows/.env). NO son NEXT_PUBLIC_*: quedan server-side, nunca viajan al navegador.
UMAMI_URL=
UMAMI_USER=
UMAMI_PASSWORD=
# Id del sitio de cdmc en Umami — está en la tabla sitios_cliente de sbflows (slug='cdmc').
UMAMI_WEBSITE_ID=
```

- [ ] **Step 2: Commit**

```bash
git add .env.example
git commit -m "docs(env): documentar UMAMI_URL/USER/PASSWORD/WEBSITE_ID"
```

---

### Task 14: Verificación final

- [ ] **Step 1: Suite completa**

Run: `npm run test`
Expected: todos los tests de `password`, `auth-guard`, `umami` en verde. Los que ya fallaban por
falta de Postgres local (ver sesión previa, puerto 5433 ocupado por `crm-db-1` de otro proyecto)
siguen fallando por lo mismo, no por este cambio — confirmar que la lista de archivos que fallan
es la misma que antes de este plan.

- [ ] **Step 2: Build completo**

Run: `npm run build`
Expected: `✓ Compiled successfully`, sin errores de TypeScript, y `/admin/usuarios` y
`/admin/visitas` aparecen en la tabla de rutas como `ƒ` (dinámicas).

- [ ] **Step 3: Checklist de deploy (fuera de este plan, es lo que corre Franco con `!`)**

1. `git push origin main`
2. DDL en el VPS (migración de Task 4) — `!`
3. `UPDATE "user" SET role = 'dueño' WHERE email = 'admin@cdmc.test';` — `!`
4. Agregar `UMAMI_URL`/`UMAMI_USER`/`UMAMI_PASSWORD`/`UMAMI_WEBSITE_ID` al `.env` de
   `/opt/cdmc-src` en el VPS (mismos valores que ya usa `sbflows`, más el `website_id` de cdmc)
5. Deploy normal: `git pull --ff-only && docker compose -f docker-compose.prod.yml build cdmc-app && docker compose -f docker-compose.prod.yml up -d cdmc-app`
6. Verificar: login como el dueño promovido → `/admin/usuarios` lista al menos ese usuario →
   crear un editor de prueba → loguearse con él → confirmar que NO ve "Usuarios" ni "Visitas" en
   el nav → `/admin/visitas` muestra números reales (o el mensaje de "no configurado" si las env
   vars quedaron vacías)
7. Borrar el usuario de prueba desde `/admin/usuarios`
