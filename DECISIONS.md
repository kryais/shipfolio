# Decisions

Dated log of assumptions and deviations from the brief or the skill.

## 2026-12-01 — Skill install

`npx -y skills add Intense-Visions/harness-engineering --skill design-parallax-scroll --agent claude-code` did not install: every skill in that repo is skipped by the CLI for missing `name`/`description` frontmatter. Fell back to reading `SKILL.md` directly from `raw.githubusercontent.com`, as the brief allows. Read in full (3 chunks) before writing code. Node is v22.22.3, so the Node 20 `fs/promises`/`glob` crash does not apply.

## 2026-12-01 — M0 deploy target

GitHub Pages with Actions source. `deploy.yml` triggers on `main` and `arena/*` so the M0 branch deploys without waiting for a merge to `main`. Vite `base: './'` so the build works under `https://kryais.github.io/shipfolio/` and under any preview host.
