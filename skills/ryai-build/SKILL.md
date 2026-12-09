---
name: ryai-build
description: Build the pages in a PROJECT.md plan by pulling real components and prompts from the RYAI library instead of writing every block from scratch. Use after ryai-plan has written a PROJECT.md, or when someone says "build the plan", "start building", "开始搭", "/ryai-build". Also use when a project already has a PROJECT.md with an unchecked block list.
---

# RYAI Build

Work through `PROJECT.md` one block at a time, sourcing each from the library.

**Speak the user's language.** Identifiers and filenames stay as they are.

## Before starting

Read `PROJECT.md`. No plan file → run `ryai-plan` first, do not improvise a page list.

If the file has no `Style:` line, or the plan is a bare list of block names with nothing
about audience or feel, the requirements were never settled. Do not guess the style from
the block names — ask one question ("what should it feel like — clean & modern, bold &
colorful, dark & technical, or warm & editorial? Or describe your own idea.") and write
the answer into the file before touching code. Always leave the free-text escape open:
the four directions are shortcuts, not a closed menu. Ask it once: if no answer comes
back, pick the direction that fits the audience, record it in `PROJECT.md` with a note
that it is an assumption, and continue — do not ask the same question again. A plan built
on an assumed style gets thrown away, but a plan stalled on a repeated question is worse.

Every block line carries `(code)` or `(prompt)`. That tag decides the route, and the two
routes are not interchangeable:

| Tag | Route | Why |
|---|---|---|
| `(code)` | `fetch_blocks` → download → write files | Ships real component code |
| `(prompt)` | `get_prompt` → generate from the body | No prebuilt code exists |

## Route A — blocks that ship code

Batch every `(code)` slug for one page into a single `fetch_blocks` call.

```
fetch_blocks({ slugs: ["hero-x", "pricing-y", "faq-z"] })
→ { blocks: [{ files: [{filename, bytes, url}], dependencies }], dependenciesUnion }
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

## Route B — blocks with no code

One `get_prompt` per block, generate, move on. Do not fetch several bodies up front:
each is ~8,000 characters, and they pile up in context while you work through them.

```
get_prompt({ slug: "hero-x" }) → { content, dependencies }
```

Follow the body's structure and intent, but match the project's existing conventions —
styling approach, file layout, component patterns — over anything the body assumes.

## Starting from an empty folder

If `PROJECT.md` names a scaffold, call `get_scaffold({ slug })` before anything else.
It returns git clone URLs and your Gitea username; the password is issued separately in
the browser, so if you do not have it, send them to the link the tool gives back rather
than guessing. Clone, then follow `setupSteps`.

Adding to an existing project? Skip this entirely — go straight to the routes above.

## Order of work

1. Scaffold first if `PROJECT.md` names one and the project is empty
2. Route A for the whole page — files land on disk
3. Install dependencies once
4. Route B block by block
5. Wire the blocks into the page in the order `PROJECT.md` lists
6. Run the dev server and confirm the page renders

Tick each `- [ ]` to `- [x]` in `PROJECT.md` as you finish it. That checklist is the
resume point if the session ends midway — keep it accurate, not optimistic.

## When a block is locked

Two different failures, and they are not the same:

- **`{"error":"membership_required","tier":"lifetime"}`** — the account has no permanent
  pass. Every `get_prompt` / `fetch_blocks` / `get_scaffold` call needs one: MCP access
  is lifetime-only, and a yearly pass of any tier does not work. Stop and tell the user;
  retrying the same call will keep failing. `search_prompts` still works, so keep
  planning with it. Prices, per tier: annual ¥59–¥258 ($39–$179), lifetime ¥99–¥388
  ($69–$269) — all-access is the top row; quote the exact tier at
  https://motionsites.dev/membership instead of guessing.
- **`{"unlocked":false,"tier":"..."}`** — the account has a permanent pass but this one
  item sits above it. `tier: "lifetime"` means the same thing as above for the Skill / MCP
  guides (`kind: "skill-mcp"`); `"member"` / `"blocks"` / `"all"` / a column name means a
  pass of that scope.

Say plainly which one the block needs and let them decide. Never silently substitute a
different block to dodge the paywall — they planned around that one. Keep building the
blocks that are available and list the skipped ones at the end.

## Reporting

When the page renders, say which blocks came from real code, which were generated, and
which were skipped as locked. If something is half-wired or a block did not fit the
layout, say so — an unfinished page reported as done costs more to untangle later.
