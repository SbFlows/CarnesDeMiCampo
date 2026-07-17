# Spec — Banner con alto ajustable + unificación banner/rotador

**Fecha:** 2026-07-16 · **Estado:** aprobado por Franco (brainstorming)
**Base:** feature layouts de ofertas por grupo (commit 96424e6, migración 0005). Código en repo `cdmc-web`.

## Alcance

Hoy el layout banner/rotador usa un marco fijo 16:9 en desktop. Una imagen tipo franja (ej. 1045×293, ≈3.6:1) entra con zoom-out pero deja mucho blur arriba/abajo y la sección igual ocupa el alto completo del 16:9. Se agrega un **alto ajustable por grupo** para que el marco (cropper y sección pública) coincida con el formato real del banner. Además se **unifican `banner` y `rotador` en un solo layout `banner`**: la rotación se deduce de la cantidad de placas.

**Decisiones cerradas (brainstorming):**
- Alto **libre** (slider, no formatos predefinidos), definido **una vez por grupo** — así un banner con varias placas nunca salta de altura al rotar.
- En celular se muestra **la misma franja a ancho completo** (misma imagen horizontal, más chica). Desaparece el doble recorte 9:16 opcional para estos grupos.
- Quedan **2 layouts**: `cards` (sin cambios) y `banner` (1 placa = fija; 2+ placas, máx 5 = rotan). El layout `rotador` se elimina y sus grupos existentes se migran a `banner`.
- Trade-off aceptado: los grupos banner existentes dejan de mostrar el recorte vertical 9:16 en celular (pasan a la horizontal a ancho completo). Contenido actual es de staging.

## 1. Modelo de datos (migración 0006)

- `grupos_oferta.alto_banner` (int, notNull, default `1080`): altura del lienzo desktop sobre ancho fijo 1920. Rango válido **320–1080** (franja ~6:1 hasta 16:9). Solo tiene efecto en layout `banner`.
- Data-fix en la misma migración: `UPDATE grupos_oferta SET layout='banner' WHERE layout='rotador'`.
- `src/lib/oferta-formatos.ts`: `LAYOUTS = ["cards","banner"]`, constantes `ALTO_BANNER_MIN/MAX/DEFAULT`, helper de aspecto (`1920 / alto`). `MAX_PLACAS_ROTADOR` pasa a `MAX_PLACAS_BANNER` (sigue en 5).

## 2. Admin — form del grupo

- Cuando el layout es `banner`, aparece el slider **"Alto del banner"** (320–1080, default 1080) con **preview en vivo**: un rectángulo que cambia de proporción + etiqueta del ratio aproximado (ej. "16:9", "≈4:1").
- Si se edita el alto de un grupo que ya tiene placas, se muestra un aviso: las placas existentes conviene re-recortarlas (mientras tanto se ven con fallback blur, ver §4).
- El select de layout queda con 2 opciones: "Tira de placas" y "Banner".

## 3. Admin — cropper de la placa (`MediaInput` / `GrupoMediaFields`)

- Para grupos `banner` queda **un solo recorte** con aspecto `1920 / alto_banner` del grupo elegido (desaparecen los tabs 16:9 / 9:16 y el recorte móvil opcional `mediaMovil`).
- Mismo comportamiento de encuadre actual: default `objectFit: cover` (llena el marco); con zoom-out la imagen entra completa y el sobrante se rellena con **fondo blur letterbox** (sharp genera `imagenH` a `1920×alto_banner`).
- La `imagen` canónica 9:16 se **auto-genera del mismo recorte** con letterbox blur (sin paso extra para el admin) — mantiene el invariante "`imagen` siempre existe en 9:16" y permite pasar el grupo a `cards` sin romper.
- El select de grupo en el form de oferta sigue mandando el modo del picker; ahora además pasa el alto del grupo.

## 4. Público (`OfertasBanner`)

- El marco pasa de `aspect-[9/16] sm:aspect-video` fijo a **`aspect-ratio: 1920 / alto_banner` dinámico en todas las pantallas** (mobile incluido: misma franja a ancho completo).
- Placa cuya `imagenH` no coincide con el aspecto del grupo (recortada antes de un cambio de alto, o sin versión horizontal) → se centra con **contain + fondo blur** (patrón fallback ya existente).
- Comportamiento por cantidad de placas (ya implementado, solo se unifica): 1 placa = banner fijo sin controles; 2+ = rotan con flechas + dots + swipe, autoplay solo desktop 6s (reglas Baymard actuales). Se elimina la rama/prop que distinguía rotador.

## 5. Testing

- Unit: validación/clamp de `alto_banner` (320–1080, default), helper de aspecto, normalización de layout (`rotador` → `banner`), etiqueta de ratio del slider.
- Integración: alta de placa en grupo banner con alto custom → `imagenH` sale `1920×alto` y `imagen` 9:16 letterbox; migración convierte grupos `rotador`.
- E2E manual en staging: grupo banner con alto ~535 (franja 3.6:1) + banner.jpeg → la home muestra la franja sin blur sobrante, misma franja en mobile; con 2 placas rota sin saltar de altura.

## Fuera de alcance

- Video en grupos banner (ya rechazado en la feature anterior; sigue solo imagen).
- Alto por placa o aspecto móvil propio (el alto es siempre del grupo, mismo en todas las pantallas).
- Alto ajustable para layout `cards` (sigue 9:16 fijo).
