# Verify

| Claim | How tested | Result |
| --- | --- | --- |
| Local clean install, typecheck and production build succeed | `npm ci && npm run typecheck && npm run build`, Node 22.22.3 | Passed 2026-12-01. Vite 6.4.6, build 91 ms. |
| CI passes | GitHub Actions run 46673119597 on commit 5f11c83 | Passed. |
| Deployed page loads and displays Shipfolio | GitHub Pages deployment run 46673119577 | Failed: Pages is not enabled; configure-pages returned 404. Live rendering not verified. |
