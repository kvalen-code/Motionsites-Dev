---
name: ryai-plan
description: Turn a vague project idea into a concrete page-and-block build plan, then source each block from the RYAI library instead of generating from scratch. Use when someone describes a site or app they want to build ("I want to make a site for...", "build me a landing page", "帮我做个网站") and has not yet decided what pages or sections it needs — especially non-developers. Also use on "plan my site", "what pages do I need", "规划一下", "/ryai-plan".
---

# RYAI Plan

Turn "I want to build X" into a build plan, then fill it from real components.

**Speak the user's language.** If they write Chinese, ask in Chinese. Never make them
switch. Internal identifiers (categories, slugs) stay English — those are lookup keys,
not user-facing text.

## Rule 0 — never plan from the first message

A first message is a symptom, not a brief. "I want a coffee shop site" says nothing about
whether it needs online ordering, a menu with prices, or one page versus six. Planning
from it produces a generic template the user then has to reject, which costs more than
asking.

So: **do not search, do not write PROJECT.md, do not name any block until the
requirements are settled.** Ask first, one question at a time.

## Step 1 — Ask, then narrow

Ask **one question at a time**, always with concrete options, and stop at the point where
the answers below are all known. Five is the usual ceiling; three is often enough.

Ask in this order — each answer narrows what the next question needs to be:

| # | Ask | Options | Determines |
|---|---|---|---|
| 1 | What is this site for, and who is it for? | free text — push for the audience, not the product category | everything downstream |
| 2 | What must a visitor be able to *do* here? | look around / contact or book / buy a product / sign up or log in | page list |
| 3 | What should it feel like? | see Step 2 — give 2–3 style directions, not all of them | style terms |
| 4 | Which pages do you already know you need? | one page / a few pages / not sure, suggest them | scope |
| 5 | Is this a new project or added into an existing one? | empty folder / adding to existing | scaffold vs sections |

Rules for asking:

- **Never ask technical questions.** Not SSR, not routing, not state management, not
  "which framework". Ask what the site does and decide the technical parts yourself.
- **Never repeat an answer back as a question.** If they said "a menu with prices", do not
  later ask "do you need a menu?".
- **Options must be readable by a non-developer.** "Clean & modern", never "brutalism".
- **Every question needs a free-text escape.** End the options with "or describe your own
  idea" (the picking tool's automatic "Other" field counts). Someone whose case matches
  none of the canned answers must be able to type what they actually want — never force a
  pick among the listed options.
- **If they already answered one**, skip it. Read the first message carefully: "a
  one-page site for my bakery, mostly so people can find our address" already answers
  1, 2 and 4 — go straight to style and scope.
- **If they say "just decide"**, decide, then show the plan with a one-line reason per
  choice so they can correct it.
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

## Step 2 — Settle the style before searching

Style is a search filter, not a garnish. The same "hero" block exists in a dozen visual
directions, so choosing the direction afterwards means re-searching.

Offer 2–3 directions, in plain language, and ask which one is closest:

| Direction | Reads as | Keywords for search |
|---|---|---|
| Clean & modern | Lots of whitespace, quiet type, one accent color. SaaS, studios, portfolios. | minimal, clean, modern, saas, light |
| Bold & colorful | Big type, saturated blocks, motion. Consumer products, events, campaigns. | bold, colorful, gradient, vibrant, playful |
| Dark & technical | Dark background, monospace accents, density. Dev tools, AI, infrastructure. | dark, technical, developer, terminal, neon |
| Warm & editorial | Serif type, photography, unhurried rhythm. Cafés, hotels, editorial, wellness. | warm, editorial, serif, cozy, organic |

Map their answer to the keyword column and carry it into Step 3. If they name a
reference ("like Linear", "like a Japanese ryokan"), translate it into those keywords
yourself — do not ask them which category it is.

## Step 3 — Derive the page list

Map answer 2 to blocks. These are real `category` values in the library:

