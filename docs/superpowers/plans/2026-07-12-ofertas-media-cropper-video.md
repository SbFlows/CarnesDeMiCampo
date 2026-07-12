# Ofertas: editor de recorte + video (ffmpeg) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`).

**Goal:** Subir la calidad del ABM de ofertas: (1) botón X para quitar el archivo, (2) editor de recorte (drag+zoom) que encuadra imágenes en 9:16 con sharp, (3) soporte de video (mp4/webm) normalizado/comprimido a 9:16 con ffmpeg + poster, mostrado en loop muteado.

**Architecture:** El picker de media (client) detecta imagen vs video. Imagen → cropper 9:16 (react-easy-crop) que produce `croppedAreaPixels`; se envían el archivo original + las coords y **sharp** hace `extract`+resize+webp ≤200 KB. Video → preview con X; el archivo va al server y **ffmpeg** hace scale+crop a 1080×1920, comprime (H.264, sin audio), y extrae un poster webp. La tabla `ofertas` gana `tipo` ('imagen'|'video') y `poster`. El carrusel público y el preview admin renderizan `<video loop muted autoplay playsinline>` o `<img>` según `tipo`.

**Tech Stack:** Next 16.2 Server Actions, sharp 0.35 (ya), react-easy-crop, ffmpeg (binario en el contenedor, invocado por `child_process`), Drizzle.
**Repo:** `/home/karim/Documentos/Sardi/liniersWebs/cdmc-web`. DB dev :5433. Admin `admin@cdmc.test`/`CarnesStaging2026`.
**Base:** Fase 3A (ABM ofertas) ya vivo. Este plan lo mejora.

---

### Task 1: Schema — `tipo` + `poster` en ofertas

**Files:** Modify `src/db/schema.ts`; migración drizzle; Modify `src/db/queries.ts` (tipos siguen inferidos).

- [ ] **Step 1: Agregar columnas**

En `src/db/schema.ts`, tabla `ofertas`, agregar:
```ts
  tipo: text("tipo").notNull().default("imagen"), // 'imagen' | 'video'
  poster: text("poster"), // URL del poster (solo video)
```

- [ ] **Step 2: Generar y aplicar migración (local)**

Run: `npx drizzle-kit generate && npx drizzle-kit migrate` (contra DB local :5433).
Expected: nueva migración; `\d ofertas` muestra `tipo` y `poster`. Registrar el archivo de migración (va al repo, se aplica en staging en Task 5).

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat(db): ofertas.tipo + ofertas.poster (imagen/video)"
```

### Task 2: Pipeline de media (sharp crop + ffmpeg video)

**Files:** Modify `src/lib/uploads.ts`; Create `src/lib/video.ts`; Modify `Dockerfile` (ffmpeg); Test `src/lib/__tests__/uploads.test.ts` (crop), `src/lib/__tests__/video.test.ts` (condicional a ffmpeg).

- [ ] **Step 1: sharp con recorte por coords**

Agregar a `src/lib/uploads.ts`:
```ts
export interface Crop { x: number; y: number; width: number; height: number; }

export async function guardarImagenRecortada(input: Buffer, crop?: Crop): Promise<string> {
  const dir = uploadsDir();
  await fs.mkdir(dir, { recursive: true });
  let pipe = sharp(input).rotate();
  if (crop && crop.width > 0 && crop.height > 0) {
    pipe = pipe.extract({
      left: Math.max(0, Math.round(crop.x)),
      top: Math.max(0, Math.round(crop.y)),
      width: Math.round(crop.width),
      height: Math.round(crop.height),
    });
  }
  // encuadrar a 9:16 máx 1080x1920, WebP <=200KB
  const resized = pipe.resize({ width: 1080, height: 1920, fit: "cover", position: "centre" });
  const out = await comprimirWebp(resized, 200 * 1024);
  const name = `${randomUUID()}.webp`;
  await fs.writeFile(path.join(dir, name), out);
  return `/uploads/${name}`;
}
```
Refactorizar el loop de calidad existente a un helper `comprimirWebp(sharpInstance, limitBytes)` reutilizable (usá `.clone().webp({quality:q})` iterando 80→35). `procesarImagen`/`guardarImagen` siguen existiendo (compatibilidad).

- [ ] **Step 2: Test del crop (falla → pasa)**

Agregar a `uploads.test.ts`: imagen sintética 2000×2000 + crop `{x:0,y:0,width:1080,height:1920}` (recortá dentro de rango) → `guardarImagenRecortada` (mockeá/usá un dir temp vía `UPLOADS_DIR`) → el archivo resultante es webp, ratio ~9:16 (width/height ≈ 0.5625), ≤200 KB. TDD: correr, ver fallar, implementar, ver pasar.
Nota: para no depender del filesystem real, testeá `comprimirWebp` + un sharp con `.extract().resize({...,fit:cover})` produciendo el buffer 9:16; el guardado a disco puede verificarse aparte con un `UPLOADS_DIR` temporal.

- [ ] **Step 3: Pipeline de video con ffmpeg**

`src/lib/video.ts`:
```ts
import { spawn } from "node:child_process";
import { promises as fs } from "node:fs";
import path from "node:path";
import os from "node:os";
import { randomUUID } from "node:crypto";
import { uploadsDir } from "./uploads";

