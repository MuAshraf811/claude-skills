# claude-skills

Agent skills for [Claude Code](https://claude.com/claude-code).

Each top-level directory is one skill: a `SKILL.md` carrying the frontmatter and the
ordered steps, plus a `references/` folder of branch-gated material that is loaded only
when the run actually reaches it.

## Skills

| Skill | What it does |
|---|---|
| [`let-us-flutter`](let-us-flutter/) | Runs a fixed onboarding interview — architecture, state management, localization, navigation, theming, backend, local DB, networking — then scaffolds a complete, analyzer-clean Flutter project wired to those exact answers. |

## Installing

Symlink a skill into your Claude Code skills directory:

```bash
git clone https://github.com/<you>/claude-skills.git ~/claude-skills
ln -s ~/claude-skills/let-us-flutter ~/.claude/skills/let-us-flutter
```

Claude Code picks it up on the next session. Invoke it by name (`/let-us-flutter`), or
just describe the task — these skills carry model-facing descriptions, so the agent can
reach them on its own.

## Conventions

Skills here follow a few rules that keep them predictable:

- **Progressive disclosure.** `SKILL.md` holds the steps. Reference material sits behind
  a routing table and loads only on the branches that need it, so a run that picks
  `go_router` never reads the `auto_route` material.
- **Verified claims.** Anything a skill asserts about tool behaviour is checked against
  the real tool, with the version it was verified on recorded next to the claim.
  Stale ecosystem knowledge is the main failure mode for scaffolding skills.
- **Checkable completion criteria.** A skill that generates code ends by running the
  project's own verification (analyzer, tests) and fixing what it reports — not by
  declaring success.
- **Secure defaults in generated code.** Logging that would capture credentials is gated
  to debug builds, database access is parameterized, and secrets stay out of source.
