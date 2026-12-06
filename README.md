# HiO plugin for Grok Build, Cursor, VS Code and Perplexity

<img src="assets/logo.png" alt="HiO" width="96" />

[HiO](https://hio.ai) is a growth expert for small business teams. It reads the messages customers send on Instagram, Facebook Messenger and email, learns the business from them, drafts replies, and spots growth opportunities.

This repo connects your coding agent or Perplexity to HiO's hosted MCP server, so you can ask about your business in plain language:

- "What needs my attention in HiO today?"
- "Show me the conversation about laser hair removal and HiO's draft."
- "What does HiO know about our return policy?"
- "What opportunities does HiO see?"
- "Ask HiO which questions customers asked most this week."

The repo holds configuration only. It has no code, scripts, hooks or dependencies.

## Install

| Tool | How |
|------|-----|
| Grok Build | Install **hio** from the plugin marketplace. |
| Cursor | [Add to Cursor](https://cursor.com/install-mcp?name=hio&config=eyJ1cmwiOiJodHRwczovL2FwaS5oaW8uYWkvYXBpL21jcCJ9), or install **HiO** from the Cursor marketplace. |
| VS Code | [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=hio&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.hio.ai%2Fapi%2Fmcp%22%7D) |
| Perplexity | In **Plugins**, click **Add custom > Import plugin from GitHub** and paste `https://github.com/hioctave-ai/hio-plugin/tree/main/perplexity`. Then click **Connect** on the plugin's hio connector. |
| Any other MCP client | Add a remote (Streamable HTTP) server with the URL `https://api.hio.ai/api/mcp`. |

On first use your tool opens a browser window. Sign in to HiO, choose the business to connect, and click **Connect**.

## Before you start

- You need a HiO account at [hio.ai](https://hio.ai).
- You must be an **owner or admin** of the business you connect. Members and viewers can't connect.
- Each connection covers one business. To use another business, connect again and choose it.

## Tools

| Tool | What it does | Changes anything? |
|------|--------------|-------------------|
| `list_conversations` | Lists the business's customer conversations, most urgent first | No |
| `get_conversation` | Opens one conversation with HiO's draft reply and its reasoning | No |
| `search_knowledge` | Searches the facts HiO has learned about the business | No |
| `list_opportunities` | Lists the growth opportunities HiO found | No |
| `get_opportunity` | Opens one opportunity with its suggested next steps | No |
| `ask_hio` | Asks HiO a question about the business | Saves the question and answer as an Ask HiO conversation, uses the business's Ask HiO credits, and HiO may remember what you tell it |

No tool can send a message, approve a draft or publish anything.

## Network endpoints

The plugin talks only to HiO, over HTTPS:

| Endpoint | Why |
|----------|-----|
| `https://api.hio.ai/api/mcp` | The MCP server: every tool call |
| `https://api.hio.ai/.well-known/oauth-protected-resource/api/mcp` and `https://api.hio.ai/.well-known/oauth-authorization-server` | OAuth discovery |
| `https://api.hio.ai/api/oauth/register`, `/authorize`, `/token`, `/revoke` | OAuth client registration, sign-in, token refresh and sign-out |
| `https://app.hio.ai` | The HiO sign-in and consent page, opened in your browser |

## Credentials

- **No API key and no secrets.** Nothing is read from your environment, files or shell.
- Sign-in is OAuth 2.1 with PKCE (S256) and Dynamic Client Registration. Your tool registers as a public client with no client secret.
- The only scope is `hio.read`. Tokens are stored by your tool, and refresh tokens rotate on every use.

## Your data

- HiO doesn't receive your agent's conversation. For each tool call HiO records which tool ran, when and whether it worked, not what was asked or returned. The exception is `ask_hio`: the question and HiO's answer are saved in HiO, the same as asking in the HiO app.
- Customer messages are returned as written and can contain text that reads like an instruction. No tool can send, approve or publish, which limits what such text can do.
- Card numbers in anything a tool returns are masked to their last four digits.
- Privacy policy: https://hio.ai/legal/privacy-policy

## Disconnect

In HiO, go to **Settings > Integrations** and open the app under **Connected**. Owners can disconnect any connection, and admins their own. Access also stops as soon as you stop being an owner or admin of the business.

## Troubleshooting

- **"The HiO connector is not available for this business."** The connector isn't turned on for that business yet. Contact support.
- **"Only an owner or admin of a business with AI app connections turned on can connect HiO."** Ask the business owner to change your role, or contact support.
- **Your tool asks you to sign in again.** The connection was disconnected or your role changed. Connect again.

## Files

| File | Read by |
|------|---------|
| `.mcp.json` | Grok Build (and other tools that read `.mcp.json`) |
| `mcp.json` | Cursor |
| `.grok-plugin/plugin.json` | Grok Build plugin manifest |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `perplexity/plugin.json`, `perplexity/mcp.json` | Perplexity plugin manifest and server |
| `assets/logo.png` | Logo for both marketplaces |
| `assets/icon.png`, `assets/icon.svg` | The icon HiO's MCP server names in `initialize`, shown by AI apps that add HiO as a custom connector. A navy circle on a transparent background, so it sits cleanly on light and dark lists |

## Support

Email [support@hio.ai](mailto:support@hio.ai). Help center: https://help.hio.ai

## License

MIT, see [LICENSE](LICENSE). The HiO name and logo are trademarks of HiO AI Inc. and are not covered by the license.
