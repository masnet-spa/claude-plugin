# Masnet para Claude

Marketplace de plugins de Masnet para Claude (claude.ai, Claude Desktop, Cowork y Claude Code). Contiene un plugin,
`masnet`, que conecta Claude con Masnet, el software de las empresas que venden al Estado de Chile. Con la cuenta y
los permisos de cada persona, Claude consulta licitaciones de Mercado Público, bases, KIM, precios de mercado y
órdenes de compra, deja notas, recordatorios y marcas que se deshacen durante 24 horas y prepara correos, decisiones,
líneas de oferta y otros cambios que la persona confirma en Masnet.

- Plugin: [`plugins/masnet`](plugins/masnet/README.md)
- Servidor MCP: `https://mcp.masnet.com/mcp`
- Detalle del conector y versiones: https://masnet.com/ai/conectores

## Instalar en Claude Code

```text
/plugin marketplace add masnet-spa/claude-plugin
/plugin install masnet@masnet
```

## Instalar en claude.ai o Claude Desktop

Busque "Masnet" en el directorio de plugins de Claude, o en Personalizar, Plugins, agregue este repositorio como
marketplace. Luego conecte Masnet en la página del plugin y autorice con su cuenta.

Masnet for Claude: plugin marketplace with the `masnet` plugin, which connects Claude to Masnet (Chilean public
procurement) through its remote MCP server and adds skills for tenders, tender documents and KIM, market prices,
purchase orders, actions and proposals, and company settings. Your own notes, reminders and marks apply right away
and can be undone for 24 hours. Emails, decisions, bid lines and other changes that reach other people are proposals
you confirm in Masnet. It never acts on Mercado Público. License: MIT for the plugin files.
