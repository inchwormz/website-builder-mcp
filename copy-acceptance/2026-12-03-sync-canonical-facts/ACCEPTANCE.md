# Copy acceptance: website-builder-mcp canonical iter0 facts sync (3 Dec 2026)

## Copy changed
- `README.md`: updated title and opening with entity disambiguation (`iter0.com`, New Zealand web software, unrelated to iTero dental scanners or ITER nuclear fusion), replaced the outdated quote-first billing statement with immediate execution and optional `quoteOnly: true`, featured the official `@iter0` ChatGPT app (`https://chatgpt.com/apps/iter0/asdk_app_6ac2c11cf34c8191b0c9ae98bf57cdea`) alongside Claude Code, Cursor and Codex (`https://iter0.com/api/mcp`), added canonical USD pricing (`$0` / `$5` / `$25` / `$15` top-up), multi-page sites, `<name>.iter0.app` hosting, standalone HTML/ZIP download, GitHub PR export with verified Vercel preview, and updated the Building tool table descriptions.
- `skills/iter0-website-builder/SKILL.md`: updated `description`, intro disambiguation, `Build a site`, `Try three directions first`, `Edit a page`, and `Rules` so agent behavior matches immediate MCP credit execution and optional `quoteOnly: true`.
- `server.json`: updated `description` (89 characters, within the 100-character schema limit) to reflect HTML, ZIP, and GitHub PR export via `iter0.com`.
English only.

## Profile
Precise Hierarchical Plain (product and developer documentation).

## Corpus passages read
Paths below are relative to `/Users/johnmckeown/.gemini/config/plugins/migrated-settings/skills/style-corpus-writer/`.
- Minto, official concept page (`.firecrawl/style-corpus/barbara-minto/official/pages/004.md`, lines 1 to 11): group similar low-level facts beneath one governing thought. Used to open `README.md` with the remote endpoint and `@iter0` ChatGPT app before listing capabilities, pricing tiers, export paths, and tool tables in parallel groups.
- Minto, McKinsey interview (`.firecrawl/style-corpus/barbara-minto/mckinsey-interview/pages/001.md`, lines 37 to 61): grouped ideas must be logically alike and in logical order; clarify thinking before wording. Used to separate connection steps by client, pricing tiers by billing type, and export paths by mechanism (`<name>.iter0.app`, HTML/ZIP download, GitHub PR + Vercel preview).
- Russell, *The Problems of Philosophy* ch. I (`.firecrawl/style-corpus/bertrand-russell/works/5827/pages/001.md`, lines 95 to 122): distinguish practical appearance from exact conditions using concrete instances. Used to separate default immediate execution on API keys and trusted MCP connections from `quoteOnly: true` quote previews, unverified OAuth `/mcp/approve` links, free daily Show 3 allowances, and GitHub PR previews versus direct one-click Vercel deploys.
- Orwell, *Politics and the English Language* (`.firecrawl/style-corpus/george-orwell/pages/002.md`, lines 79 to 125): remove stale phrases and let exact meaning choose plain words and active verbs. Used to eliminate puffery and describe concrete actions (`starts right away`, `opens a pull request`, `verifies the matching Vercel preview`, `downloads standalone HTML`).

## Editorial Acceptance
- Answer early: pass. The opening names the `@iter0` ChatGPT app, `https://iter0.com/api/mcp`, New Zealand entity disambiguation, and immediate credit execution with `quoteOnly: true`.
- Advice names its subject and consequence: pass. Client setup commands, `quoteOnly: true` behavior, and GitHub PR preview behavior state exact actions and outcomes.
- Claims grounded: pass. Pricing (`$0`/`$5`/`$25`/`$15`), credit costs (`1`/`0.5`/`0`), immediate execution + `quoteOnly: true`, `@iter0` directory URL, multi-page shared header/footer/stylesheet, `<name>.iter0.app` publishing, HTML/ZIP export, and GitHub PR + Vercel preview behavior verified against live `https://iter0.com/llms.txt`, `https://iter0.com/index.md`, `https://iter0.com/developers.md`, `https://iter0.com/mcp.md`, `https://iter0.com/chatgpt.md`, `https://iter0.com/pricing.md`, and `https://iter0.com/product/launch`.
- Every paragraph adds information: pass.
- Banned words and structures: pass. Zero em-dashes, zero en-dashes, zero banned words.
- Terms consistent: pass. Consistent labels for `quoteOnly: true`, `@iter0`, `<name>.iter0.app`, standalone HTML/ZIP, and GitHub pull request with Vercel preview.
- MPR/ALR: not measured numerically (no comparable README reference); qualitative DO/DON'T checks pass with no stacked abstractions.
- Title: uses searched client names (`ChatGPT, Claude Code, Cursor and Codex`), no invented numbers or superlatives.
- No roadmap opening or recap ending: pass.
- Passages read and used: pass (recorded above).

## draft.md sha256
0c68917ff0c3281d77eb2b192e300a4dfa27afcf308cf056e973f345e9fb5b98

## Verify runs
`verify-barbara-minto.json`, `verify-bertrand-russell.json`, `verify-george-orwell.json`: all exit 0, `"ok": true`, 0 source n-gram matches, 0 AI-prose markers, 0 self-announcing signposts, 0 source-author claims.

## Checker exceptions
None.
