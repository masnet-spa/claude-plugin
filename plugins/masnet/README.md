# Masnet para Claude

Masnet es el software de las empresas que venden al Estado de Chile. Este plugin conecta Claude con Masnet para que
usted trabaje, desde la conversación y con su propia cuenta, las licitaciones de Mercado Público, lo que exigen sus
bases (con pasajes citables y preguntas a KIM, el asistente de documentos de Masnet), los precios de mercado, los
compradores y competidores, las órdenes de compra de su empresa y sus pendientes, y para que Claude haga por usted lo
que usted autoriza: sus notas y recordatorios al instante, y lo que llega a otras personas como propuestas que usted
confirma en Masnet.

## Qué incluye

- **Conector MCP de Masnet** (`https://mcp.masnet.com/mcp`, versión 1.13.0): hasta 51 herramientas, según lo que
  usted conceda al conectar, que responden con sus datos y sus permisos en la empresa que elige al autorizar, cada
  resultado con su enlace para abrirlo en Masnet.
- **Skills** que enseñan a Claude a usar Masnet bien:
  - `masnet-primeros-pasos`: reglas comunes, conexión, qué hay de nuevo y lo que el conector no hace.
  - `masnet-licitaciones`: buscar, leer la ficha y evaluar si una licitación conviene.
  - `masnet-bases-y-kim`: leer lo que exigen las bases y preguntar a KIM, el asistente de Masnet.
  - `masnet-mercado-y-precios`: precios de una línea, organismos compradores, proveedores y competencia.
  - `masnet-ordenes-de-compra`: órdenes de compra de la empresa y compras de un organismo.
  - `masnet-acciones-y-propuestas`: acciones propias que se deshacen y propuestas que usted confirma en Masnet.
  - `masnet-configuracion`: propuestas de cambios en la configuración de la empresa, con Administración.

## Instalar en Claude Code

```text
/plugin marketplace add masnet-spa/claude-plugin
/plugin install masnet@masnet
```

En claude.ai o Claude Desktop, búsquelo como "Masnet" en el directorio de plugins.

## Qué se necesita

1. Una cuenta de Masnet en una empresa que habilitó "Asistentes externos" (Empresa, Integraciones). La función viene
   desactivada y la habilita quien administra la empresa, que también decide si los asistentes pueden escribir o
   proponer cambios de configuración.
2. Instalar el plugin y conectar Masnet en la página del plugin. Claude abre accounts.masnet.com para que usted
   autorice el acceso, elija la empresa y vea lo que concede.

## Qué hace y qué no

- **Lee** lo que usted puede ver en Masnet. Cada pregunta a KIM queda en su historial privado de KIM, como cuando
  pregunta desde la app.
- **Acciones propias**: crea y edita sus notas, recordatorios, marcas, carpetas propias y filtros guardados. Se
  aplican al instante, solo usted las ve y cada una se deshace durante 24 horas, desde Claude o desde Masnet. Cupo de
  30 por minuto.
- **Propuestas**: correos, borradores a contactos externos, mensajes, comentarios en la discusión, decisiones Go o
  No-Go, solicitudes de aprobación, líneas de oferta, cotizaciones, Excel, tareas, flags y la organización de sus
  licitaciones quedan como propuestas. Usted revisa el contenido exacto y confirma o rechaza en Masnet (web, iPhone o
  Android), con su segundo factor cuando la operación lo exige. Usted elige el modo Manual o Automático por categoría
  en Seguridad de la cuenta, pestaña Asistentes, y Claude puede consultar el estado de cada propuesta.
- **Administración**: si usted la concede, Claude propone cambios en la configuración de la empresa con el antes y el
  después. Nunca se aplican sin su confirmación en Masnet.
- **Novedades**: pregunte qué hay de nuevo y Claude le dice qué cambió y qué puede usar con su conexión.
- **Nunca** oferta, retira ofertas ni acepta órdenes de compra en Mercado Público. Firmar, votar aprobaciones, pagar,
  aceptar y transferir los hace usted en Masnet; Claude le indica dónde y le entrega el enlace.

## Qué datos salen y a dónde

- El plugin no ejecuta programas, scripts ni hooks. Solo declara el conector y las skills de texto.
- La única conexión es con el servidor MCP de Masnet (`https://mcp.masnet.com/mcp`), autorizada con OAuth 2.1 por
  el servidor de autorización de Masnet (`https://daas.masnet.com`) y la cuenta de accounts.masnet.com.
- Claude recibe lo que pide para responder o para preparar una acción (licitaciones, pasajes de las bases, respuestas
  de KIM, cifras, órdenes de compra, notas, pendientes o el estado de una propuesta). Esa información queda en la
  plataforma de Anthropic bajo los términos que usted o su empresa tienen con ella.
- Cada llamada queda en el Registro de acciones de su empresa en Masnet. Usted desconecta el acceso en Seguridad de
  la cuenta, pestaña Asistentes; su empresa también puede cortarlo. La conexión vence a los 30 días sin uso.

Política de Privacidad: https://masnet.com/privacy. Términos de Servicio: https://masnet.com/terms. Detalle del
conector y versiones: https://masnet.com/ai/conectores. Contacto: hola@masnet.com.

## In English

Masnet is the software Chilean suppliers use to sell to the government. This plugin connects Claude to Masnet so you
can search and evaluate public tenders from Mercado Público, quote what the tender documents require and ask KIM,
check market prices, buyers and competitors, and review your purchase orders and pending items, with your own Masnet
account and permissions. If you grant writing, Claude creates your notes, reminders, marks, folders and saved filters
right away, with undo for 24 hours, and prepares emails, messages, decisions, bid lines, quotes and other changes as
proposals you confirm in Masnet. With Administration, it proposes company settings changes with the before and after.
It never acts on Mercado Público, and signing, voting on approvals, paying, accepting and transferring stay with you
in Masnet. The plugin runs no code. It declares the Masnet MCP server and text skills. Your company administrator must
enable external assistants in Masnet first. Privacy: https://masnet.com/en/privacy. Terms: https://masnet.com/en/terms.

## Licencia

MIT para los archivos de este plugin. El uso del servicio de Masnet se rige por sus Términos de Servicio.
