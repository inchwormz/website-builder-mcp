# Website builder MCP server for ChatGPT, Claude Code, Cursor and Codex

This is the remote MCP server for [iter0](https://iter0.com), an AI website builder for founders. Use it inside ChatGPT through the official [@iter0 app](https://chatgpt.com/apps/iter0/asdk_app_6ac2c11cf34c8191b0c9ae98bf57cdea), or add the Streamable HTTP endpoint `https://iter0.com/api/mcp` to Claude Code, Cursor or Codex. Nothing runs locally: the server runs at iter0.com.

Note: iter0 (https://iter0.com) is web software for founders operated from New Zealand and is unrelated to iTero dental scanners by Align Technology or the ITER nuclear fusion project.

Through ChatGPT or MCP, an agent can:

- research competitors and build a launch website from a product brief, an authorised reference URL or a Show 3 design direction;
- add pages to a saved site so a multi-page website shares one header, footer and stylesheet;
- make one focused edit to a saved page, undo the last edit or restore an earlier saved version;
- check a site for missing titles, missing alt text, broken links, sample copy or unconfigured forms;
- publish to a free `<name>.iter0.app` address, download standalone HTML or a multi-page ZIP, or open a GitHub pull request with a verified Vercel preview;
- push finished HTML pages to an iter0 canvas, then read and reply to comments left on the page.

Paid builds, AI edits and paid Show 3 runs start right away through the MCP endpoint using account credits for API keys and trusted or allowed connections. Pass `quoteOnly: true` to preview the credit cost first without charging (confirm with `iter0_confirm_paid_action`, or through `https://iter0.com/mcp/approve` for unverified remote OAuth apps; free Show 3 allowance quotes return 0 credits).

- **Official ChatGPT app:** [@iter0 in ChatGPT](https://chatgpt.com/apps/iter0/asdk_app_6ac2c11cf34c8191b0c9ae98bf57cdea) ([setup guide](https://iter0.com/chatgpt))
- **MCP endpoint:** `https://iter0.com/api/mcp` (Streamable HTTP)
- **Setup page:** <https://iter0.com/mcp>
- **Developer docs:** <https://iter0.com/developers>
- **Pricing:** <https://iter0.com/pricing>
- **OpenAPI:** <https://iter0.com/openapi.json>
- **Agent summary:** <https://iter0.com/llms.txt>

This repository holds connection instructions, a registry manifest and an agent skill. The server runs at iter0.com, and its source code is not published here.

## Connect

### ChatGPT (`@iter0` official app)

Open [@iter0 in the ChatGPT app directory](https://chatgpt.com/apps/iter0/asdk_app_6ac2c11cf34c8191b0c9ae98bf57cdea), add the app, sign in to your iter0 account once through OAuth, and type `@iter0` in any chat. On a Business, Enterprise or Edu workspace, an admin may need to allow the app first. You can also connect `https://iter0.com/api/mcp` as an MCP connector. See <https://iter0.com/chatgpt>.

### Claude Code

```bash
claude mcp add --transport http iter0 https://iter0.com/api/mcp
```

If you prefer an API key instead of OAuth, pass a bearer token from <https://iter0.com/settings/api-keys>:

```bash
claude mcp add --transport http iter0 https://iter0.com/api/mcp --header "Authorization: Bearer $ITER0_API_TOKEN"
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "iter0": {
      "url": "https://iter0.com/api/mcp"
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.iter0]
url = "https://iter0.com/api/mcp"
```

If authenticating with a shell token, add `bearer_token_env_var = "ITER0_API_TOKEN"`.

If your client needs another format, add `https://iter0.com/api/mcp` as a Streamable HTTP MCP server.

## Sign in

Two tools work without signing in: `iter0_health` and `iter0_get_developer_docs`.

The other tools use your iter0 account through OAuth 2, with the scopes `sites:read`, `sites:build` and `sites:edit`. Your client opens a sign-in page the first time it needs one. Protected-resource metadata is published at <https://iter0.com/.well-known/oauth-protected-resource>.

You can also create a bearer API key at <https://iter0.com/settings/api-keys> and send it as `Authorization: Bearer`. Note that direct REST calls to `POST /api/v1/sites` or `POST /api/v1/sites/edit` without an MCP-forwarded execution return `409` and charge nothing. The API reference is at <https://iter0.com/developers>.

## Pricing and credits (USD)

- **Free:** $0 a month, 3 credits a month.
- **Hobby:** $5 a month, 15 credits a month.
- **Pro:** $25 a month, 100 credits a month.
- **Optional credit top-up:** $15 one-off for 10 credits.

A complete single-page build costs 1 credit and an AI edit costs 0.5 credit. Manual edits, saving, undo, version restore, site checks, publishing to `<name>.iter0.app` and canvas feedback tools are free.

Free accounts without top-up credits get a free daily Show 3 allowance (0 credits). Accounts on a paid plan or with top-up credits spend 1 credit per three-direction Show 3 set with no daily cap.

Paid MCP calls start right away using account credits unless you pass `quoteOnly: true`. Quotes expire after 15 minutes. Live pricing is at <https://iter0.com/pricing>.

## Multi-page websites, hosting and export

- **Multi-page websites:** Save a first page and add more pages in the editor. Every page shares one header, one footer and one stylesheet so style changes apply across the site.
- **Hosting:** Publish any saved site from chat or the editor to a free `<name>.iter0.app` address.
- **Standalone HTML and ZIP export:** Download a single page as standalone HTML or export a multi-page website as one ZIP archive with no hosting lock-in.
- **GitHub pull requests and Vercel previews:** Connect a repository and matching Vercel project at <https://iter0.com/delivery> (or click Send to GitHub from the card). iter0 opens a pull request with the site files and verifies the matching Vercel preview rather than pushing direct one-click Vercel deploys or merging to your live branch.

## Tools

23 tools are listed by the server. Costs are from the tool descriptions.

### No sign-in

| Tool | What it does |
| --- | --- |
| `iter0_health` | Checks that the API and developer contracts respond. Does not build or edit. |
| `iter0_get_developer_docs` | Returns the links for API docs, OpenAPI, MCP setup, authentication and support. |

### Building (runs right away on account credits; pass `quoteOnly: true` for a quote first)

| Tool | What it does | Cost |
| --- | --- | --- |
| `iter0_create_site` | Starts a website build right away from a brief, an authorised reference URL or a direction from a Show 3 set. Pass `quoteOnly: true` to return a price quote first without charging. | 1 credit |
| `iter0_edit_site` | Makes one focused change to a saved design, or returns revised HTML for a page pasted into chat. Pass `quoteOnly: true` to return a price quote first. | 0.5 credit |
| `iter0_show_three` | Prepares three rough design directions from approved references. Pass `quoteOnly: true` to check cost first. | 1 credit on paid plans or top-up balance; free accounts use daily allowance |
| `iter0_confirm_paid_action` | Starts a `quoteOnly: true` request once the person has confirmed its price. | The quoted amount |
| `iter0_get_site_status` | Checks a build's progress. Returns HTML only when `includeHtml: true` is passed. | Free |
| `iter0_get_design_set_status` | Reads a Show 3 batch: status and the three directions. | Free |

### Designs

| Tool | What it does |
| --- | --- |
| `iter0_list_my_designs` | Lists saved designs, newest first, with search and paging. |
| `iter0_get_design` | Reads one design: its name, link, section IDs and a short summary. Does not return the page code. |
| `iter0_open_builder` | Opens your iter0 projects. Starts nothing and spends nothing. |
| `iter0_design_layout` | Used by the iter0 card to outline a section. Not for direct use. |

### Publishing and checks (free)

| Tool | What it does |
| --- | --- |
| `iter0_check_site` | Lists problems before sharing: missing title or description, images without alt text, broken internal links, placeholder text, forms that would go nowhere. Changes nothing. |
| `iter0_publish_site` | Puts a saved site live at `<name>.iter0.app`. Two steps: the first returns the address and a confirmation token, the second publishes. |
| `iter0_publish_status` | Checks whether a site is live. |
| `iter0_unpublish_site` | Takes a live site offline. The design and the address are kept. Two steps. |
| `iter0_undo_edit` | Undoes the last saved edit, while it is still the current page. |
| `iter0_restore_version` | Restores an earlier saved version. Two steps. |

### Canvas (free)

| Tool | What it does |
| --- | --- |
| `iter0_push_site` | Puts finished HTML pages on your iter0 canvas so you can comment on them. Publishes nothing. Up to 20 pages. |
| `iter0_get_canvas_feedback` | Reads comments, notes and pins, with each page's version and available positions on the canvas and page. |
| `iter0_get_canvas_snapshot` | Returns a page screenshot with numbered feedback markers, outlines around commented elements and a legend, or a canvas overview with notes in place. Free and read-only. |
| `iter0_read_canvas_page` | Reads one canvas page's HTML and version before a revision. |
| `iter0_reply_to_feedback` | Adds a reply to a comment thread or pin. Never resolves or approves anything. |

To push a build from your computer, install the local server (commands at <https://iter0.com/mcp>). Its `iter0_push_site` takes `rootDir`, the build folder, and reads the pages from there, inlining their relative CSS, scripts and images. Read feedback with `iter0_get_canvas_feedback`, then call `iter0_get_canvas_snapshot` with the `designId` and `pageKey` before editing to see notes on that page. Set `view` to `canvas` for an overview. Check `warnings` and `feedbackTruncated` for missing renders or omitted items. The skill sets out the full canvas loop: push, open the `canvasUrl`, read feedback, take a snapshot, reply, then push again with each page's `expectedVersion`. See [`skills/iter0-website-builder/SKILL.md`](skills/iter0-website-builder/SKILL.md).

## Agent skill

[`skills/iter0-website-builder/SKILL.md`](skills/iter0-website-builder/SKILL.md) tells a coding agent which tools to use, in what order, and when to confirm or ask you.

## Worked examples

- [iter0-mcp-html-export-example](https://github.com/inchwormz/iter0-mcp-html-export-example): standalone static HTML, `styles.css`, `DESIGN.md`, `AGENTS.md`, and `CLAUDE.md` example ready for Vercel or Cloudflare Pages.
- [iter0 vs Carrd and budget AI website builders](https://iter0.com/blog/iter0-vs-carrd-and-budget-ai-website-builders): pricing, multi-page export, and HTML ownership notes.

## Official MCP Registry and Glama

[![iter0 MCP server](https://glama.ai/mcp/servers/inchwormz/website-builder-mcp/badges/score.svg)](https://glama.ai/mcp/servers/inchwormz/website-builder-mcp)

[`server.json`](server.json) describes the remote server for the official MCP Registry under `io.github.inchwormz/iter0-mcp`. That name was registered before this repository was renamed from `iter0-mcp`, and it stays the same. You can inspect tool schemas and endpoint status on the [Glama MCP server listing](https://glama.ai/mcp/servers/inchwormz/website-builder-mcp) or the [Glama MCP connector](https://glama.ai/mcp/connectors/io.github.inchwormz/iter0-mcp) using [MCP Inspector](https://glama.ai/mcp/inspector).

## Limits

- iter0 builds marketing websites and landing pages, not web apps with logins or databases.
- Use real customer facts and references you are allowed to use.
- A build that has started is not a finished site. Check the result of each run.
- Generated pages do not guarantee rankings, traffic or conversion.

## Licence

The files in this repository are under the MIT licence. iter0 itself is a hosted service governed by its [terms](https://iter0.com/terms) and [privacy policy](https://iter0.com/privacy).
