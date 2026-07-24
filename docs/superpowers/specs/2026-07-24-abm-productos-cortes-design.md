# Spec: ABM de productos + editor de cortes + vaca interactiva

**Fecha:** 2026-07-24
**Repo de implementación:** `~/Documentos/Sardi/liniersWebs/cdmc-web`
**Aprobado por Franco:** alcance completo, estrategia por etapas deployables.

## Contexto

El panel de admin hoy sólo administra ofertas. Los 14 productos se editan por base de
datos y los 10 cortes de la vaca están **hardcodeados** dentro de `CowDiagram.tsx`:
agregar "matambre" o corregir una zona exige tocar código.

Piezas que ya existen y se reutilizan:

- `CowDiagram` tiene `mode='selector'` documentado como modo admin (click selecciona,
  se resalta en dorado), con `selectedCut` y `onSelect`. Nunca se usó.
- `productos.cutId` existe en el schema; 4 de 14 productos lo tienen cargado.
- Pipeline de imágenes (sharp → WebP ≤200KB) y cropper de ofertas, reutilizables.
- Patrón de acciones + confirmación + borrado de archivos del disco, ya probado en ofertas.

## Objetivos

1. El cliente administra su catálogo solo: crear, editar y borrar productos con foto.
2. El cliente define **sus propios cortes** dibujándolos sobre la vaca y nombrándolos.
3. El visitante explora la vaca: toca una zona y ve qué productos salen de ahí.

## No-objetivos

- ABM de categorías (siguen fijas, se administran por base).
- Cambiar la silueta de la vaca (es el lienzo; CC0, no se toca).
- Dibujar cortes desde el celular (ver "Decisiones").
- Precios y carrito: fuera del proyecto por decisión previa.

## Modelo de datos

**Tabla nueva `cortes`:**

| Columna | Tipo | Notas |
|---|---|---|
| `id` | serial PK | |
| `slug` | text unique | derivado del nombre, estable |
| `nombre` | text not null | lo que ve el visitante ("Asado de tira") |
| `path` | text not null | forma dibujada, comandos `M/L/Z` sobre el viewBox `0 0 640 597` |
| `orden` | int not null default 0 | |
| `activo` | boolean not null default true | |
| `created_at` / `updated_at` | timestamp | |

**Semilla:** los **10** cortes actuales se copian tal cual desde `CowDiagram.tsx`:
`asado-de-tira`, `bife-de-chorizo`, `cogote`, `cuadril`, `entrana`, `lomo`, `ojo-de-bife`,
`paleta`, `pecho`, `vacio`. El sitio se ve igual desde el minuto cero.

**`productos`:** se agrega `corte_id integer references cortes(id) on delete set null`.
Los 4 `cut_id` existentes se migran por slug. `cut_id` queda en la tabla durante la
migración 0007 y se elimina en una 0008 posterior, recién después de verificar staging.

**`CowDiagram`** deja de contener las regiones: las recibe por props. La misma vaca
sirve para las tres pantallas (selector del panel, editor, exploración pública).

### Validación de formas (seguridad, no opcional)

El `path` viaja del navegador al servidor y luego se pinta en el SVG público. Antes de
persistir se valida en el servidor:

- Sólo comandos `M`, `L`, `Z` y números — nada de texto arbitrario.
- Entre 3 y 100 puntos.
- Coordenadas dentro del viewBox (`0 ≤ x ≤ 640`, `0 ≤ y ≤ 597`).

Un path que no cumple se rechaza con mensaje; nunca se guarda "por las dudas".

## Etapa 1 — ABM de productos

**Rutas:** `/admin/productos` (lista), `/admin/productos/nuevo`, `/admin/productos/[id]/editar`.

**Lista:** miniatura, nombre, categoría, corte asignado, destacado y activo como switches
(patrón `ToggleGrupoButton`), orden, y acciones editar/borrar como iconos al hover sobre
la fila — el mismo lenguaje visual que las placas de ofertas.

**Formulario:** foto (cropper **4:3**, el aspecto real de `ProductoCard`, + pipeline sharp
existente), nombre, slug autogenerado y editable, categoría (select de las 5 actuales),
badge, descripción, cocción, historia, pro tip, destacado, activo, orden.

