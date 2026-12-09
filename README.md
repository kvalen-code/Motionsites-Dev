<div align="center">

<a href="https://motionsites.dev">
  <img src="https://motionsites.dev/logo-wordmark.png" alt="RYAI" width="360">
</a>

### Describe the site you want. Get a build plan. Then build it from real components.

**1,600+ production-ready prompts and React components, wired into your AI coding tool.**

[motionsites.dev](https://motionsites.dev) · [ryai.ai](https://ryai.ai) · [Browse the library](https://motionsites.dev/prompts)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## Works with any AI coding tool

The **MCP server** is an open [Model Context Protocol](https://modelcontextprotocol.io)
endpoint — it works in anything that speaks MCP:

> Claude Code · Claude Desktop · ChatGPT · Cursor · VS Code (Copilot) · Windsurf · Cline · Zed · and any other MCP client

```
https://motionsites.dev/api/mcp
```

The **planning and build guidance** ships in two formats so no tool is left out:

| Your tool | Use |
|---|---|
| Claude Code | Install the plugin — skills load automatically |
| Codex · Cursor · Windsurf · Zed · Gemini CLI · Devin · Junie · Aider · goose · VS Code | Copy [`AGENTS.md`](AGENTS.md) into your project root |
| Anything else | Point your agent at [`AGENTS.md`](AGENTS.md) — it's plain Markdown |

### Claude Code

```
/plugin marketplace add kvalen-code/Motionsites-Dev
/plugin install ryai
```

### Everything else

Add the MCP server in your tool's settings, then drop [`AGENTS.md`](AGENTS.md) into your
project. Searching the library needs no account.

---

## Why this instead of generating everything

### It costs about 6× less

Over half the library ships **real component code**. Those blocks download straight to
disk and never enter the model's context — you pay input-token prices for a lookup
instead of output-token prices for generation, and output tokens cost roughly 5× more.

Measured on a typical eight-block landing page:

| | Input | Output | Approx. cost |
|---|---|---|---|
| **With RYAI** | 13K | 7.5K | **$0.15** |
| Generating from scratch (incl. ~2.5 rounds of rework) | 30K | 60K | **$0.99** |

A single component averages ~10,000 characters of TSX. Fetching two of them costs about
**1,166 characters** of context — only the download URLs come back, the code goes to disk.

### It asks before it plans

No plan comes out of a one-line request. The skill asks one question at a time — who the
site is for, what a visitor must be able to do, which pages they already know they need —
and settles the **style direction** before it searches, because the same hero exists in a
dozen visual languages and picking one after the fact means searching twice.

Five questions at most, none of them jargon:

> What must a visitor be able to do here? — *not* "do you need a backend"
> What should it feel like? — *not* "neumorphism or brutalism"

Stack, routing and file layout are decided for you. You answer what the site *does* and
what it should feel like.

### The blocks are real, not descriptions of blocks

Every block in your plan is a real item found by searching the library — never a slug
the model invented. 57% ship working React + Tailwind code with their dependency list;
the rest ship a detailed prompt to generate from.

---

## What's in the library

**1,600+ items**, browsable at [motionsites.dev](https://motionsites.dev):

| Kind | What it is |
|---|---|
| `sections` | Page blocks — hero, pricing, testimonials, FAQ, footer, features… |
| `sites` | Whole single-page sites |
| `apps` | Dashboards, mobile app UIs, tool interfaces |
| `backgrounds` | Looping background video and gradients |
| `skill-mcp` | A curated index of other people's agent skills and MCP servers |

Two collections: **Motionsites** (700+) and **Jiro** (1,000+). Built with React,
TypeScript, Tailwind CSS, Framer Motion / Motion, GSAP and Lucide.

---

## How it works

### 1. Plan

"I want to make a site for my coffee shop" becomes a `PROJECT.md` with a real block
named for every section:

```markdown
# Coffee shop site
Stack: Next.js + Tailwind
## Home
- [ ] hero      — coffee-shop-header-laounge   (code)
- [ ] features  — bento-grid-stats             (code)
- [ ] pricing   — nimbus-pricing               (prompt)
```

### 2. Build

`(code)` blocks download to disk. `(prompt)` blocks get generated from their body, one
at a time. Dependencies install once, as a union.

---

## MCP tools

| Tool | Auth | Returns |
|---|---|---|
| `search_prompts` | none | Matching blocks: title, description, preview, whether it ships code, which tier it needs |
| `get_prompt` | API key + permanent pass | One prompt body, for blocks with no prebuilt code |
| `fetch_blocks` | API key + permanent pass | One signed download URL per file, plus dependencies — code never enters context |
| `get_scaffold` | API key + permanent pass | Git clone URLs for a full starter template |

An API key alone is not enough: `get_prompt`, `fetch_blocks` and `get_scaffold` check
your membership on every call. Two levels:

- **MCP calls are lifetime-only.** `get_prompt`, `fetch_blocks` and `get_scaffold` work
  for permanent (lifetime) passes; a yearly pass of any tier gets
  `{"error":"membership_required","tier":"lifetime"}`. `search_prompts` stays free.
- **In the browser**, the ladder is unchanged — a yearly pass opens ordinary blocks —
  except the Skill / MCP guides (`kind: "skill-mcp"`), which are lifetime-only there too.

API keys are created at
[motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys) and
sent as `Authorization: Bearer sk-ryai-...`.

## Status

| Piece | State |
|---|---|
| `ryai-plan` / `ryai-build` skills | Works today |
| `AGENTS.md` for other tools | Works today |
| `search_prompts` | **Live** — free, no account |
| `get_prompt` / `fetch_blocks` / `get_scaffold` | **Live** — needs an API key + permanent pass |

Everything is live. Searching needs no account; fetching bodies, code and scaffolds
needs an API key **and a permanent pass**, both from
[motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys).

---

## Pricing

Browsing and searching are free; fetching bodies, component code and scaffolds needs a
membership. Current tiers (the site is authoritative):

| Tier | Covers | Annual | Lifetime |
|---|---|---|---|
| Motionsites prompts | The site's prompt library | ¥59 / $39 | ¥99 / $69 |
| 21st.dev + ReactBits | Brand component column | ¥99 / $69 | ¥159 / $109 |
| Opus video | Opus video column | ¥99 / $49 | ¥139 / $89 |
| JiroMax + Motionsites | Two-site prompt bundle | ¥159 / $109 | ¥219 / $149 |
| All-access | Every column and source | ¥258 / $179 | ¥388 / $269 |

How access works:

1. **Browsing on the site follows the tier ladder.** A yearly pass opens its own column;
   uncovered columns prompt an upgrade.
2. **MCP fetching is permanent-pass only.** Any lifetime pass (main or column) works;
   a yearly pass of any tier returns `{"error":"membership_required","tier":"lifetime"}`.
   `search_prompts` stays free.
3. **The Skill / MCP guides are permanent-pass only on the site too** — yearly passes,
   including all-access annual, cannot open them.

See [motionsites.dev](https://motionsites.dev) or [ryai.ai](https://ryai.ai).

## Links

- **Library & membership** — [motionsites.dev](https://motionsites.dev) · [ryai.ai](https://ryai.ai)
- **Browse prompts** — [motionsites.dev/prompts](https://motionsites.dev/prompts)
- **Create an API key** — [motionsites.dev/dashboard/mcp-keys](https://motionsites.dev/dashboard/mcp-keys)

## License

MIT — see [LICENSE](LICENSE). The plugin is open source; the prompt and component
library it connects to is a paid product.
