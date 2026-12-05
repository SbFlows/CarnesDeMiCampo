# Catálogo listo para publicar — todo menos la foto

**Fecha:** 9-ago-2026 · **Repo:** `cdmc-web` · **Estado del repo al escribir:** `main` @ `4e04411`

## Objetivo

Dejar el catálogo en un estado donde **el único trabajo pendiente para publicar un producto sea subirle la foto**. Hoy hay 217 productos en la base, 11 activos y 206 apagados: además de la foto les falta contenido, tienen datos mal mapeados y la grilla no aguanta el volumen. Cuando esto esté hecho, cargar una foto y prender el switch tiene que ser suficiente.

**Fuera de alcance:** el tratamiento visual del producto sin foto. Se descartó — el producto sin foto no se publica.

## Contexto

Cuatro investigaciones cerradas el 9-ago dejaron el material en `cdmc-web/docs/investigacion/`:

- `cortes-vacunos.json` — 41 cortes con zona, sinónimos, cocción, grasa y descripción escrita
- `cortes-vacunos-argentina.md` — el informe, con fuentes (IPCVA, INTA, MAGyP Ficha 29, ARGENFOODS, SENASA Res. 1128/99)
- `cerdo-aves-achuras-pescados.md` + `otras-familias.json` — las otras cuatro familias, con los artículos del Código Alimentario citados
- `PREGUNTAS-AL-CLIENTE.md` — lo que no se puede escribir sin preguntarle al carnicero

Todo dato en esos archivos está o citado o marcado `null`. **La regla es que ningún campo se completa por inferencia.**

## Modelo de datos — migración 0011

Seis columnas nuevas en `productos`, todas nullable:

| Columna | Tipo | Para qué |
|---|---|---|
| `sinonimos` | `jsonb` default `[]` | Nombres regionales. Un mendocino busca "palomita", no "colita de cuadril". Alimenta el buscador y se muestra como "también conocido como" |
| `porcion_g` | `integer` | Rinde por persona. 400 sin hueso / 500 con hueso, regla derivada — no es medición por corte |
| `con_hueso` | `boolean` | `null` cuando el corte se vende de las dos formas (garrón, aguja, falda, tapa de asado, brazuelo, matambre) |
| `coccion_tipo` | `text` | `seca_rapida` \| `lenta_humeda` \| `ambas`. El criterio argentino real es el **colágeno**, no la terneza (IPCVA + INTA, con cita textual) |
| `grasa_g_100g` | `numeric(4,1)` | Solo los 16 cortes que cubre ARGENFOODS. El resto queda `null` |
| `advertencia_legal` | `text` | El texto que la ficha **debe** mostrar por normativa |

No se agrega `color` ni `icono` a `categorias`: no hacen falta sin el placeholder.

### Por qué `advertencia_legal`

**Art. 249 del Código Alimentario:** un producto descongelado debe rotularse "descongelada" y "No recongelar", tiene vida útil máxima de 3 días y **está prohibido presentarlo como fresco**. El catálogo tiene **25 productos con variante `congelado`**. Es la única obligación legal que el sitio incumpliría hoy.

## Importador de contenido

`npm run importar:contenido`, hermano del que ya existe. Mismas dos reglas, que costaron caro de aprender:

1. **Completa, nunca reescribe.** Si el campo tiene algo, no se toca. Los 11 productos curados a mano y cualquier cosa que el cliente edite quedan intactos.
2. **Nunca activa nada.** La activación es un acto separado y manual.

Flags: `--dry-run`, `--solo="<categoría>"`.

**Matching**, en este orden: slug exacto → nombre exacto normalizado → sinónimo declarado en el JSON. Sin coincidencia, no se inventa: el producto se lista en un reporte de no-matcheados al final de la corrida. **El reporte es parte de la salida esperada, no un error.**

## Correcciones de datos

Van en la misma tanda porque son del mismo material:

