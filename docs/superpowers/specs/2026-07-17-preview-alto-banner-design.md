# Spec — Preview realista del alto del banner (compu + celu)

**Fecha:** 2026-07-17 · **Estado:** aprobado por Franco (brainstorming con visual companion; mockup elegido: opción B v3, `.superpowers/brainstorm/1296484-1784309047/content/guia-alto-banner-v3.html`)
**Base:** feature banner con alto ajustable (spec 2026-07-16, en staging). Código en repo `cdmc-web`.

## Problema
El slider "Alto del banner" del form de grupo muestra un rectángulo suelto + un número (ej. "535") sin referencia: el admin no sabe cuánto va a ocupar el banner en la página real.

## Solución (cerrada en brainstorming)
Reemplazar el rectángulo de preview actual de `LayoutFields` por un **preview doble en contexto de pantalla**, movido por el mismo slider:

1. **Mockup notebook** (izquierda, flexible): marco de laptop con mini-página oscura adentro — barra de navegación ("CARNES DE MI CAMPO · Productos · Nosotros"), label "Ofertas", **franja del banner** (bloque destacado con borde dorado y texto "Tu banner"), label "Productos" y una fila de 4 mini-cards. El viewport interior es de alto fijo (representa "lo que se ve sin scrollear"); la franja escala `altoPx = anchoMockup × alto / 1920`.
2. **Mockup celular** (derecha, ~132px de marco, tamaño "v3 agrandado"): misma estructura (nav, Ofertas, franja, Productos, 2 filas de 2 mini-cards), franja con la misma fórmula sobre el ancho del teléfono.
3. **Textos de ocupación** debajo de cada dispositivo, en criollo, según la fracción `franja/viewport` del mockup:
   - Compu (fracción f): `f<0.28` → "una franja arriba de la pantalla" · `f<0.45` → "≈ un tercio de la pantalla" · `f<0.65` → "≈ media pantalla" · si no → "casi toda la pantalla". Prefijo "En la compu: ".
   - Celu (fracción f): `f<0.12` → "franja chica" · `f<0.2` → "franja mediana" · si no → "≈ un cuarto de pantalla". Prefijo "Celu: ".
4. **Se mantienen:** el chip de ratio (`etiquetaRatio(alto)` + valor numérico), el slider 320–1080 step 5 con su a11y (`aria-labelledby`/`aria-valuetext`), el hidden input cuando layout≠banner, y el aviso ámbar de re-encuadre cuando `tienePlacas`.

## Alcance técnico
- Solo `src/app/admin/ofertas/grupos/LayoutFields.tsx` (client component) + estilos Tailwind inline; sin cambios de datos ni server. Los mockups son wireframes CSS (sin imágenes).
- Los umbrales/textos de ocupación se implementan como funciones puras chicas dentro del componente (o módulo local), con constantes de viewport del mockup a la vista; no van a `oferta-formatos` (son detalle visual del admin, no dominio).
- Tests: la suite existente no cubre client components; alcanza `tsc` + build + verificación visual (los textos por umbral se pueden extraer a función pura exportada y testear si el implementador lo ve barato — opcional).

## Fuera de alcance
- Preview con la imagen real de una placa (queda como mejora futura si hace falta).
- Presets con nombre (opción C — descartada por ahora).
- Cambios en el cropper o en el público.