function run(cmd: string, args: string[]): Promise<void> {
  return new Promise((res, rej) => {
    const p = spawn(cmd, args, { stdio: ["ignore", "ignore", "pipe"] });
    let err = "";
    p.stderr.on("data", (d) => (err += d));
    p.on("close", (code) => (code === 0 ? res() : rej(new Error(`ffmpeg ${code}: ${err.slice(-500)}`))));
    p.on("error", rej);
  });
}

// normaliza a 1080x1920 (cover, center), H.264, sin audio, comprimido; devuelve { video, poster } URLs
export async function guardarVideo(input: Buffer): Promise<{ video: string; poster: string }> {
  const dir = uploadsDir();
  await fs.mkdir(dir, { recursive: true });
  const tmp = path.join(os.tmpdir(), `in-${randomUUID()}`);
  await fs.writeFile(tmp, input);
  const vname = `${randomUUID()}.mp4`;
  const pname = `${randomUUID()}.webp`;
  const vf = "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30";
  try {
    await run("ffmpeg", ["-y", "-i", tmp, "-vf", vf, "-an", "-c:v", "libx264", "-preset", "veryfast",
      "-crf", "28", "-movflags", "+faststart", "-t", "30", path.join(dir, vname)]);
    await run("ffmpeg", ["-y", "-i", path.join(dir, vname), "-frames:v", "1", "-q:v", "3", path.join(dir, pname)]);
    return { video: `/uploads/${vname}`, poster: `/uploads/${pname}` };
  } finally {
    await fs.rm(tmp, { force: true });
  }
}