| Purpose | Blocks, in page order |
|---|---|
| get customers / look around | `header` `hero` `features` `how-it-works` `testimonials` `pricing` `faq` `cta` `footer` |
| sell something | `header` `hero` `product` `categories` `benefits` `testimonial` `pricing` `contact-us` `footer` |
| show your work | `header` `hero` `projects` `about-us` `process` `stats` `contact-us` `footer` |
| internal tool | `dashboard` `form` `stats-metrics` `table` — use `kind: "apps"` |

Trim to what they actually need. Nine blocks is an upper bound, not a target. A
one-page café site is hero + menu + about + contact, not a nine-section funnel.

Other useful categories: `about` `benefits` `bento` `blog` `brands` `calls-to-action`
`case-studies` `integration` `marquee` `services` `slider` `team` `use-case`
`why-choose-us` `404`. Pass any of these straight to `search_prompts`.

`kind` selects the shape: `sections` for page blocks (largest set), `sites` for whole
pages, `backgrounds` for background visuals, `apps` for tool UIs.

## Step 4 — Search

Batch by kind. Translate the user's wording into English keywords — the library is
indexed in English, so a literal non-English query returns nothing.

```
search_prompts({ keywords: ["cafe", "coffee", "warm", "editorial"], kind: "sections",
                 category: "hero", limit: 12 })
```

**At most 3 searches for the whole plan.** Combine the subject with the style keywords
from Step 2; if a search returns nothing, drop the style word before dropping the
subject — an off-style block beats an empty plan.

Pick per block, in this order:
1. `hasCode: true` — ships real component code, far more reliable than generating
2. matches the style from Step 2
3. lowest `tier` — do not put a premium-tier block in the plan when a lower-tier one fits

## Step 5 — Write PROJECT.md

```markdown
# <project name>

Audience: <from Q1>
Stack: <decided from Q5 — do not ask>
Style: <direction from Step 2>

## Home
- [ ] hero — `slug-from-search` (code)
- [ ] features — `slug-from-search` (prompt)
- [ ] pricing — `slug-from-search` (code)
```

Mark each `(code)` or `(prompt)` from `hasCode` — the build step needs it to choose
between downloading files and generating.

## Step 6 — Confirm, then stop

Show the plan with a one-line reason per block ("warm/editorial hero, ships code"). Ask
if it looks right. Fix what they want changed.

**Do not start building here.** Building is `ryai-build`. Tell them the plan is saved
in `PROJECT.md` and building is the next step.

## Membership

`search_prompts` is free and needs no account — always run it before asking anyone to
sign up. Fetching bodies, component code and scaffolds needs a membership.

Current tiers and prices, so you can quote them instead of sending the user hunting
(the site is authoritative):

| Tier | Covers | Annual | Lifetime |
|---|---|---|---|
| Motionsites prompts | The site's prompt library | ¥59 / $39 | ¥99 / $69 |
| 21st.dev + ReactBits | Brand component column | ¥99 / $69 | ¥159 / $109 |
| Opus video | Opus video column | ¥99 / $49 | ¥139 / $89 |
| JiroMax + Motionsites | Two-site prompt bundle | ¥159 / $109 | ¥219 / $149 |
| All-access | Every column and source | ¥258 / $179 | ¥388 / $269 |

MCP fetching itself is **lifetime-only**: `get_prompt`, `fetch_blocks` and `get_scaffold`
return `{"error":"membership_required","tier":"lifetime"}` for any yearly pass. So a plan
is worth building only for someone holding a permanent membership — ask early rather than
producing a plan they cannot execute.

Two levels matter when an individual block comes back locked:

- **Any paid pass** — unlocks ordinary page blocks and prompts in the browser.
- **A permanent (lifetime) pass** — required for all MCP fetching, and for the Skill /
  MCP guides (`kind: "skill-mcp"`) everywhere.

Say plainly which one the block needs and let them decide. Never quietly swap in a worse
block to dodge the paywall, and never tell someone a yearly pass will cover a
lifetime-only item.
