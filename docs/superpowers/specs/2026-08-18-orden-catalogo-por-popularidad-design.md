# Orden del catálogo por popularidad (cdmc-web)

**Fecha:** 2026-08-18
**Proyecto real:** `liniersWebs/cdmc-web` (esta spec vive en CarnesDeMiCampo por convención de bitácora del cliente)

## Objetivo
Reordenar el catálogo público (`/productos`) para que los cortes más vendidos aparezcan primero,
intercalando cortes premium, y marcar los más elegidos con un badge visual. Aplica tanto a la
vista "Todos" como a cada filtro de categoría.

## Por qué no hace falta código nuevo
El schema ya tiene lo necesario:
- `productos.orden` (integer): define el orden de "Todos". El filtro de categoría en
  `CatalogoClient.tsx` solo filtra por `categoriaId`, no reordena — un único `orden` global
  alcanza para que también quede correcto dentro de cada categoría.
- `productos.badge` (text): ya se renderiza en `ProductoCard.tsx` como pill dorada. Hoy solo
  `tapa-de-asado` y `bife-de-chorizo` tienen `badge = 'Premium'`.

No hay tabla de ventas ni de stock (confirmado en sesiones previas). El pedido va por WhatsApp,
sin confirmación de venta en el sistema. Los eventos de Umami sobre pedidos (`propsPedido` en
`src/lib/analytics.ts`) existen pero el catálogo con fotos reales recién se completó hoy
(18-ago), así que no hay volumen de datos confiable todavía.

## Decisión: curación manual
Franco/el cliente define el ranking a mano, basado en el conocimiento real del negocio (años de
venta física), no en analítica web todavía inmadura. Cubre los 198 productos activos, no solo
un top N — se prioriza el orden completo, incluida la cola.

## Mecanismo de entrega
Se generó `cdmc-web/orden-productos-borrador.txt`: los 198 productos activos, agrupados por
categoría actual solo como referencia visual (formato `slug — Nombre`), con instrucciones en el
encabezado. Franco reordena las líneas libremente (puede mover un producto entre categorías si
quiere) y avisa cuando está listo. El orden final de arriba a abajo, ignorando los títulos `##`,
es la secuencia que se aplica.

Se señaló en el archivo — sin actuar sobre eso ahora, es aparte de este pedido — que existen 4
pares de categorías duplicadas por una migración vieja (Vacuno/Carne vacuna, Cerdo/Cerdo y
cordero, Pollo/Aves, Embutidos/Achuras y embutidos), porque afecta directamente a cómo se ven
los filtros de categoría que este pedido toca.

## Aplicación
1. Con la lista final, se asigna `orden` secuencial (1, 2, 3…) por posición.
2. Los primeros 5 productos del orden final reciben `badge = 'Más elegido'`, **salvo** que ya
   tengan `badge = 'Premium'` (tapa-de-asado, bife-de-chorizo) — esos se mantienen como están,
   no se pisan entre sí.
3. Se aplica primero en la DB local (`cdmc-web-db-1`, puerto 5433), se verifica ahí.
4. Deploy a producción (VPS) con el mismo patrón usado en el deploy de fotos del mismo día:
   backup (`pg_dump`) → aplicar SQL → verificar. La DB del VPS la aplica Franco vía `!`.
5. Verificación post-deploy: un par de categorías de ejemplo en `cdmc.sbflows.com/productos`
   muestran el nuevo orden, y las 5 (o menos) cards con "Más elegido" se ven correctas.

## Fuera de alcance
- No se toca el home ("Selección destacada", campo `destacado` — es un concepto aparte).
- No se arregla la duplicación de categorías (solo se señala).
- No se escribe código: es 100% un cambio de datos.
