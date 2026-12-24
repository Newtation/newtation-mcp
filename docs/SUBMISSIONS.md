# Registry Submission Pack

Copy-paste-ready fields for each directory.

- **Server URL:** `https://mcp.newtation.ai/mcp` (no auth)

## 1. Claude Connectors Directory (highest priority)

This is the only listing Claude itself uses. When someone mentions AI SEO and hasn't connected a matching tool, Claude searches this directory and shows a **Connect** card. Smithery, mcp.so, Glama, the open MCP Registry and the GitHub servers list do **not** feed it.

**Status (December 23, 2026):** the MCP connector (1a) is live as **Newtation AI SEO**. New short and detail descriptions (the copy below) were approved and went live on December 23. The plugin bundle (1b) isn't in the portal, which lists only the connector, so it still needs submitting; then pair the two.

**Who can submit:** any paid Claude plan (Pro, Max, Team, Enterprise). On Team/Enterprise, an Owner.
**Where:** [claude.ai/directory/manage](https://claude.ai/directory/manage) → **Submit new**.
**Docs:** [submission](https://claude.com/docs/connectors/building/submission) · [review criteria](https://claude.com/docs/connectors/building/review-criteria) · [plugins](https://claude.com/docs/plugins/submit)

Make two submissions from the same organization, then pair them:

### 1a. MCP connector

| Field | Value |
|-------|-------|
| Name | Newtation AI SEO |
| Server URL | `https://mcp.newtation.ai/mcp` |
| Authentication | None (all tools read public web pages only) |
| Documentation | https://github.com/Newtation/newtation-mcp#readme |
| Privacy policy | https://newtation.ai/mcp/privacy/ |
| Support | contact@newtation.ai |
| Icon | Newtation logo, square PNG |

**Short description:**
> AI visibility and SEO audit for any website: check whether ChatGPT, Claude, Perplexity and Google AI Overviews can crawl, read and cite you in AI search, then get paste-ready fixes.

**Detail description:**
> Newtation is an AI SEO toolkit for AI search visibility, also called generative engine optimization (GEO) or answer engine optimization (AEO). It extends classic search engine optimization: ask Claude for an SEO audit of any website and it checks every layer that decides whether AI answers mention you:
>
> - **Technical SEO and access:** robots.txt rules for 18 AI and search crawlers (OAI-SearchBot, GPTBot, Claude-SearchBot, ClaudeBot, PerplexityBot, Googlebot, Bingbot, CCBot and more), firewall/CDN blocking, noindex, and presence in Common Crawl training data.
> - **Site audit:** a sample of up to 20 pages, checked for what AI crawlers see without JavaScript, thin pages, and missing titles and schema.
> - **Schema markup and entities:** structured data, sameAs profiles, Wikidata and Wikipedia.
> - **Content optimization for AI citations:** a section-by-section score of how easily AI answers can quote each page, with rewrite advice.
> - **Brand visibility and share of voice:** what the AI believes about your brand (claims your site doesn't confirm are flagged), and how often it recommends you versus competitors.
> - **On-page SEO and competitor analysis:** titles, headings, keywords and links, plus a side-by-side comparison with a rival site.
>
> You get a score, a ranked fix list, and paste-ready robots.txt lines, JSON-LD schema markup and llms.txt. Free, no sign-in, read-only. It reads public pages only and doesn't provide Google rankings, traffic or backlink data.

**Example prompts** (for the listing and for testing):
- Run an AI SEO audit on example.com
- Can GPTBot and ClaudeBot crawl my site? example.com
- What do you know about Acme? Then check yourself against acme.com
- Why does Perplexity recommend competitor.com instead of example.com?
- How often does AI recommend us for "CRM for agencies" versus HubSpot?
- Rewrite example.com/pricing so AI answers quote it

### 1b. Plugin bundle

- **Repository:** `Newtation/newtation-mcp` (must be public)
- **Plugin path:** `plugin`
- Run **Validate** in the portal and fix anything marked Blocking. Locally: `claude plugin validate ./plugin` (passes).
- Keep `plugin/` free of images and fonts other than `.claude-plugin/icon.png`, and don't name an image file in any text there. The directory's automated review refuses the version otherwise. ChatGPT's logos and manifest live in `chatgpt/` for this reason.
- After both are approved, pair the plugin with the connector listing.

The plugin's skills are what make Claude reach for Newtation on its own. Their descriptions list the trigger phrases: AI SEO, GEO, AEO, AI visibility, "why doesn't ChatGPT mention my brand", llms.txt, GPTBot and so on. To widen what triggers them, edit the `description:` line in `plugin/skills/*/SKILL.md` and raise `version` in `plugin/.claude-plugin/plugin.json`.

### Before submitting

- [x] `mcp.newtation.ai` is live (`npm run deploy`; the zone must be in the same Cloudflare account as the Worker)
- [ ] Every tool tested through [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) and as a custom connector in Claude (the portal asks you to confirm this)
- [x] Every tool has `title` + `readOnlyHint`
- [x] No sign-in for public-data tools; errors return `isError` with an actionable message
- [x] Tool descriptions describe behavior only (no promotion, no instructions to call other software)
- [x] Privacy policy live at https://newtation.ai/mcp/privacy/
- [x] Plugin has README (40+ words), LICENSE, valid manifest

## 2. ChatGPT plugin directory

One listing covers ChatGPT and Codex. OpenAI takes a single ZIP holding the skills and a pointer to the MCP server. Claude approvals don't carry over.

**Who can submit:** an Owner of Newtation's OpenAI organization (or a member with Apps Management Write), after **business verification** as Newtation in [organization settings](https://platform.openai.com/settings/organization/general). Publishing under an unverified name is rejected. Use a project with global data residency (EU-residency projects can't submit).
**Where:** [platform.openai.com/plugins](https://platform.openai.com/plugins) → **Upload new or existing plugin**.
**Docs:** [submission](https://developers.openai.com/plugins/deploy/submission) · [guidelines](https://developers.openai.com/plugins/plugin-guidelines) · [MCP review requirements](https://developers.openai.com/plugins/deploy/app-review) · [error reference](https://developers.openai.com/plugins/deploy/submission-errors)

### Steps

1. `npm run package:chatgpt` builds `newtation-ai-seo-openai-submission.zip` from `chatgpt/` (`plugin.json`, `mcp.json`, `assets/`) and `plugin/` (`README.md`, `LICENSE`, `skills/`). The listing text, the five positive and three negative review test cases and the release notes live in [`chatgpt/plugin.json`](../chatgpt/plugin.json) under `extensions.com.openai` and are imported with the ZIP.
2. Upload the ZIP and choose the verified **Newtation** developer identity.
3. **MCPs → Connect:** server URL `https://mcp.newtation.ai/mcp`, authentication none. The portal shows a domain-verification token. Paste it into `OPENAI_APPS_CHALLENGE` in [`wrangler.jsonc`](../wrangler.jsonc), run `npm run deploy`, confirm `curl https://mcp.newtation.ai/.well-known/openai-apps-challenge` prints exactly the token, then verify the domain and let the tool scan finish.
4. Record a short video running the five test prompts in ChatGPT with the plugin connected. Add its URL under **Review information → Review details** (or as `review.demo_recording_url` in `plugin.json`).
5. Clear the findings under **Metadata & Skills** and **MCPs → Issues**, then **Submit for review** and tick the attestations. After the approval email, select **Publish plugin**.

To test before submitting: [chatgpt.com/plugins](https://chatgpt.com/plugins) → **+** → **Add custom MCP server**, then run the test prompts on web and mobile.

### Rules that differ from Claude's

- Name and subtitle are 30 characters at most. Listing text can't mention pricing ("free"), compare with other products or make claims that can't be verified.
- Skills must read the same for any assistant: no instructions that only make sense in Claude.
- Every tool sets `readOnlyHint`, `destructiveHint` and `openWorldHint` explicitly, and the portal checks them against behavior.
- After publication OpenAI rescans the live server daily, so tool changes go live without a new ZIP. Listing or skill changes need a new ZIP with a higher `version`. The server origin (`mcp.newtation.ai`) can't change for a published plugin.

### Before submitting

- [ ] Business verification as Newtation is complete
- [ ] Current code is deployed (`npm run deploy`)
- [ ] Domain verification passes and the tool scan shows 17 tools with no issues
- [ ] The five positive and three negative test cases pass in ChatGPT on web and mobile
- [ ] Video walkthrough URL added
- [x] All 17 tools set the three annotation hints
- [x] Website, support, privacy and MCP terms URLs are live
- [x] Manifest is within the listing limits; ZIP builds

## 3. Other directories (for Cursor, Windsurf, and web discoverability)

These don't affect Claude's suggestions. They do help people on other MCP clients find Newtation, and listings and roundup articles feed what future AI models learn about it.

### Common fields

| Field | Value |
|-------|-------|
| Name | Newtation |
| Display name | Newtation AI SEO |
| Homepage | https://www.newtation.ai/mcp/ |
| Claude listing | https://claude.ai/directory/connectors/newtation-ai-seo |
| Repository | https://github.com/Newtation/newtation-mcp |
| Issues | https://github.com/Newtation/newtation-mcp/issues |
| Privacy policy | https://newtation.ai/mcp/privacy/ |
| Support email | contact@newtation.ai |
| License | MIT |
| Auth | None (free tools) |
| Transport | Streamable HTTP |
| Categories | Marketing, SEO, Analytics |

### Taglines

- **50 char:** AI SEO audit: get cited by ChatGPT and Claude.
- **80 char:** AI visibility and SEO audit: can ChatGPT, Claude and Perplexity cite your site?
- **160 char:** Free AI visibility and SEO audit (GEO, AEO): see whether AI crawlers can read your site and what AI says about your brand, then get schema markup and llms.txt.

### Official MCP Registry (do this first)

**Status:** v3.1.0 is live as `io.github.Newtation/ai-seo-audit`, published December 24, 2026 (IST). Registry search only matches the name, so the original entry, `io.github.Newtation/newtation-mcp`, couldn't be found under "seo". It's now hidden (`deleted`); `mcp-publisher status --status active io.github.Newtation/newtation-mcp 3.1.0` restores it.

Several directories import from it: Glama, PulseMCP (once it reopens), mcp.directory and GitHub's MCP Registry. The manifest is [`server.json`](../server.json).

Publish from a one-off GitHub Actions run in this repo, which needs no personal token: push a temporary branch whose workflow has `id-token: write` and runs `mcp-publisher login github-oidc`, then `mcp-publisher publish` ([docs](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/github-actions.mdx)). Delete the branch afterwards.

Raise `version` in `server.json` with each release and publish again.

### Status (December 23, 2026)

| Directory | How | Status |
|-----------|-----|--------|
| mcpservers.org | Free form, no account | Live |
| mcp.directory | Free form, no account | Submitted Dec 9; not listed as of Dec 23 |
| MCP Collection (mcpcollection.com) | Free form, no account | Submitted Dec 23; reviewed by hand, reply goes to contact@newtation.ai |
| MCP Shelf (mcpshelf.co) | Free form, no account | Submitted Dec 23; passed checks, live in about 4 weeks |
| MCP Catalog (mcpcatalog.dev) | Free form, no account | Submitted Dec 23; in review |
| MCPServer.cc | Free form, no account | Submitted Dec 23; in review |
| MCP Pub (mcp.pub) | Free form, no account | Submitted Dec 23; in review |
| AllMCPs (allmcps.com) | Added without a submission from us | [Live](https://allmcps.com/mcp/newtation-ai-seo) Dec 24, marked Tested; claiming it needs an account |
| mcptry, allMCPservers, The MCP Index | Import from the official registry (within a day) | Not showing yet on Dec 23 |
| API Tracker (apitracker.io/submit) | Free form, email verification | Sent Dec 9; click the link sent to contact@newtation.ai |
| MCP Server Hub (mcpserverhub.com/submit) | Free form with reCAPTCHA | Needs a person to complete the CAPTCHA and submit |
| Glama | Account, or imports from the official registry | Live Dec 24 as [a connector](https://glama.ai/mcp/connectors/io.github.Newtation/newtation-mcp) (still under the old registry name) and [a server](https://glama.ai/mcp/servers/Newtation/newtation-mcp) |
| awesome-mcp.com | GitHub sign-in | Not submitted |
| Smithery | Proxy and accounts shut down Oct 31, 2026; now a curated list | Closed to submissions |
| PulseMCP | Submissions paused; imports from the official registry | Registry entry published Dec 23; not checked (site blocks automated checks) |
| mcp.so | Paid only ($39) | Not submitted |
| MCP Market | Free queue (4–6 weeks) or $29; the form only offered paid | Not submitted |
| modelcontextprotocol/servers | README list no longer maintained; replaced by the official registry | N/A |
