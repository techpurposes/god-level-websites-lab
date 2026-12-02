# god-level-websites-lab

Tested workflows for building high-end websites with AI. Every command here is non-interactive, so a person or an agent (Codex, Claude Code) can run it.

Live demos (Cloudflare Pages, free):
- https://lab-scroll-scrub.pages.dev  (video -> frames -> scroll-scrubbed hero)
- https://lab-three-hero.pages.dev    (procedural Three.js scene driven by scroll)

## Layout
- `AGENTS.md`  : rules an agent must follow when working in this repo.
- `workflows/` : step-by-step recipes with tool, input and output per step.
- `skills/`    : agent skill files (SKILL.md format) you can copy into `.claude/skills/` or `.agents/skills/`.
- `demos/`     : source of the demos (text only).

## Quick checks (free, offline)
    npx --yes impeccable telemetry off
    npx --yes impeccable detect path/to/index.html     # flags AI-slop: overused fonts, purple gradients, buzzwords, low contrast
