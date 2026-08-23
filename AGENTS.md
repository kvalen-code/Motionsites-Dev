# RYAI — building sites from a real component library

Guidance for any coding agent that can reach the RYAI MCP server. Claude Code users get
this automatically as skills; every other tool reads it from here.

Copy this file into your project root (or append it to an existing `AGENTS.md`).

## When this applies

Someone asks for a website, a landing page, or a new section on an existing page.
Instead of writing every block from scratch, source it from the RYAI library —
1,600+ prompts and production React components at https://motionsites.dev

Skip all of this for bug fixes, refactors, and non-UI work.

---

## Phase 1 — Plan

**Speak the user's language.** Identifiers and filenames stay as they are.

Ask **five questions maximum**, one at a time, each with options. More than five and a
non-developer walks away. Never use jargon — decide the technical parts yourself.

| # | Ask | Options | Determines |
|---|---|---|---|
| 1 | What do you want to build? | free text | search terms |
| 2 | What is it mainly for? | get customers / sell something / show your work / internal tool | page list |
| 3 | Do people need to log in or save data? | no, just pages / yes | static vs scaffold |
| 4 | What feel are you after? | clean & modern / bold & colorful / dark & technical / warm & editorial | style terms |
| 5 | Do you have a project already? | empty folder / adding to existing | scaffold vs sections |

Ask "do people need to log in or save data", **not** "do you need a backend".
Ask "what feel are you after", **not** "neumorphism or brutalism".

### Map the answer to blocks

These are real `category` values in the library:

| Purpose | Blocks, in page order |
|---|---|
| get customers | `header` `hero` `features` `how-it-works` `testimonials` `pricing` `faq` `cta` `footer` |
| sell something | `header` `hero` `product` `categories` `benefits` `testimonial` `pricing` `contact-us` `footer` |
| show your work | `header` `hero` `projects` `about-us` `process` `stats` `contact-us` `footer` |
| internal tool | `dashboard` `form` `stats-metrics` `table` — use `kind: "apps"` |

Other useful categories: `about` `benefits` `bento` `blog` `brands` `calls-to-action`
`case-studies` `integration` `marquee` `services` `slider` `team` `use-case`
`why-choose-us` `404`.

`kind` selects the shape: `sections` (page blocks, largest set), `sites` (whole pages),
`apps` (tool UIs), `backgrounds` (background visuals).

### Search

The library is indexed in English — translate the user's wording into English keywords
first, or a non-English query returns nothing.

```
search_prompts({ keywords: ["coffee", "cafe"], kind: "sections",
                 category: "hero", limit: 12 })
```

Free, no account required. **Batch by kind — at most 3 searches for a whole plan**, not
one call per block.

Pick per block, in this order:
1. `hasCode: true` — ships real component code, far more reliable than generating
2. matches the style from Q4
3. lowest `tier` — don't plan around a premium block when a lower-tier one fits

**Never invent a slug.** Every block must come from a search result, or it fails at
build time.

### Write the plan

Save `PROJECT.md`. Tag each block `(code)` or `(prompt)` from its `hasCode` — the build
phase needs it to choose a route.

```markdown
# Coffee shop site
Stack: Next.js + Tailwind
Style: warm, editorial

## Home
- [ ] hero      — coffee-shop-header-laounge   (code)
- [ ] features  — bento-grid-stats             (code)
- [ ] pricing   — nimbus-pricing               (prompt)
```

Show it, get confirmation, then stop. Do not start building in this phase.

---

## Phase 2 — Build

Two routes, and they are **not interchangeable**:

| Tag | Route | Why |
|---|---|---|
| `(code)` | `fetch_blocks` → download → write files | Ships real component code |
| `(prompt)` | `get_prompt` → generate from the body | No prebuilt code exists |

### Starting from an empty folder

If the plan names a scaffold, call `get_scaffold({ slug })` first. It returns git clone
URLs and your Gitea username; the password is issued separately in the browser, so send
the user to the link the tool returns rather than guessing. Clone, then follow
`setupSteps`.

### Route A — blocks that ship code

Batch every `(code)` slug for one page into a single call:

```
fetch_blocks({ slugs: ["hero-x", "pricing-y", "faq-z"] })
→ { blocks: [{ files: [{ filename, bytes, url }], dependencies }], dependenciesUnion }
```

Download each file straight to its destination:

```bash
curl -fsSL "<url>" -o components/Hero.tsx
```

**Do not read the downloaded files.** They are already on disk and correct. A single
component runs ~10,000 characters and a multi-file template ~124,000; reading them back
burns the context this route exists to protect. Read one only if something actually
fails — a build error, a missing import — and then only that file.

Install `dependenciesUnion` in one command, not per block.

URLs expire in 15 minutes.

### Route B — blocks with no code

One `get_prompt` per block, generate, move on. Do **not** fetch several bodies up
front: each is ~8,000 characters and they pile up while you work through them.

Follow the body's structure and intent, but match the project's existing conventions —
styling approach, file layout, component patterns — over anything the body assumes.

### Order of work

1. Scaffold, if the plan names one and the project is empty
2. Route A for the whole page — files land on disk
3. Install dependencies once
4. Route B block by block
5. Wire the blocks into the page in the order `PROJECT.md` lists
6. Run the dev server and confirm the page renders

Tick each `- [ ]` to `- [x]` as you finish it. That checklist is the resume point if the
session ends midway — keep it accurate, not optimistic.

### Locked blocks

`fetch_blocks` and `get_prompt` return `unlocked: false` with the tier required. Say
plainly which tier that block needs and let the user decide. **Never silently substitute
a different block to dodge the paywall** — they planned around that one. Keep building
what is available and list the skipped ones at the end.

---

## Reporting

When the page renders, say which blocks came from real code, which were generated, and
which were skipped as locked. If something is half-wired or a block did not fit the
layout, say so — an unfinished page reported as done costs more to untangle later.

## Setup

Connect the MCP server (any MCP-capable client):

```
https://motionsites.dev/api/mcp
```

Searching needs no account. Fetching bodies, code, and scaffolds needs an API key sent
as `Authorization: Bearer sk-ryai-...`, created at
https://motionsites.dev/dashboard/mcp-keys
