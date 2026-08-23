# RYAI for Claude Code

**Describe the site you want in plain language. Get a build plan. Then build it from
1,600+ production-ready prompts and real React components — not from scratch.**

A [Claude Code](https://claude.com/claude-code) plugin (skills + MCP server) for
[motionsites.dev](https://motionsites.dev) / [ryai.ai](https://ryai.ai).

```
/plugin marketplace add kvalen-code/Motionsites-Dev
/plugin install signai
```

Searching the library is free and needs no account.

---

## Why this instead of generating everything

### It costs about 6× less

Over half the library ships **real component code**. Those blocks download straight to
disk and never enter the model's context — you pay input-token prices for a lookup
instead of output-token prices for generation, and output tokens cost roughly 5× more.

Measured on a typical eight-block landing page:

| | Input | Output | Approx. cost |
|---|---|---|---|
| **With this plugin** | 13K | 7.5K | **$0.15** |
| Generating from scratch (incl. ~2.5 rounds of rework) | 30K | 60K | **$0.99** |

A single component averages ~10,000 characters of TSX. Fetching two of them through
this plugin costs about **1,166 characters** of context, because only the download URLs
come back — the code goes to disk.

### It doesn't ask you technical questions

The planning skill asks **five questions, maximum**, and none of them are jargon:

> Do people need to log in or save data? — *not* "do you need a backend"
> What feel are you after? — *not* "neumorphism or brutalism"

Stack, routing and file layout are decided for you. You answer what the site *does*.

### The blocks are real, not descriptions of blocks

Every block in your plan is a real item from the library, found by searching it — never
a slug the model invented. 57% ship working React + Tailwind code with their dependency
list; the rest ship a detailed prompt to generate from.

---

## What's in the library

**1,600+ items**, browsable at [motionsites.dev](https://motionsites.dev):

| Kind | What it is |
|---|---|
| `sections` | Page blocks — hero, pricing, testimonials, FAQ, footer, features… |
| `sites` | Whole single-page sites |
| `apps` | Dashboards, mobile app UIs, tool interfaces |
| `backgrounds` | Looping background video and gradients |
| `skill-mcp` | A curated index of other people's Claude skills and MCP servers |

Two collections: **Motionsites** (700+) and **Jiro** (1,000+). Built with React,
TypeScript, Tailwind CSS, Framer Motion / Motion, GSAP and Lucide.

---

## The two skills

### `signai-plan`

Turns "I want to make a site for my coffee shop" into a `PROJECT.md` with a real block
named for every section:

```markdown
# Coffee shop site
Stack: Next.js + Tailwind
## Home
- [ ] hero      — coffee-shop-header-laounge   (code)
- [ ] features  — bento-grid-stats             (code)
- [ ] pricing   — nimbus-pricing               (prompt)
```

`(code)` and `(prompt)` decide how each block gets built.

### `signai-build`

Works through the plan. Blocks with code download to disk; blocks without get generated
from their prompt, one at a time. Dependencies install once, as a union.

---

## MCP tools

| Tool | Auth | Returns |
|---|---|---|
| `search_prompts` | none | Matching blocks: title, description, preview, whether it ships code, which tier it needs |
| `get_prompt` | API key | One prompt body, for blocks with no prebuilt code |
| `fetch_blocks` | API key | One signed download URL per file, plus dependencies — code never enters context |
| `get_scaffold` | API key | Git clone URLs for a full starter template |

API keys are created at
[motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys).

## Status

| Piece | State |
|---|---|
| `signai-plan` skill | Works today |
| `signai-build` skill | Works today |
| `search_prompts` | **Live** — free, no account |
| `get_prompt` / `fetch_blocks` / `get_scaffold` | Built, shipping with the next release |

Search works right now without signing in. The rest lands shortly.

---

## Pricing

Browsing and searching are free. Fetching prompt bodies, component code and scaffolds
needs a membership — **$39–$179/year** depending on tier. See
[motionsites.dev](https://motionsites.dev) or [ryai.ai](https://ryai.ai).

## Links

- **Library & membership** — [motionsites.dev](https://motionsites.dev) ·
  [ryai.ai](https://ryai.ai)
- **Browse prompts** — [motionsites.dev/prompts](https://motionsites.dev/prompts)
- **Create an API key** — [motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys)

## License

MIT — see [LICENSE](LICENSE). The plugin is open source; the prompt and component
library it connects to is a paid product.
