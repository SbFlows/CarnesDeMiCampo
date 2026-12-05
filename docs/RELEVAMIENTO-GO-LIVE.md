# Relevamiento para el lanzamiento — Carnes de mi Campo

**Fecha:** 9-ago-2026 · **Medido sobre:** https://cdmc.sbflows.com (staging) y el repo `cdmc-web` en `main` @ `4e04411`

Todo lo que dice "medido" en este documento se verificó hoy con `curl`, contra la base del VPS o leyendo el código. Lo que no se pudo verificar está marcado como tal.

---

## 1. Dónde estamos parados (medido hoy)

| Qué | Estado |
|---|---|
| Productos en la base | **217** |
| Visibles en el sitio | **11** |
| Apagados esperando contenido | **206** |
| Productos sin foto | **206** (los mismos) |
| Fotos propias entre los visibles | **0 de 11** — 9 Unsplash · 1 Supabase muerto · 1 hotlink a otro comercio |
| Open Graph / Twitter / canonical | **0 etiquetas** |
| Peso de `hero.mp4` | **3,68 MB** |
| `/productos` | 55,8 KB con 11 productos · sin paginación |
| Sitemap | 19 URLs |
| `robots.txt` | `Disallow: /` — correcto para staging, **hay que invertirlo al lanzar** |
| Los 6 sitios del VPS | todos en 200 |

Distribución del catálogo:

| Categoría | Productos | Activos |
|---|---|---|
| Carne vacuna | 90 | 7 |
| Cerdo y cordero | 53 | 1 |
| Achuras y embutidos | 38 | 2 |
| Aves | 19 | 1 |
| Pescados y mariscos | 17 | 0 |

---

## 2. Bloqueantes duros — sin esto no se lanza

### 2.1 El catálogo se ve vacío
206 de 217 productos están apagados. Un visitante que entra hoy ve 11 cortes: no parece una carnicería con 6 sucursales. **Es el trabajo principal de esta semana** y tiene diseño propio (ficha sin foto + contenido investigado).

### 2.2 La grilla no aguanta 217 productos
Tres defectos que hoy no se notan con 11 y son graves con 217. Los tres son de código, no dependen de nadie:

- **`ProductoCard.tsx:16` — `delay: index * 0.07`.** La card 200 aparece **14 segundos** después de entrar en pantalla. El visitante ve huecos y se va.
- **`/productos` trae todo de una** (`queries.ts:80-85`, sin `limit`). La fila completa de cada producto viaja dos veces al navegador (HTML + payload de React), con historia, cocción y pro-tip incluidos. Con las fichas ya redactadas se va a varios cientos de KB.
- **Cambiar de categoría remonta la grilla entera** (`AnimatePresence mode="wait"`), así que la espera se paga de nuevo en cada clic del filtro.

### 2.3 No hay forma de encender 206 productos
El toggle "Visible" es fila por fila (`admin/productos/page.tsx:62-69`) y el importador los deja apagados a propósito. Hoy son **206 clics**. Hace falta una acción masiva o una flag en el importador.

### 2.4 Ninguna foto de producto es del cliente
Medido el 9-ago sobre `/productos` de staging: de los 11 productos visibles, **los 11 tienen foto ajena**. 9 son hotlink a Unsplash, 1 al Supabase del proyecto viejo (ya no resuelve) y **1 —el Matambre— es hotlink a `motegreenmarket.com.ar`, el sitio de otro comercio**. Esa última es la más urgente: además de depender de un servidor de terceros, estamos publicando la foto de otra tienda.

> Corrige lo anotado el 8-ago ("solo Matambre tiene foto propia"): esa foto tampoco era propia. **Fotos propias de producto hoy: cero.**

El fondo del Hero también es Unsplash (`Hero.tsx:17`).

### 2.5 Compartir el link por WhatsApp no muestra nada
**Cero etiquetas Open Graph.** El canal del negocio es WhatsApp: hoy, cuando alguien pasa el link, sale la URL pelada sin imagen ni título. Es la mejora de mayor impacto por menor esfuerzo de toda la lista.