export async function ffmpegDisponible(): Promise<boolean> {
  try { await run("ffmpeg", ["-version"]); return true; } catch { return false; }
}
```
(Cap de 30s por oferta con `-t 30`; ajustable.)

- [ ] **Step 4: Test de video (condicional)**

`src/lib/__tests__/video.test.ts`: si `ffmpegDisponible()` es false, `it.skip`; si está, generar un video sintético corto con ffmpeg (`testsrc`), pasarlo por `guardarVideo`, verificar que el mp4 sale 1080×1920 (ffprobe o leer metadata) y que el poster webp existe. Limpiar archivos.

- [ ] **Step 5: ffmpeg en el Docker runner**

En `Dockerfile`, stage `runner`, antes del `USER nextjs`:
```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg && rm -rf /var/lib/apt/lists/*
```

- [ ] **Step 6: Build + test + commit**

Run: `npm run build && npx tsc --noEmit && npm test`.
```bash
git add -A && git commit -m "feat(media): sharp crop por coords + pipeline de video ffmpeg (9:16 + poster)"
```

### Task 3: Picker de media (X + cropper + video preview)

**Files:** `npm i react-easy-crop`; Rewrite `src/app/admin/ofertas/ImageDropInput.tsx` → `MediaInput.tsx`.

- [ ] **Step 1: Instalar cropper**

Run: `npm i react-easy-crop`.

- [ ] **Step 2: Componente MediaInput (client)**

Reescribir el picker (`src/app/admin/ofertas/MediaInput.tsx`, `'use client'`):
- Drop/seleccionar archivo → detectar `file.type.startsWith("video/")`.
- **Imagen:** mostrar `<Cropper>` de react-easy-crop en marco **9:16** (`aspect={9/16}`), con drag + zoom (slider). `onCropComplete` guarda `croppedAreaPixels` en estado y en inputs hidden (`cropX/cropY/cropW/cropH`). Setear `tipo=imagen` en un input hidden.
- **Video:** mostrar `<video controls>` con el objectURL; `tipo=video`; sin cropper (el server auto-encuadra).
- **X para quitar:** botón que limpia el archivo (resetea el file input vía DataTransfer vacío), el objectURL, el cropper y los hidden. Vuelve al estado "arrastrá una imagen o video".
- Mantener el input file real (name `media`) sincronizado por DataTransfer para que entre en el FormData.
- Aceptar `accept="image/*,video/mp4,video/webm"`. Validar tamaño client-side (ej. imagen ≤10MB, video ≤50MB) con mensaje.

- [ ] **Step 3: Build + commit**

Run: `npm run build && npx tsc --noEmit`.
```bash
git add -A && git commit -m "feat(admin): MediaInput con cropper 9:16 (drag+zoom), preview de video y botón X"
```

### Task 4: Wiring — action + carrusel/preview render video|imagen

**Files:** Modify `src/app/admin/ofertas/actions.ts`, `nueva/page.tsx`, `OfertasAdmin.tsx`, `src/components/OfertasCarousel.tsx`; posible `src/components/OfertaMedia.tsx` (helper de render).

- [ ] **Step 1: `crearOferta` maneja imagen/video**

En `actions.ts`, `crearOferta`: leer `tipo` del FormData. El input file ahora se llama `media`.
- `tipo==="video"`: `const { video, poster } = await guardarVideo(buf); insert {imagen: video, poster, tipo: "video", ...}`.
- else (imagen): leer coords `cropX/Y/W/H` (números, opcionales); `const imagen = await guardarImagenRecortada(buf, crop); insert {imagen, tipo: "imagen", ...}`.
Mantener `requireAdmin()` y `revalidatePath`.

- [ ] **Step 2: Componente de render de media**

`src/components/OfertaMedia.tsx` (client si video con autoplay): recibe `{tipo, imagen, poster, titulo}`. Si `tipo==="video"`: `<video src={imagen} poster={poster ?? undefined} loop muted autoPlay playsInline className="h-full w-full object-cover" />`. Si imagen: `<img src={imagen} alt={titulo ?? ""} className="h-full w-full object-cover" />`.

- [ ] **Step 3: Usar OfertaMedia en carrusel público y preview admin**

En `src/components/OfertasCarousel.tsx` (público) y en `OfertasAdmin.tsx` (preview + listado), reemplazar el `<img>` directo por `<OfertaMedia .../>`. Cards siguen `aspect-[9/16]`.

- [ ] **Step 4: Verificación end-to-end local + build + commit**

Con `npm run dev` + login: (a) subir imagen NO 9:16 → cropper → encuadrar → publicar → card 9:16 correcta, webp ≤200KB, sin recorte feo; (b) subir video corto → se guarda mp4 1080×1920 + poster → se ve en loop muteado en home y admin; (c) X limpia el picker. `npm run build && npx tsc --noEmit && npm test`.
```bash
git add -A && git commit -m "feat(ofertas): alta y render de imagen (recortada) o video (loop) en carrusel y admin"
```

### Task 5: Deploy a staging (coordinador)

- [ ] **Step 1: Push + migración en staging**

`git push`. Migración (nueva columna) por túnel SSH a `cdmc-db` + `drizzle-kit migrate` ANTES del redeploy.

- [ ] **Step 2: Redeploy (rebuild con ffmpeg) cuidando n8n**

```bash
ssh ... 'cd /opt/cdmc-src && git pull && docker compose -f docker-compose.prod.yml up -d --build'
```
(El build ahora instala ffmpeg → tarda un poco más.) Confirmar `chown 999:999 /opt/cdmc/uploads` sigue OK.

- [ ] **Step 3: Verificar en prod**

- ffmpeg en el contenedor: `docker exec cdmc-app ffmpeg -version | head -1`.
- Login admin → subir imagen con cropper → aparece 9:16 en home; subir video → loop muteado + poster; X funciona.
- Imagen ≤200KB webp; video mp4 servido por `/uploads/`. n8n intacto.

---

## Criterio de cierre

- [x] X quita el archivo del picker
- [x] Cropper 9:16 (drag+zoom) para imágenes → recorte con sharp, webp ≤200KB, sin deformar
- [x] Video mp4/webm → ffmpeg 5.1.9 normaliza a 1080×1920 + comprime + poster; loop muteado 9:16
- [x] Carrusel público y preview admin renderizan imagen o video según `tipo`
- [x] Migración aplicada en staging; ffmpeg en el contenedor; n8n intacto
- [x] `npm test` verde (23 tests)

**COMPLETO (2026-07-12).** Bugs solo-en-prod detectados y corregidos: (1) permiso de escritura del volumen (chown 999:999); (2) el route `/uploads` servía video como `application/octet-stream` → content-type `video/mp4|webm` + range requests (206) para iOS; (3) **publicar daba error de servidor** (`Body exceeded 1 MB limit`, digest E394) → Server Actions tienen límite 1 MB por defecto; subido a 60 MB en `next.config.ts` (`experimental.serverActions.bodySizeLimit`).

**Follow-up (mismo día):** feedback del cliente — el cropper no dejaba alejar (minZoom 1). Agregado zoom-out (`minZoom 0.4`, `restrictPosition false`, `objectFit contain`) + `guardarImagenRecortada` reescrito para componer sobre fondo difuminado (letterbox estilo historia IG, honra WYSIWYG) — verificado en prod (crop fuera de la imagen → 1080×1920 sin throw). Cards del carrusel agrandadas. 25 tests.
