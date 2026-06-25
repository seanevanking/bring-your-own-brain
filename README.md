# Bring Your Own Brain

A skill that sets you up with a personal **context layer** — a folder of markdown your AI
reads at the start of every session and writes back to at the end. No database, no server:
just files and an agent. Built on Andrej Karpathy's markdown-wiki pattern.

It runs in three phases:

1. **Scaffold** — creates the folder + an `AGENTS.md` that tells any agent how to use it.
2. **Interview** — asks you the right questions so the brain is shaped to *you*, not a template.
3. **Seed** — pulls your existing context out of the chats you've already had.

When you're done you have a `brain/` folder, an `AGENTS.md`, your first wiki pages, and a
simple loop that keeps it current without hand-maintenance.

## Use it

Drop this folder where your coding agent can read and write files — [Claude
Code](https://claude.com/claude-code), or Claude Desktop with file access — and invoke the
`bring-your-own-brain` skill, or just point the agent at `SKILL.md` and say *"set up my
brain."* Go through the three phases in order; don't skip the interview.

## Want the database version instead?

This is the lightweight, markdown on-ramp. If you'd rather stand up a Postgres + MCP brain
you own — copy-paste, no coding, ~45 minutes — adopt **Nate Jones's Open Brain (OB1)**:
(https://github.com/NateBJones-Projects/OB1)

## Credit

The wiki pattern is [Andrej Karpathy's](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f); this skill packages
the scaffold → interview → seed-from-your-chats workflow around it.

---

Built for the *Bring Your Own Brain* talk — Sean King, AI + Product Colorado.
