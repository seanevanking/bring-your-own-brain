---
name: bring-your-own-brain
description: >-
  Set up a personal context "brain" — a markdown wiki an AI agent reads and keeps
  current, shaped to how you work. Use when someone wants to start a second brain,
  give their AI persistent context about them, build a personal knowledge base for
  AI, or "bring their own brain." Scaffolds the folder (Karpathy's wiki pattern),
  interviews them to shape it, and seeds it from their past chats.
---

# Bring Your Own Brain — starter

This sets someone up with a personal context layer their AI can read and keep current:
a folder of markdown files (Andrej Karpathy's wiki pattern), shaped to how *they* work,
and seeded from conversations they've already had. No database, no server — just files
and an agent.

Run this with a coding agent that can read and write files in a folder (Claude Code, or
Claude Desktop with file access). Go through the three phases **in order**. Don't skip the
interview — that's the part that makes the brain theirs instead of generic.

## When you're done, they'll have
- A `brain/` folder scaffolded with the wiki pattern.
- An `AGENTS.md` that tells any agent how to use it.
- Their first wiki pages, filled in from a short interview + their past chats.
- A simple loop: the agent reads the brain at the start of a session and writes back what
  it learned at the end — so it stays current without being maintained by hand.

---

## Phase 1 — Scaffold (2 minutes)

Ask where they want it (default `~/brain`). Then create exactly this — keep it light;
don't create folders they won't use yet:

```
brain/
├── AGENTS.md      # how an agent should use this brain (use the template below)
├── index.md       # the map: what's here and where things go
├── inbox.md       # quick capture; triage into wiki/ later
├── raw/           # drop sources here (chat exports, notes, transcripts)
└── wiki/          # the synthesized pages the agent actually reads
    ├── profile.md # who they are, how they work
    ├── people.md  # the people their AI should know about
    ├── now.md     # what they're working on right now
    └── domains.md # the areas they work in
```

Copy `templates/AGENTS.md` into `brain/AGENTS.md`. Leave the `wiki/` pages as empty
stubs with a single H1 — the next phases fill them in.

## Phase 2 — Interview (5–10 minutes)

Before writing anything substantive, **ask, don't assume.** Ask one or two questions at a
time, conversationally, and let them ramble — the goal is their real context, not tidy
answers. Cover:

1. **Who are you, and what do you actually do?** (role, what a normal week looks like)
2. **The 3–5 areas you spend the most time in.** (these become `domains.md`)
3. **The people your AI should know** — colleagues, clients, collaborators — and how you
   relate to them. (→ `people.md`)
4. **What are you in the middle of right now?** (→ `now.md`)
5. **What do you find yourself re-explaining to the AI over and over?** (this is the tax —
   capture it first; it's the highest-value context)
6. **What beliefs or principles guide how you work?** (→ `profile.md`, a short "how I think")
7. **How do you want this organized** — by project, by domain, by person? Shape it to how
   *they* think, not a template.

Then draft the four `wiki/` pages from their answers. Write in *their* voice and words
where you can. Show them each page; let them correct it. Don't over-structure — a few
clear paragraphs beats an elaborate schema on day one.

## Phase 3 — Seed from past chats (10 minutes)

Most of their context already exists in conversations they've had. Pull it in:

1. **Export recent chats.**
   - ChatGPT: Settings → Data controls → Export data (arrives by email as a zip).
   - Claude: Settings → export, or point the agent at recent Project files / saved chats.
2. **Drop the export into `raw/`.**
3. Have the agent **read through it and pull out**: recurring topics, the people who keep
   coming up, decisions made, and anything they clearly believe or keep repeating.
4. **Draft wiki pages from it** — extend `domains.md`, `people.md`, `profile.md`. Always
   ask before committing: "I found these five things — keep, edit, or drop?"
5. Anything uncertain goes to `inbox.md` for them to triage later, not into the wiki.

Keep `raw/` around — it's the source you can always check the synthesized pages against.

## Set up the loop (so it stays current on its own)

The brain is only useful if it loads at the start and grows at the end. The `AGENTS.md`
template already tells the agent to:
- **On start:** read `index.md`, then the `wiki/` pages relevant to the task.
- **On close:** if the session decided something or taught it something, append it to the
  right `wiki/` page (or to `inbox.md` if unsure). Cite back to `raw/` when it can.

If their tool supports saved skills, suggest turning each half into a one-word command
(e.g. a `load-brain` skill and a `close-thread` skill) so they don't have to remember.

## Day to day
- Start sessions with the brain loaded (or run `load-brain`).
- Dump anything raw into `inbox.md` or `raw/` the moment it happens — triage later.
- At the end of anything that mattered, let the agent write it back.
- Every week or two, skim `inbox.md` and fold the keepers into `wiki/`.

That's it. It starts light and grows around how they actually work. Theirs will look
nothing like anyone else's — that's the point.