### 2.6 Los WhatsApp son el número de demo
`src/lib/site.ts:3` → `WA_BASE = "5492612342674"`. Los de cada sucursal están en la base y **no se verificaron** (pendiente). Si se lanza así, los pedidos van a un teléfono que no es del cliente.

### 2.7 Build de producción
Hay que pasar `NEXT_PUBLIC_SITE_URL=<dominio real>` y `NEXT_PUBLIC_ENV=production` como **build args** (se hornean en el build, no en runtime). Sin esto el sitio queda apuntando a staging y con `noindex`.

---

## 3. Debería estar, pero no frena el lanzamiento

- **`hero.mp4` de 3,68 MB** — 88 % del peso de la home, y el celular se lo baja entero. Bajarlo a ~854×480 y 10-12 s lo deja en 300-600 KB. Receta en `plans/2026-08-02-remediacion-auditoria.md`.
- **Dos `<h1>` en la home** y ninguno describe el negocio ("Carnes" y "de mi Campo.", partido por la animación).
- **26 de 80 textos no llegan al contraste AA.** Los peores: "Nuestro campo" 1,79:1, "Teléfono" 2,5:1. Requiere tu OK: subir opacidades cambia el look que venís ajustando.
- **Placas de oferta con `alt=""`** — con lector de pantalla la oferta no existe.
- **Colores del manual de marca** — sin empezar. Falta tu decisión sobre verde / bordó / dorado.
- **Logo vectorial** — bloqueado por el cliente. Hoy `logo.png` es 1024×983 y se ve borroso en pantallas grandes.
- **Basura en `public/`** — SVGs del scaffold de Next y `corte.webp` huérfana (160 KB).

---

## 4. Depende del cliente

| Qué | Para qué | Bloquea |
|---|---|---|
| Números de WhatsApp de las 6 sucursales | que los pedidos lleguen | **Sí** |
| Fotos propias (aunque sea de los cortes principales) | reemplazar Unsplash y el Hero | **Sí** |
| Logo vectorial (`.ai`/`.eps`/`.svg`) | que no se vea borroso | No, pero se nota |
| Acceso DonWeb + confirmar si hay mails en el dominio (MX) | apuntar el dominio real sin cortarle el mail | **Sí** |
| Validación del contenido de las fichas | que no diga una barbaridad sobre un corte | **Sí**, por tandas |
| Decisión sobre el sitio viejo | reparar el WordPress vs. reemplazarlo por este | **Sí** |

### 🔴 Urgente y aparte: el sitio viejo está publicando spam

Verificado hoy: `carnesdemicampo.com.ar` responde 200 y su home tiene **57 links a páginas de casinos en alemán** alojadas en el dominio del cliente, más un bloque "Actualités récentes" en francés. En julio se restauró el núcleo de WordPress —eso arregló los **archivos**— pero **los posts inyectados quedaron en la base de datos**.

Cada día que sigue online, Google indexa más páginas de casino bajo el nombre del cliente. No frena el lanzamiento de este sitio, pero **es la marca del cliente la que está publicando eso**, y hay que avisarle. La limpieza es por SQL sobre `wp_posts`, no por el file manager.

---

## 4 bis. Legal — la vidriera sin precios está bien, con tres recaudos

> No es asesoramiento legal. Para una decisión con consecuencias sancionatorias, consultar a un matriculado en Mendoza.

**La decisión de no publicar precios es la correcta, y el riesgo mayor es el inverso del que uno imagina.** Resumen de la investigación:

