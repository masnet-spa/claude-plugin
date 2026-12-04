---
name: masnet-ordenes-de-compra
description: Consultar órdenes de compra de Mercado Público con Masnet, las que recibe la empresa y las que emite un organismo. Úsela cuando la persona pregunte por sus órdenes de compra (cuántas llegaron, de qué comprador, en qué estado, cuáles faltan por preparar, qué productos y precios trae una, de qué licitación viene), por lo que vendió a un organismo o por las compras de un organismo a sus proveedores.
---

# Órdenes de compra

Aceptar o rechazar una orden de compra se hace en Mercado Público con la sesión de la persona, desde Masnet, y
prepararla o compartirla se hace en Masnet: el conector no lo hace. Entregue el `app_url` de la orden para abrirla en
Masnet. Para dejar una nota propia sobre una orden o escribirle a alguien del equipo, siga la skill
`masnet-acciones-y-propuestas`.

## Órdenes de la empresa

1. **Buscar: `purchase_order_search`.** Los mismos filtros de Órdenes de compra en Masnet: días de envío (`period`),
   código de la orden o de la licitación de origen, texto, vista (todas, destacadas, en seguimiento, las que le
   corresponden a la persona, archivadas, compartidas), estado en Mercado Público, estado de preparación, canal de
   venta y comprador por RUT. Sin código, vista, estado ni canal, indique `period` (hasta dos años, en hora de Chile).
   Devuelve el total, la suma neta por moneda y cada orden con su enlace; siga con `next_cursor` si la persona pide
   más.
2. **Leer: `purchase_order_read`** con el código de la orden: estado, fechas, montos, comprador, despacho,
   preparación, líneas con producto, cantidad y precios, documentos y comprobantes, licitación de origen y contrato.
   Con más de 50 líneas, siga con `lines_next_cursor`. Los archivos no se entregan: se abren en Masnet con `app_url`.

Ambas exigen que la persona tenga permiso para ver órdenes de compra en Masnet. Si responde que falta, dígalo.

## Compras y ventas de Mercado Público

Para lo que compra un organismo (por año, por mes, a quién) o lo que vende un proveedor, incluida la propia empresa
en todo el mercado, use `market_report` (skill `masnet-mercado-y-precios`). Son cifras agregadas de órdenes de compra
de Mercado Público, no el detalle de una orden: no reconstruya una orden a partir de ellas.

## Cómo presentar

- Código de la orden, comprador, fecha de envío en hora de Chile, estado en Mercado Público, estado de preparación,
  monto con su moneda y, si viene, la licitación de origen con su código.
- Para un período, el total de órdenes y la suma por moneda tal como vienen. Esa suma es el monto neto
  (`total_net`), sin impuestos: llámela así y no sume monedas distintas.
- En el detalle de una orden, separe el neto, los descuentos, los cargos, los impuestos y el total; no presente el
  neto como total ni al revés.
- Las ventas se leen de órdenes de compra; los montos adjudicados por precio unitario no son ventas.

## Ejemplos

- "¿Qué órdenes de compra recibimos esta semana?": `purchase_order_search` con `period` de lunes a hoy.
- "¿Cuáles me faltan por preparar?": `purchase_order_search` con la vista de las que le corresponden y el estado de
  preparación sin revisar o en preparación.
- "¿Qué pidió la 1234-56-SE26 y a qué precio?": `purchase_order_read` con ese código.
- "¿Cuánto le vendimos al Hospital X este año?": `purchase_order_search` con el RUT del comprador y el período, o
  `market_report` con las ventas de la propia empresa para la mirada de mercado.
