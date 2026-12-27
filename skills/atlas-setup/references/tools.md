# Where to connect Atlas in each AI tool

Address: `https://graphiteatlas.com/api/mcp`. Sign-in: OAuth, in the browser.

Makers rename their menus. If a label differs, use the closest match. Guides with pictures:
https://docs.graphiteatlas.com/connect-ai

## Claude

| Where | Steps |
|---|---|
| Website or desktop app, personal plan | https://claude.ai/customize/plugins, **Add**, **Add marketplace**, `graphiteatlas/atlas-skills`. Add **Graphite Atlas**. Open it, look under **Connectors**, select **Connect**. Keep any setting marked **Detected** |
| Website or desktop app, Team or Enterprise | An Owner first adds the custom connector at https://claude.ai/admin-settings/connectors. Then each person selects **Connect** at https://claude.ai/customize/connectors/yours |
| Claude Code | `/plugin install graphite-atlas --marketplace graphiteatlas/atlas-skills`, `/reload-plugins`, `/mcp`, choose `graphite-atlas`, sign in. Still 401: **Clear authentication** there, then sign in again |

Old npm server: in Claude Code, `claude mcp remove graphite-atlas`, and delete the block from
`.mcp.json` if it is there. In the desktop app, **Settings**, **Developer**, **Edit Config**.

## ChatGPT and Codex

| Where | Steps |
|---|---|
| Website, on Business, Enterprise or Edu | https://chatgpt.com/plugins, plus button, **Add custom MCP server**, the address, OAuth, **Create as a plugin**, install. On Business only an admin or owner can. On Enterprise and Edu a member needs the permission **Create plugins with MCPs** |
| Desktop app | **Settings**, **Plugins**, **Add**, **Add a marketplace**, `graphiteatlas/atlas-skills`, install **Graphite Atlas**. Or **Settings**, **MCP servers**, **Add server**, Streamable HTTP. Then **Authenticate** |
| Codex in a terminal | `codex plugin marketplace add graphiteatlas/atlas-skills`, then install from `/plugins`. Sign in: `codex mcp login graphite-atlas` |

In a chat, type `@` and choose Graphite Atlas. A custom server cannot be added on a phone.

## Grok

| Where | Steps |
|---|---|
| Website, own plan | https://grok.com/connectors, **New Connector**, **Custom**, the address, sign in |
| Website, Business or Enterprise | A team admin first adds it at https://console.x.ai: **Grok Business**, **Connectors**, **Add Connector**, **Other**. Then each person connects at https://grok.com/connectors |
| Grok Build in a terminal | `grok mcp add --transport http graphite-atlas https://graphiteatlas.com/api/mcp`, then `/mcps`, and `i` to sign in |

## Any other tool

It must accept a remote MCP server by its address, use Streamable HTTP, and sign in with OAuth and
dynamic client registration. If it does not, it cannot connect.
