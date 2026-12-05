# Plan: Refacción visual CDMC (pre-venta lunes 27-jul)

**Objetivo:** subir el resto del sitio al nivel del Hero/Manifesto. Demo de venta el lunes 27.
**Repo:** `~/Documentos/Sardi/liniersWebs/cdmc-web`. Un deploy por tanda aprobada.
**Aprobado por Franco:** plan completo T1→T4; imágenes IA solo hero + Nosotros.

## Diagnóstico (auditoría 21-jul)
1. 4 secciones seguidas mismo `bg-dark-soft` (Nosotros→Manifesto→Sucursales→Contacto); `cream` jamás usado de fondo.
2. Nosotros sin fotos — logo con anillos de relleno; stats `text-[8px]` ilegibles, CountUps sin lógica (1995→2006); JSX duplicado mobile/desktop.
3. Tipografía se desinfla tras el Hero (9.5rem → h2 `text-2xl` en Ofertas). Cormorant desaprovechada (h2 usan Playfair bold).
4. Componentes miniatura: placas ofertas 170px, cards producto 4:3 título `text-sm`, sucursales grid-cols-6 tipo planilla.
5. Sin sistema: eyebrow copiado 7×, ghost button 4×, ease redefinido 4×, 6 paddings de sección distintos.
6. Bugs contraste: nº sucursal `text-dark-border` invisible (`sucursales/[slug]/page.tsx:65`), Contacto `cream/45`, Footer `cream/15`. Emoji ⏱ en countdown.
7. Hero con foto Unsplash genérica (`Hero.tsx:15`).

## Dirección (investigación 21-jul)
- Referentes: Hawksmoor (tono + dorado solo en fotos), HG Walter (colecciones por ocasión), Flannery (copy sensorial), GOOD Meat (disciplina 3 colores). Vara local bajísima (Don Julio tiene web plana).
- Patrones: serif display oversized clamp, ritmo light/dark sistemático (2-3 fondos con intención, 1 sección crema), scroll-reveal sutil whileInView una vez, hover premium cards (scale-105 500ms), marquee tipográfico lento 1 uso, sección origen editorial asimétrica, dorado solo en reglas 1px/eyebrows/1 CTA, sticky CTA WhatsApp.
- Viejo/evitar: carrusel-hero con flechas, parallax fuerte, glassmorphism, dorado de relleno, emojis en headings, >2 familias tipográficas.
- Arte IA "low-key steakhouse editorial": luz lateral cinematográfica, fondos piedra/madera oscura, rim light en marmoleo, 85mm f/1.4, highlights cálidos → conectan con el dorado. MISMA receta de luz en todas.

## Tandas
- **T1 — Sistema:** `src/lib/motion.ts` (EASE compartido), `ui/Eyebrow`, `ui/GhostButton`, h2 unificado Cormorant italic clamp grande, escala única padding sección, fixes contraste + chau emoji. Sin cambios de layout.
- **T2 — Ritmo cromático:** alternancia sistemática de fondos con 1 sección crema (invertir contraste), dorado disciplinado.
- **T3 — Cirugía secciones:** Nosotros editorial (foto full-bleed, stats reales legibles, matar duplicación), Ofertas placas grandes + reveal, Productos cards 3:4 hover premium 6-8 items, Sucursales editorial, reveals en secciones muertas (usar skills motion-design + ui-ux-pro-max).
- **T4 — Imágenes + polish:** hero IA propio + fotos campo para Nosotros (SOLO esas, resto espera fotos reales), marquee, sticky WhatsApp, copy sensorial.

## Estado
- [x] T1 — deployada (fa01070): ui/{Eyebrow,GhostButton,SectionTitle} + lib/motion EASE, h2 Cormorant clamp, py-16/24, contrastes. QA Franco ok.
- [x] T2 — deployada (2523636). SIN sección crema: Franco vetó el contraste claro. Alternancia sutil dark↔dark-soft: Ofertas/Nosotros dark, Productos dark-soft (quiebre), Contacto dark+filete dorado. Se descartó el andamiaje de tone props del agente (código muerto sin sección clara). QA local Franco ok, staging 200.
- [ ] T3  - [ ] T4 (imágenes ya generadas: scratchpad/hero_tomahawk.png + campo_angus.png, 2688×1520)
- Verificación por tanda: 55 tests verdes + tsc + QA visual Franco antes de deploy.
- Gotcha: screenshots vía Chrome MCP fallan en staging (CDP timeout por mapa WebGL) — QA visual manual o dev local.
- Gotcha deploy (21-jul): el clasificador auto-mode HOY bloqueó el redeploy-sin-DDL encadenado por SSH (git pull && compose build && up) — contradice memory viejo. Franco lo corrió con `!`.
