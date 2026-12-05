# Spec — Flujo "Agregar al pedido" → WhatsApp por sucursal

**Fecha:** 2026-07-26
**Repo de código:** `cdmc-web` (Next.js 16 + React 19 + Drizzle + Tailwind v4)
**Estado:** aprobado en brainstorming; pendiente plan de implementación.

## Objetivo

Reinsertar en el sitio nuevo el flujo de pedido que existía en el prototipo (Vercel): el visitante arma una lista de cortes y la envía por WhatsApp a la sucursal que elige. El prototipo lo tenía completo (carrito → checkout → pedido persistido en Supabase → WhatsApp); acá se rescata una versión **liviana, sin precios y sin persistencia**.

## Decisiones cerradas (brainstorming)

1. **Sin precios.** El carrito es una lista de pedido (producto + cantidad). No hay subtotal ni total. La sucursal cotiza por WhatsApp.
2. **Solo WhatsApp, sin registro.** Al confirmar se abre el WhatsApp de la sucursal con el mensaje armado. No se guarda el pedido en base ni hay `/admin/pedidos`. El registro queda en el chat de WhatsApp.
3. **Cantidad por kg o por unidad**, según el producto. Cada producto define su unidad en el panel; el selector y el mensaje se adaptan.

## Terminología / UX

Lenguaje de **"pedido"** (es una consulta, no una compra con pago):
- Botón en productos: **"Agregar al pedido"**.
- Navbar: ícono de carrito (changuito) con **badge** de cantidad de líneas → abre el drawer **"Tu pedido"**.
- Cierre del drawer: **"Consultar por WhatsApp"**.

## Modelo de datos

Único cambio de schema:
- Agregar columna **`unidad`** a `productos`: tipo texto, valores `'kg' | 'unidad'`, `NOT NULL DEFAULT 'kg'`. Migración Drizzle nueva (la siguiente en la secuencia).
- Backfill implícito: todos los productos existentes quedan en `'kg'` por el default.
- **ABM productos** (`/admin/productos`, alta y edición): sumar un `<select>` de unidad (kg / unidad) al formulario. Es el único toque al admin.

No se crean tablas de pedidos.

## Estado del carrito

- **Context provider** `PedidoProvider` montado en `src/app/(site)/layout.tsx`, con persistencia en **localStorage** e hidratación segura para SSR (guardar/leer `localStorage` solo tras `useEffect` / `typeof window`). Reemplaza el patrón de `window events` del prototipo por un Context real.
- **Item** = snapshot mínimo del producto: `{ id, nombre, slug, imagen, unidad, cantidad }`. Sin precio.
- Rescatar la lógica pura del prototipo (`src/lib/carrito.ts`) **quitando** precio/subtotal/total: `agregarItem`, `quitarItem`, `actualizarCantidad`, `vaciar`, `cantidadItems`, y `generarMensajeWhatsApp` adaptado (ver formato abajo). Redondeo de kg a paso de 0,5.
- API del hook `usePedido()`: `{ items, agregar(prod, cantidad), quitar(id), actualizar(id, cantidad), vaciar(), cantidadItems }`.

## Componentes

- **`BotonAgregarPedido`** — dos modos:
  - **Ficha de producto** `/producto/[slug]`: stepper completo adaptado a la unidad (**±0,5 kg**, mín 0,5 / **±1 unidad**, mín 1) + botón "Agregar al pedido". Muestra la unidad. Feedback breve al agregar ("Agregado").
  - **Cards del catálogo** `/productos`: quick-add — un solo botón "Agregar al pedido" que suma la **cantidad mínima por default** (0,5 kg o 1 unidad); el ajuste fino de cantidad se hace luego en el drawer.
- **Ícono de carrito en `Navbar`** con badge (nº de líneas). En desktop y mobile.
- **`PedidoDrawer`** — drawer lateral "Tu pedido": lista de items (imagen, nombre, unidad, stepper de cantidad, quitar), botón "Vaciar", y "Continuar" → checkout. Bloquea scroll del body al abrir. Estado vacío con mensaje.
- **`CheckoutPedido`** (vista dentro del drawer) — formulario con **react-hook-form**:
  - **Nombre** (obligatorio).
  - **Sucursal de retiro** (obligatoria) — `<select>` que lee las sucursales activas; define el WhatsApp destino.
  - **Notas** (opcional).
  - *No se pide teléfono del cliente* (para WhatsApp no hace falta; el chat lo identifica).
  - Al confirmar: arma el mensaje → `window.open(wa.me...)` con el `whatsapp` de la sucursal → vacía el pedido → pantalla de éxito ("Te abrimos WhatsApp con el detalle").

## Mensaje de WhatsApp (sin precios)

```
🥩 *Pedido — Carnes de Mi Campo*
Cliente: {nombre}
Sucursal: {sucursal}

• {producto} — {cantidad} {unidad}
• {producto} — {cantidad} {unidad}

Notas: {notas}
```

- Líneas `Cliente:`, `Sucursal:` y `Notas:` solo si el dato está presente (Notas puede faltar).
- `{unidad}` renderiza "kg" o "unidad(es)" según el producto y la cantidad.
- Destino: `sucursal.whatsapp` (helper `waLink` existente en `src/lib/whatsapp.ts`).
- ⚠️ Hoy las 6 sucursales apuntan al número demo `5492612342674`. Los WhatsApp reales por sucursal son un pendiente del cliente; no bloquea el desarrollo (el flujo ya usa el campo por sucursal).

## Integración con lo existente

- Reutiliza `src/lib/whatsapp.ts` (`waLink`) y las queries de sucursales activas.
- En la ficha de producto, **"Agregar al pedido" reemplaza al botón "Consultar" actual** (el flujo de pedido cubre y mejora esa consulta). El botón flotante de WhatsApp global (WhatsAppFAB) se mantiene para consultas genéricas.
- Estética oscura/dorada existente; reutilizar helpers `ui/` (Eyebrow, SectionTitle, GhostButton) y tokens de color.

## Fuera de alcance (YAGNI — posible etapa 2)

Precios y total, persistencia del pedido en base, `/admin/pedidos`, número de pedido (`CMC-…`), estados del pedido, teléfono del cliente, stock, pagos.

## Testing

- Unit de la lógica pura (`carrito` adaptado): agregar/sumar misma línea, quitar, actualizar, redondeo por unidad, y `generarMensajeWhatsApp` (formato exacto con/sin notas, kg vs unidad).
- Verificación: `tsc --noEmit` + `vitest run`. La migración se aplica en dev local y luego en el VPS (DDL remoto lo corre Franco con `!`, según SOP).

## Migración / deploy

- Migración Drizzle para `productos.unidad` (aplicar en dev; en VPS la aplica Franco).
- Sin variables de entorno nuevas. Un deploy por tanda aprobable.