| Qué | Hoy | Corrección | Fuente |
|---|---|---|---|
| `costeleta` | va a Asado de Tira | zona del **lomo** — en Mendoza costeleta = bife con hueso (lisa = angosto, veteada = ancho) | glosario MAGyP + tabla regional |
| `palomita` | va a paleta | **desambiguar**, no mover a ciegas: el glosario del MAGyP dice colita de cuadril (trasero) y la lámina del IPCVA dice palomita/chingolo (delantero). En Mendoza se entiende como colita de cuadril |
| *Morcilla val* / *Morcilla valenciana* | dos productos | fusionar — "val" es la abreviatura |
| *Lomo de cerdo* / *Solomillo de cerdo* | dos productos | fusionar — mismo corte según nomenclatura oficial |
| *Salmon blanco en rodajas* | — | la denominación oficial es **salmón de mar** (*Pseudopercis semifasciata*); no es salmón |
| *Calamar aletas* | — | no son rabas; las rabas son las anillas |

**Los 3 productos de gatuzo quedan como están.** El informe señala que la especie está en peligro crítico y que hubo campañas públicas argentinas pidiendo no consumirla. Es una decisión comercial del cliente, no nuestra: se le informa y él resuelve.

## La grilla a escala

Tres defectos que hoy no se notan con 11 productos activos y son graves con 217. Se arreglan ahora aunque la activación venga después, porque son la diferencia entre que cargar fotos sea suficiente o no.

1. **`ProductoCard.tsx:16` — `delay: index * 0.07`.** La card 200 aparece 14 segundos después de entrar en pantalla. Se capea el índice.
2. **`/productos` trae los 217 de una** (`queries.ts:80-85`, sin `limit`) y el filtro de categoría es de cliente, sin tocar la URL. Pasa a servidor con `searchParams`: la categoría más grande son 90 productos, no 217. Efecto lateral bueno: el filtro queda compartible por link e indexable.
3. **Viaja la fila completa** — `historia`, `coccion`, `proTip` y ahora los seis campos nuevos, para una card que solo muestra nombre, foto y badge. Se recorta el `select`.

## Activación

`npm run activar:catalogo -- --solo="<categoría>"`, con esta condición y sin excepciones:

> Se activa un producto **solo si tiene imagen y contenido mínimo** (descripción no vacía, y zona o método de cocción).

Sin imagen no se activa, aunque tenga todo el texto. El comando informa cuántos activó y cuántos quedaron afuera y por qué. **Es la herramienta que convierte "cargar 206 fotos" en un trabajo que termina**: el cliente sube fotos, se corre el comando, se publica lo que está completo.

## Structured data

La ficha hoy no emite ninguno (`grep application/ld+json` en `/producto/[slug]/` = 0). Se agrega `Product` **sin `offers`**.

Google tiene dos carriles: *merchant listings* para páginas donde se puede comprar, y *product snippets* para páginas donde no. Este sitio es literalmente la segunda definición. Sin `offers` el schema es válido, no hay rich result y **eso no es una penalización**: es un enhancement opcional al que el sitio no está anotado. El día que el cliente publique precios, se agrega `offers` sin rehacer nada.

**Prohibido** poner `price: 0` o un precio inventado: viola las políticas de datos estructurados, que exigen que el markup represente el contenido real de la página.

## Testing

- Lógica de matching del importador: slug, nombre normalizado, sinónimo, y el caso sin coincidencia (tests puros, sin DB)
- La regla de "completa, nunca reescribe": un producto con descripción propia no se toca
- La condición de activación: sin imagen no se activa aunque tenga contenido completo
- La query de catálogo por categoría devuelve solo esa categoría y solo los campos de la card
- Regresión: los 11 productos activos hoy siguen igual después de correr los dos importadores

## Criterios de aceptación

1. Los 217 productos tienen descripción propia, o figuran en el reporte de no-matcheados con su motivo
2. Los 25 productos congelados muestran la leyenda del art. 249
3. Ningún producto quedó activado por estos scripts
4. `/productos` con una categoría de 90 productos carga sin espera acumulada y sin traer las otras
5. Los 11 productos curados a mano siguen intactos
6. `PREGUNTAS-AL-CLIENTE.md` está listo para mandar
7. **El único pendiente para publicar cualquier producto es su foto**
