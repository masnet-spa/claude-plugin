---
name: masnet-mercado-y-precios
description: Analizar precios y mercado de las compras públicas de Chile con Masnet. Úsela cuando la persona pregunte a qué precio ofertar una línea, si su precio es competitivo, cuánto se paga por un producto, cuánto compra un organismo y a quién le compra, quién es un proveedor o competidor, cómo le va a su empresa o qué se publica y adjudica en un segmento o región.
---

# Mercado y precios

Las cifras salen calculadas de Mercado Público por Masnet. No las estime ni las complete: si la herramienta no trae
un dato, diga que no está.

## Elegir la herramienta

| La persona pregunta por | Herramienta |
| --- | --- |
| A qué precio ir a una línea de una licitación, o si su precio es competitivo | `price_insight` con la licitación y las líneas |
| El mercado de una línea (evolución, oferentes, quién lo compra, a qué precio lo compró el organismo) | `market_report` con la vista de esa línea |
| Un producto que no es una línea de una licitación | `market_stats` con `subject: "product"` |
| Un organismo comprador: cuánto compra, a quién, cómo compra, su plan anual | `market_report` con las vistas del organismo |
| Un proveedor o competidor, o la propia empresa | `market_report` con las vistas del proveedor |
| Lo que se publica, cierra o adjudica en un segmento, región o día | `market_stats` con `subject: "segment"` |

Si no sabe el número de una línea, obténgalo antes con `tender_lines_match`. Pida hasta tres vistas de
`market_report` en una sola llamada cuando la pregunta las combine.

Si el conector ofrece la guía `mercado` (un prompt de MCP), úsela: describe cada vista, cómo combinarlas según la
pregunta y sus reglas de lectura.

## Mis rubros

Para "¿cuánto compra este organismo de lo mío?": la misma consulta del organismo con `my_rubros: true`, el mismo
comprador y el mismo período, y la participación como gasto filtrado sobre el total de ese período.

## Cómo leer y presentar

- Diga siempre el período y la ventana de meses de cada cifra, la unidad y cuántas ofertas o adjudicaciones la
  sostienen. Menos de 5 registros es una señal débil: dígalo.
- Distinga mediana, promedio y rango. Use la mediana como referencia principal.
- Nombre qué representa cada cifra de `price_insight`: la mediana ofertada (`reference.p50`), la mediana adjudicada
  (`reference.awarded_median`), el precio convertido a la unidad de la línea (`reference.line_price`, por ejemplo
  por caja de 30) o la mediana de la familia de producto (`windows`, por `unit_family`). Una mediana adjudicada no
  es lo que un organismo pagó: lo pagado sale de las órdenes de compra.
- En una licitación abierta, las cifras son comparables históricos de otras compras: no son ofertas de esta
  licitación ni anticipan quién se presentará.
- No compare cifras de métodos distintos (por ejemplo, el precio por unidad de la regla con el precio por oferta de
  la familia de producto) ni años incompletos con años cerrados sin advertirlo.
- El precio del maestro de productos de la empresa aparece solo si la persona tiene permiso; si no viene, no lo
  mencione ni lo deduzca.
- Las personas naturales no se nombran: diga "una persona natural", sin nombre ni RUT.
- Los montos de adjudicación por precio unitario no son ventas; las ventas salen de las órdenes de compra.
- Cierre con una lectura para decidir (dónde está la oportunidad o el riesgo) apoyada solo en las cifras leídas. Un
  precio sugerido se presenta como rango con su evidencia, nunca como garantía de adjudicación.

## Ejemplos

- "¿A qué precio puedo ir a la línea 3 de la 1001-12-LE26?": `price_insight` con `lines: [3]`; responda con la
  mediana ofertada y el rango por ventana, la mediana adjudicada en ese mismo comprador si viene y el número de
  ofertas detrás, cada cifra con su nombre y su unidad.
- "¿A quién le compra el Hospital X?": `market_report` con las vistas del organismo (compras por año y a quién le
  compra); nombre proveedores con monto y participación del período.
- "¿Cómo compite el proveedor Y contra nosotros?": vistas del proveedor de posición de precio, con quién compite y
  frente a su empresa.
