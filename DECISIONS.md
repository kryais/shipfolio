# Decisions

## 2026-12-01 — Skill install

The requested skills CLI did not install the skill; it skipped the repository's skills for missing frontmatter. Read the complete skill directly from its raw URL instead. Node was v22.22.3.

## 2026-12-01 — Skill versus corridor

For M1, adopt the skill's layer budget, no fixed background attachment, performance profiling, reduced-motion requirements, and eager loading for the first three parallax images as specified in the brief. Override its scroll-timeline recommendation because reciprocal projection and its cap need per-frame calculation. Keep the perspective rate differential, omit Intersection Observer reveals, and use a spatial narrative rather than hero/features/CTA. These are design decisions, not implemented or measured yet.

## 2026-12-01 — M0 deploy target

Chose GitHub Pages with Actions over another static host. The deployment workflow runs on main and the current working branch, and Vite uses a relative base so assets resolve under the project path. The GitHub integration received HTTP 403 trying to enable Pages through the API; the deployment workflow failed at configure-pages because Pages is disabled. An administrator must enable it in repository settings.

On retry, Pages was enabled, but the github-pages environment only allows main to deploy. Adding the current branch through the API returned HTTP 403; administrator action is required. No branch restrictions were bypassed.

The Vite dev server allows `.e2b.app` preview hosts for the sandbox; this does not configure production hosting.
