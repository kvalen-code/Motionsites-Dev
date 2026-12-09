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

### Rule 0 — never plan from the first message

A first message is a symptom, not a brief. "I want a coffee shop site" says nothing about
whether it needs online ordering, a menu with prices, or one page versus six. Planning
from it produces a generic template the user then has to reject, which costs more than
asking.

So: **do not search, do not write PROJECT.md, do not name a block until the requirements
are settled.** Ask first, one question at a time.

Ask **one question at a time**, always with concrete options, and stop as soon as the
answers below are known. Five is the usual ceiling; three is often enough. Each answer
narrows what the next question needs to be.

| # | Ask | Options | Determines |
|---|---|---|---|
| 1 | What is this site for, and who is it for? | free text — push for the audience, not the product category | everything downstream |
| 2 | What must a visitor be able to *do* here? | look around / contact or book / buy a product / sign up or log in | page list |
| 3 | What should it feel like? | see below — offer 2–3 directions, not all of them | style terms |
| 4 | Which pages do you already know you need? | one page / a few pages / not sure, suggest them | scope |
| 5 | Is this a new project or added into an existing one? | empty folder / adding to existing | scaffold vs sections |

Rules for asking:

- **Never ask technical questions.** Ask what the site does; decide SSR, routing,
  state management and framework yourself.
- **Never repeat an answer back as a question.** They said "a menu with prices" — do not
  later ask "do you need a menu?".
- **Options must read as plain description**, never design jargon.
- **Every question needs a free-text escape.** End the options with "or describe your own
  idea" (the picking tool's automatic "Other" field counts). Someone whose case matches
  none of the canned answers must be able to type what they actually want — never force a
  pick among the listed options.
- **Skip what they already answered.** "A one-page site for my bakery, mostly so people
  can find our address" answers 1, 2 and 4 — go straight to style and scope.
- **Ask each numbered question exactly once.** Keep the answers in order; after the
  picking tool returns, take that answer and move to the next question. Never re-open a
  question that was already answered, and never re-ask it with a fresh set of options
  because the answer seemed vague — ask a different, narrower follow-up only when a field
  is genuinely missing.
- **A canceled or empty pick is an answer.** If the picking tool returns nothing (closed,
  skipped, or no response), do not retry the same question. Take the most common option,
  say in one line "先按 X 处理，随时可以改", and continue.
- **Never narrate your own bookkeeping.** Do not print notes like "Answer 2: browse.
  Question 3: style." or restate the step list. Output only the question, plus at most
  one short sentence of context.
- **If they say "just decide"**, decide, then show the plan with a one-line reason per
  choice so they can correct it.

### Settle the style before searching

Style is a search filter, not a garnish. The same `hero` exists in a dozen visual
directions, so choosing the direction afterwards means re-searching.

| Direction | Reads as | Keywords for search |
|---|---|---|
| Clean & modern | Whitespace, quiet type, one accent color. SaaS, studios, portfolios. | minimal, clean, modern, saas, light |
| Bold & colorful | Big type, saturated blocks, motion. Consumer products, events, campaigns. | bold, colorful, gradient, vibrant, playful |
| Dark & technical | Dark background, monospace accents, density. Dev tools, AI, infrastructure. | dark, technical, developer, terminal, neon |
| Warm & editorial | Serif type, photography, unhurried rhythm. Cafés, hotels, editorial, wellness. | warm, editorial, serif, cozy, organic |

If they name a reference ("like Linear", "like a Japanese ryokan"), translate it into
those keywords yourself — do not ask which category it is.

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

`fetch_blocks` and `get_prompt` return `unlocked: false` with the tier required. Two
levels exist and they are not the same:

- **`tier: "member"` / `"blocks"` / `"all"` / a column name** — any paid pass of that
  scope unlocks it.
- **`tier: "lifetime"`** — only a **permanent** pass works. A yearly pass does not,
  however high its scope. Applies to the Skill / MCP guides (`kind: "skill-mcp"`).

Say plainly which one the block needs and let the user decide. **Never silently substitute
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

Searching needs no account. Fetching bodies, code, and scaffolds needs an API key **on an
account holding a permanent (lifetime) membership** — MCP access is lifetime-only, so a
yearly pass of any tier returns `{"error":"membership_required","tier":"lifetime"}`. Key
at https://motionsites.dev/dashboard/mcp-keys, membership at
https://motionsites.dev/membership, sent as `Authorization: Bearer sk-ryai-...`

### What access costs

Tell the user the tier and price up front instead of letting them pick blind. Current
tiers (the site is authoritative):

| Tier | Covers | Annual | Lifetime |
|---|---|---|---|
| Motionsites prompts | The site's prompt library | ¥59 / $39 | ¥99 / $69 |
| 21st.dev + ReactBits | Brand component column | ¥99 / $69 | ¥159 / $109 |
| Opus video | Opus video column | ¥99 / $49 | ¥139 / $89 |
| JiroMax + Motionsites | Two-site prompt bundle | ¥159 / $109 | ¥219 / $149 |
| All-access | Every column and source | ¥258 / $179 | ¥388 / $269 |

Three rules to state plainly:

- Browsing on the site follows the ladder: a yearly pass opens its own column, uncovered
  columns prompt an upgrade.
- MCP fetching is permanent-pass only: any lifetime pass (main or column) works, yearly
  passes return `membership_required` (`search_prompts` stays free).
- The Skill / MCP guides are permanent-pass only on the site too — a yearly pass,
  including all-access annual, cannot open them.
