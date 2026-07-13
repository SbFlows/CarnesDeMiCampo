# Spec — Grupos de ofertas con countdown

**Fecha:** 2026-07-12 · **Estado:** aprobado por Franco (brainstorming)
**Base:** feature nueva sobre el ABM de ofertas ya existente (Fase 3A).

## Alcance
Agrupar las ofertas por período (ej. "Oferta del día", "Fin de semana", "Oferta semanal"), donde **la vigencia y el countdown viven en el grupo**, no en cada placa. En la landing, cada grupo vigente se muestra como una sub-sección propia con su título, su countdown en vivo y su carrusel.

**Decisiones cerradas (brainstorming):**
- Grupo = nombre + fecha de fin propia; las ofertas pertenecen a un grupo y se muestran mientras el grupo esté vigente.
- Landing: una sub-sección por grupo (título + countdown + carrusel).
- **Sin migración**: las ofertas de prueba actuales (sin grupo) se descartan; arrancamos limpio.

## 1. Modelo de datos

**Tabla nueva `grupos_oferta`:**
- `id`, `nombre` (text), `vigente_desde` (timestamp, nullable — para pre-cargar), `vigente_hasta` (timestamp, notNull), `orden` (int, default 0), `activo` (bool, default true), `created_at`.

**Cambio en `ofertas`:**
- Agregar `grupo_id` (FK → `grupos_oferta.id`).
- Los campos `vigente_desde` / `vigente_hasta` de `ofertas` **quedan en desuso** (la vigencia la manda el grupo). Se dejan nullable, no se usan en la lógica nueva. No se hace migración de datos; las ofertas sin grupo no se muestran.

**Query de vigencia:** un grupo está vigente si `activo AND vigente_hasta >= now() AND (vigente_desde IS NULL OR vigente_desde <= now())`. Una oferta se muestra si su grupo está vigente y la oferta está activa.

## 2. Landing (sub-sección por grupo)

La sección de ofertas (2da, tras el hero) renderiza **una sub-sección por cada grupo vigente que tenga ≥1 oferta activa**, ordenadas por `grupos_oferta.orden`:
- Encabezado: nombre del grupo + **countdown en vivo** hasta `vigente_hasta`.
- Carrusel horizontal de las placas del grupo (9:16, la `destacada` primera, mismo componente actual `OfertasCarousel`).

Si no hay ningún grupo vigente con ofertas, la sección entera se oculta (como hoy).

## 3. Countdown (componente client)

- Tickea en vivo (setInterval 1s), calculando el restante hasta `vigente_hasta` del grupo.
- Formato adaptativo: **> 1 día** → `2d 06h 32m`; **< 1 día** → `06:32:10` (hh:mm:ss).
- Al llegar a 0, ese grupo se oculta client-side (y en el próximo request server-side ya no viene, por `force-dynamic`).
- El server pasa `vigenteHasta` (ISO) como prop; el cálculo es client (evita desfase de zona horaria del server).

## 4. Panel admin

**Gestión de grupos** (`/admin/ofertas/grupos` o sección dentro de `/admin/ofertas`):
- Listar grupos con su estado (vigente/vencido) y cantidad de ofertas.
- Crear/editar: nombre, `vigente_desde` (opcional), `vigente_hasta`, orden, activo.
- Borrar grupo: borra en cascada las ofertas del grupo (y sus archivos de `/uploads`), con confirmación clara que avisa cuántas placas se van a eliminar.

**Formulario de oferta (alta/edición):**
- Se **reemplazan los campos de vigencia por-oferta** por un **selector de grupo** (desplegable de grupos activos) — obligatorio.
- El resto igual: imagen/video (con cropper + ajustar encuadre), destacada, orden.
- Atajo deseable: link "＋ Nuevo grupo" desde el form si no existe el grupo que necesitan.

## 5. Testing
- Unit: lógica de vigencia de grupo (`grupoVigente`), formateo del countdown (`formatearRestante`: >1d vs <1d, 0/negativo).
- Integración (queries): `getGruposVigentesConOfertas` trae solo grupos vigentes con ofertas, ordenados; ofertas sin grupo o de grupo vencido no aparecen.
- E2E manual en staging: crear 2 grupos con vencimientos distintos + placas → la home muestra 2 sub-secciones con countdowns independientes.

## Fuera de alcance
- Ofertas con fecha propia distinta a la del grupo (la vigencia es siempre del grupo).
- Grupos automáticos por fecha calculada (todos son manuales, con su fecha).
- Notificaciones/recordatorios de vencimiento.