- **La Resolución 7/2002 de exhibición de precios está derogada** desde enero de 2025 (Res. 4/2025, art. 6°). La norma vigente está redactada en términos físicos: habla de artículos "al alcance del consumidor" en "lugares de acceso, de venta o atención". No menciona internet — tampoco lo excluye.
- **El art. 7 de la Ley 24.240 (oferta) no menciona la palabra "precio".** No hay obligación de incluirlo.
- **El riesgo real es publicar precios, no omitirlos.** El art. 8 de la LDC dice que lo publicado obliga al comercio, y el art. 1108 del Código Civil y Comercial agrega que una oferta electrónica sin fecha de fin **rige mientras siga online**. Con precios que se mueven todas las semanas y 6 sucursales, cada desfasaje entre la web y lo que cotiza el operario es una obligación incumplida.
- **La zona gris real** es la Res. 104/2005 de comercio electrónico, cuyo art. 2 inc. f) pide el precio "en su sitio en Internet" — pero su art. 1 ata todo el régimen a transacciones que se concretan online. Es discutible.
- **El botón de arrepentimiento no aplica** (Disp. 954/2025 alcanza a quienes "comercialicen a distancia"), y aunque aplicara, la carne fresca queda excluida del derecho de revocación por el art. 1116 del CCyC: se corta y pesa según lo que pide el cliente y se deteriora rápido.

**Los tres recaudos, que cuestan casi nada:**

1. Que el sitio sea inequívocamente informativo — nada de "comprar", "agregar al carrito" ni "reservá ahora".
2. Una leyenda visible: *"Catálogo informativo. Los precios se informan en cada sucursal o por WhatsApp. Este sitio no realiza ventas online."* Ninguna norma la exige; sirve para encuadrar el sitio si alguien lo cuestiona.
3. Publicar **razón social, domicilio y CUIT** (esto sí lo pide el art. 8 in fine de la LDC para venta por catálogo) y los horarios de las 6 sucursales.

> Ojo con el vocabulario del carrito: hoy el flujo dice "Agregar al pedido". Conviene revisarlo a la luz del punto 1.

---

## 4 ter. Dónde podemos ganarle al mercado

Se relevaron 18 fichas de tiendas de carne argentinas y 7 cadenas de supermercado. **Ninguna de las 25 tiene**: mapa del animal en la ficha, sinónimos buscables, ni cuántas porciones rinde. Cuatro de nueve tiendas no escriben ni diez palabras propias por producto; las 7 cadenas tienen la descripción literalmente vacía.

Nosotros ya tenemos construida la vaca con zonas y el modelo de datos para el resto. **El contenido de las fichas no es sólo relleno para que no se vea vacío: es el único lugar donde este sitio puede ser mejor que todos sus competidores.**

El benchmark a batir es local: **La Pradera Carnes** (Mendoza, 3 sucursales) tiene descripciones de 90-180 palabras y datos estructurados por sucursal. Su error a no copiar: pega "Palabras clave: costilla de res Mendoza, comprar…" visible al final de cada descripción.

Y el dato que ordena la nomenclatura: **en Mendoza los cortes se llaman distinto** — asado con hueso, costeleta veteada, lomo liso, palomita, marotilla, asado ruso, filet, manta. Si el buscador del sitio no entiende esos nombres, el cliente mendocino no encuentra lo que busca.

---

## 5. Al momento de lanzar

- [ ] Invertir `robots.txt` (hoy `Disallow: /`)
- [ ] Build con las variables de producción
- [ ] Verificar el sitemap contra el dominio real
- [ ] Restringir la key de Google Maps al dominio final (hoy solo staging) — **es plata: la key viaja en el JS público**
- [ ] UptimeRobot sobre producción
- [ ] Rehacer la sección de credenciales del manual del cliente (hoy documenta staging)
- [ ] Verificar que los 6 sitios del VPS sigan en 200 después del cambio de proxy

---

## 6. Orden sugerido

1. **Esta semana** — catálogo publicable: ficha sin foto + contenido + activación masiva + arreglar la grilla. Es lo único que cambia cómo se ve el sitio.
2. **Después** — Open Graph (2 horas, impacto alto) y `hero.mp4`.
3. **En paralelo, empujando al cliente** — WhatsApp, fotos, logo, DonWeb.
4. **Al final** — colores de marca, contraste, y el checklist de lanzamiento.

> Nota: los ítems 1 y 2 no dependen de nadie más que de nosotros. Los del punto 4 de la sección anterior son los que históricamente se demoran, así que conviene pedirlos ya aunque se trabajen al final.
