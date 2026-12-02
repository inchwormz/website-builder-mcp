# Canonical iter0 facts sync: website-builder-mcp

Final changed copy across README.md, skills/iter0-website-builder/SKILL.md, and server.json. Tool names and field names (such as quoteOnly, directionId, designId, currentHtml, includeHtml, cloneUrl) are literal identifiers.

## README.md

### Title and opening

# Website builder MCP server for ChatGPT, Claude Code, Cursor and Codex

This is the remote MCP server for iter0 (https://iter0.com), an AI website builder for founders. Use it inside ChatGPT through the official @iter0 app (https://chatgpt.com/apps/iter0/asdk_app_6ac2c11cf34c8191b0c9ae98bf57cdea), or add the Streamable HTTP endpoint https://iter0.com/api/mcp to Claude Code, Cursor or Codex. Nothing runs locally: the server runs at iter0.com.

Note: iter0 (https://iter0.com) is web software for founders operated from New Zealand and is unrelated to iTero dental scanners by Align Technology or the ITER nuclear fusion project.

Through ChatGPT or MCP, an agent can:

- research competitors and build a launch website from a product brief, an authorised reference URL or a Show 3 design direction;
- add pages to a saved site so a multi-page website shares one header, footer and stylesheet;
- make one focused edit to a saved page, undo the last edit or restore an earlier saved version;
- check a site for missing titles, missing alt text, broken links, sample copy or unconfigured forms;
- publish to a free <name>.iter0.app address, download standalone HTML or a multi-page ZIP, or open a GitHub pull request with a verified Vercel preview;
- push finished HTML pages to an iter0 canvas, then read and reply to comments left on the page.

Paid builds, AI edits and paid Show 3 runs start right away through the MCP endpoint using account credits for API keys and trusted or allowed connections. Pass quoteOnly: true to preview the credit cost first without charging (confirm with iter0_confirm_paid_action, or through https://iter0.com/mcp/approve for unverified remote OAuth apps; free Show 3 allowance quotes return 0 credits).

- Official ChatGPT app: @iter0 in ChatGPT (https://chatgpt.com/apps/iter0/asdk_app_6ac2c11cf34c8191b0c9ae98bf57cdea), setup guide at https://iter0.com/chatgpt
- MCP endpoint: https://iter0.com/api/mcp (Streamable HTTP)
- Setup page: https://iter0.com/mcp
- Developer docs: https://iter0.com/developers
- Pricing: https://iter0.com/pricing
- OpenAPI: https://iter0.com/openapi.json
- Agent summary: https://iter0.com/llms.txt

This repository holds connection instructions, a registry manifest and an agent skill. The server runs at iter0.com, and its source code is not published here.

### Connect section

ChatGPT (@iter0 official app):
Open @iter0 in the ChatGPT app directory (https://chatgpt.com/apps/iter0/asdk_app_6ac2c11cf34c8191b0c9ae98bf57cdea), add the app, sign in to your iter0 account once through OAuth, and type @iter0 in any chat. On a Business, Enterprise or Edu workspace, an admin may need to allow the app first. You can also connect https://iter0.com/api/mcp as an MCP connector. See https://iter0.com/chatgpt.

Claude Code:
If you prefer an API key instead of OAuth, pass a bearer token from https://iter0.com/settings/api-keys.

Codex:
If authenticating with a shell token, add bearer_token_env_var = "ITER0_API_TOKEN".

If your client needs another format, add https://iter0.com/api/mcp as a Streamable HTTP MCP server.

### Sign in section (added bearer/REST note)

You can also create a bearer API key at https://iter0.com/settings/api-keys and send it as Authorization: Bearer. Note that direct REST calls to POST /api/v1/sites or POST /api/v1/sites/edit without an MCP-forwarded execution return 409 and charge nothing. The API reference is at https://iter0.com/developers.

### Pricing and credits (USD)

- Free: $0 a month, 3 credits a month.
- Hobby: $5 a month, 15 credits a month.
- Pro: $25 a month, 100 credits a month.
- Optional credit top-up: $15 one-off for 10 credits.

A complete single-page build costs 1 credit and an AI edit costs 0.5 credit. Manual edits, saving, undo, version restore, site checks, publishing to <name>.iter0.app and canvas feedback tools are free.

Free accounts without top-up credits get a free daily Show 3 allowance (0 credits). Accounts on a paid plan or with top-up credits spend 1 credit per three-direction Show 3 set with no daily cap.

Paid MCP calls start right away using account credits unless you pass quoteOnly: true. Quotes expire after 15 minutes. Live pricing is at https://iter0.com/pricing.

### Multi-page websites, hosting and export

- Multi-page websites: Save a first page and add more pages in the editor. Every page shares one header, one footer and one stylesheet so style changes apply across the site.
- Hosting: Publish any saved site from chat or the editor to a free <name>.iter0.app address.
- Standalone HTML and ZIP export: Download a single page as standalone HTML or export a multi-page website as one ZIP archive with no hosting lock-in.
- GitHub pull requests and Vercel previews: Connect a repository and matching Vercel project at https://iter0.com/delivery (or click Send to GitHub from the card). iter0 opens a pull request with the site files and verifies the matching Vercel preview rather than pushing direct one-click Vercel deploys or merging to your live branch.

### Tools: Building table updates

Building (runs right away on account credits; pass quoteOnly: true for a quote first)

- iter0_create_site: Starts a website build right away from a brief, an authorised reference URL or a direction from a Show 3 set. Pass quoteOnly: true to return a price quote first without charging. (1 credit)
- iter0_edit_site: Makes one focused change to a saved design, or returns revised HTML for a page pasted into chat. Pass quoteOnly: true to return a price quote first. (0.5 credit)
- iter0_show_three: Prepares three rough design directions from approved references. Pass quoteOnly: true to check cost first. (1 credit on paid plans or top-up balance; free accounts use daily allowance)
- iter0_confirm_paid_action: Starts a quoteOnly: true request once the person has confirmed its price. (The quoted amount)
- iter0_get_site_status: Checks a build's progress. Returns HTML only when includeHtml: true is passed. (Free)

Publishing table (updated address placeholder) and Limits (added scope item):
- iter0_publish_site: Puts a saved site live at <name>.iter0.app. Two steps: the first returns the address and a confirmation token, the second publishes.
- Agent skill sentence: skills/iter0-website-builder/SKILL.md tells a coding agent which tools to use, in what order, and when to confirm or ask you.
- Limits first bullet: iter0 builds marketing websites and landing pages, not web apps with logins or databases.

## skills/iter0-website-builder/SKILL.md

### Frontmatter description
Build, edit, and review a founder's marketing website through the iter0 MCP server at https://iter0.com/api/mcp. Paid builds, edits, and paid Show 3 runs start right away using account credits; pass quoteOnly: true when you want a price quote first without charging.

### Intro and Before you start
iter0 (https://iter0.com) is an AI website builder for founders, operated from New Zealand and unrelated to iTero dental scanners or the ITER nuclear fusion project. Its remote Streamable HTTP MCP server is at https://iter0.com/api/mcp, and its official ChatGPT app is @iter0.

1. Call iter0_get_developer_docs if you need current API, MCP or support links. It needs no sign-in.
2. Ask the person for real facts: what the business sells, who buys it and any proof they can share. If they name a reference site, confirm they are allowed to use it.
3. The account tools need the person to sign in with OAuth or pass an API key. If a call fails with an authorisation error, ask them to connect their iter0 account and stop until they have.

### Build a site
1. Call iter0_create_site with the person's brief in prompt. Add cloneUrl only for a reference the person is authorised to use, or pass a directionId from Show 3 without a prompt.
2. For API keys and trusted or allowed MCP connections, iter0_create_site charges 1 credit and starts the build right away, returning a run ID.
3. If the person asks to check the price before spending credits (or on an unverified remote OAuth app), pass quoteOnly: true. That call spends nothing and returns either a quote confirmation object (for API keys and trusted connections) or an /mcp/approve link. Only after the person approves that exact price, call iter0_confirm_paid_action with the quote confirmation unchanged.
4. Poll iter0_get_site_status until the build finishes. A running build is not a finished site, so report the status you actually saw. Pass includeHtml: true when you need the raw HTML returned in chat.

### Try three directions first
Call iter0_show_three (pass quoteOnly: true only if checking cost first; free accounts use their daily allowance and paid accounts spend 1 credit) to prepare three rough design directions, then call iter0_get_design_set_status to read the cards. Each card has a directionId. To build one, pass that directionId to iter0_create_site.

### Edit a page
1. Call iter0_list_my_designs to find the design, then iter0_get_design for its name, link and section IDs. iter0_get_design does not return the page code. To get the HTML, use iter0_read_canvas_page for a page on a canvas, or call iter0_get_site_status with includeHtml: true once a build is done. Never invent the HTML.
2. Call iter0_edit_site with the focused change in prompt and the design's designId (iter0 loads the page and saves the edit as the current version, with Undo), or pass currentHtml for a page pasted into chat with no designId. It costs 0.5 credit and runs right away (pass quoteOnly: true to preview cost first without charging).
3. To go back to an earlier version, call iter0_restore_version first without a token, tell the person which version it would replace, then confirm.

### Rules (updated first bullet)
When using quoteOnly: true, never call iter0_confirm_paid_action until the person has agreed to that exact price. A credits value in a request does not count as agreement.

## server.json

### description
AI website builder (iter0.com): build, edit and export HTML, ZIP or GitHub PRs from chat.
