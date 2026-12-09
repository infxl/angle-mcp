# The Infxl Angle MCP server

Competitive-intelligence briefs about one company, from its website domain: what its competitors, market, clients and prospects did recently, and what each development means for that company.

This is a **hosted (remote) MCP server**. There is nothing to install or run: this repository holds only the public listing details. Connect your MCP client to the server URL below.

- **Server URL (streamable HTTP):** `https://mcp.angle.app.infxl.com/mcp`
- **MCP Registry name:** `com.infxl/angle`
- **Setup for each client:** https://angle.app.infxl.com/agents
- **Agent skill:** https://angle.app.infxl.com/skills/infxl-angle/SKILL.md
- **llms.txt:** https://angle.app.infxl.com/llms.txt

## Connect

- **OAuth sign-in (recommended):** add the server URL as a connector in Claude, ChatGPT, Cursor, VS Code or Claude Code. The client opens the sign-in page itself. A new account gets 1 free brief credit, once per email address.
- **API key:** for headless, scheduled or CI agents, send `X-API-Key: infxl_live_...` or `Authorization: Bearer infxl_live_...`. A key is created when credits are bought (see Pricing).

## Tools

| Tool | What it does | Read-only |
| --- | --- | --- |
| `get_sample_brief` | Returns a sample brief, so you can see the format. Needs no sign-in or key. | yes |
| `check_company` | Checks whether a domain can be used for a brief, and shows the credit balance. Free. | yes |
| `request_brief` | Starts a brief on a company domain. Returns at once with a `brief_id`; a brief takes 3 to 6 minutes. | no (spends a credit when the brief is ready) |
| `get_brief` | Fetches a brief by id, as Markdown, JSON or HTML. | yes |
| `list_briefs` | Lists the account's recent briefs. | yes |
| `get_account` | Shows the credit balance and when credits expire. | yes |

## Pricing

- 1 credit pays for one brief, and is spent only when the brief is ready with at least one item. Empty or failed briefs cost nothing.
- 1 credit for $6, or 6 credits for $30. Prices in US dollars, excluding tax. Tax is added at checkout where it applies.
- Agents get the payment link from the server (`buy_url` on a keyless call, `top_up_url` when credits run out), and pay with an MPP wallet such as the Link agent wallet, or the user pays by card in a browser.
- Buy in a browser: https://pay.angle.app.infxl.com/buy?pack=1 (1 credit) or https://pay.angle.app.infxl.com/buy?pack=6 (6 credits).
- Credits are prepaid units, not money: no cash value, not transferable, valid for 365 days from the last time credits were added.

Not offered in the European Economic Area or the United Kingdom.

## Company and policies

The Infxl Angle is operated by Infxl LLC, a Texas LLC based in Colleyville, TX.

- Terms of Service: https://angle.app.infxl.com/terms
- Privacy Policy: https://angle.app.infxl.com/privacy
- Support: support.angle@infxl.com

The files in this repository are under the MIT License (see `LICENSE.md`). The service itself is governed by the Terms of Service.