**Métodos de cocción** (`metodos`, hoy un array que la ficha lista como chips): se editan
como etiquetas — un input donde cada valor se agrega con Enter y se quita con una ✕. No es
texto libre separado por comas, para que no se llene de variantes con y sin acento.

**Selector de corte:** `CowDiagram` en `mode='selector'`. Click en la zona → queda en
dorado. Incluye opción explícita "sin corte" (estado de 10 de los 14 productos hoy).

**Acciones:** `crearProducto`, `actualizarProducto`, `borrarProducto` (borra también la
imagen del disco), `toggleDestacado`, `toggleActivo`, `reordenarProductos`.

**Errores contemplados:** slug duplicado (mensaje claro, no 500), imagen que excede el
límite del server action (`bodySizeLimit` ya en 60mb), producto sin foto (la ficha ya
tolera `imagen` null).

## Etapa 2 — Editor de cortes

**Rutas:** `/admin/cortes` (lista), `/admin/cortes/nuevo`, `/admin/cortes/[id]/editar`.

**Lista:** cada corte con su zona dibujada en miniatura, nombre, activo, orden, editar/borrar.

**Editor (`EditorCortes.tsx`, client):** la vaca en grande, silueta de fondo atenuada, con
dos modos:

- **Dibujar:** cada click deja un punto; la forma se va viendo mientras se arma; se cierra
  con doble click o con el botón "Cerrar forma".
- **Corregir:** arrastrar cualquier punto, agregar un punto en el medio de un lado
  (click sobre el segmento), borrar el punto seleccionado (tecla Supr o botón).
- **Deshacer** el último punto o el último movimiento.

**Borrado de un corte:** avisa a cuántos productos afecta; esos productos quedan con
`corte_id = null`. Nunca se rompe una ficha.

**Guardado:** server action valida la forma (ver arriba) y persiste nombre + path + orden.

## Etapa 3 — Vaca interactiva pública

**Ubicación:** arriba del listado en `/productos`. La ficha de producto queda como hoy
(zona resaltada, sin interacción).

**Interacción:** hover resalta la zona (desktop) o tap (celular); al seleccionar se abre un
panel con el nombre del corte y los productos de esa zona, cada uno con foto y link a su
ficha. En celular el panel se abre debajo del diagrama.

**Zonas sin productos:** se dibujan atenuadas y no son clickeables, para no ofrecer
callejones sin salida.

**Query:** `getCortesConProductos()` — cortes activos con sus productos activos, en una
sola consulta, sin N+1.

## Decisiones tomadas

- **El editor de formas es sólo de escritorio.** Dibujar polígonos con el dedo es
  impreciso y frustra. Desde el celular se puede renombrar, activar y reordenar; el canvas
  muestra un aviso de que hay que entrar desde una computadora.
- **Relación por clave foránea, no por texto suelto.** Borrar un corte deja productos "sin
  corte" en lugar de dejar referencias colgadas.
- **Un producto tiene como máximo un corte.** Un corte puede tener varios productos.
- **`cut_id` se elimina en una migración aparte**, después de verificar staging, para poder
  volver atrás sin perder datos.

## Testing

Por etapa, con vitest (los tests de DB necesitan el Postgres de dev en el 5433):

- **Etapa 1:** alta con slug único, slug duplicado rechazado, edición, borrado que limpia
  la imagen del disco, toggles, asignación y quita de corte.
- **Etapa 2:** validador de formas (casos válidos, comandos prohibidos, menos de 3 puntos,
  coordenadas fuera del lienzo, exceso de puntos), CRUD de cortes, borrado que deja
  productos sin corte.
- **Etapa 3:** `getCortesConProductos` (sólo activos, agrupación correcta, cortes vacíos).

**Verificación por etapa:** tests verdes + `tsc` + QA visual de Franco + un deploy propio.

## Riesgos

- **Migraciones en el VPS:** el clasificador de auto-mode veta DDL remoto de forma
  intermitente. Franco corre los comandos por `!` siguiendo el flujo del SOP (psql + insert
  en el ledger de drizzle con el sha256 del `.sql`).
- **Precisión del dibujo:** un polígono de pocos puntos sobre una silueta detallada puede
  verse tosco. Mitigación: permitir agregar puntos en el medio de un lado y arrastrarlos.
- **Estimación:** etapa 1 ≈ 2 días, etapa 2 ≈ 2 días, etapa 3 ≈ 1 día. No entra para la
  demo del lunes 27; se implementa después.
