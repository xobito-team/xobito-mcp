# Xobito for Claude

Connects Claude to your Xobito workspace through the hosted Xobito MCP server at `https://mcp.xobito.com/mcp`. You sign in and approve access through Xobito's OAuth page. No API key is pasted anywhere.

## Install
- **Claude.ai, Desktop, Mobile:** Settings > Connectors > Xobito (once listed), or add a custom connector with the URL above.
- **Claude Code:** `/plugin marketplace add xobito-team/xobito-mcp`, then `/plugin install xobito@xobito-plugins`. Run `/mcp` and authenticate `xobito`.

## What it does
Look up contacts and chats, read conversations, send WhatsApp template or in-window service messages, monitor, pause, resume or cancel broadcasts, manage tasks, catalog and products. The bundled skill makes Claude confirm recipient, text and audience size before anything is sent.

## What the plugin runs, sends and fetches
- Runs no local code or scripts. It only declares one remote MCP server (`https://mcp.xobito.com/mcp`) and one skill (instructions only).
- Tool calls send only the arguments Claude chooses (for example a phone number or message text) to Xobito, and return data from your own Xobito organization.
- It fetches nothing from any other host and stores nothing locally.

## Privacy
Data is processed under the Xobito privacy policy: https://xobito.com/privacy-policy. You can revoke access any time in the Xobito dashboard (Developer > connected apps) or by removing the connector in Claude.

## Support
https://xobito.com/docs/support/overview · Docs: https://xobito.com/docs/developer/mcp
