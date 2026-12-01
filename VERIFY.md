# Verify

| Claim | How tested | Result |
| --- | --- | --- |
| Local clean install, typecheck and production build succeed | `npm ci && npm run typecheck && npm run build`, Node 22.22.3 | Passed 2026-12-01. Vite 6.4.6, build 91 ms. |
| CI passes | GitHub Actions run 46673314999 on commit bd0d76c | Passed. |
| Deployed page loads and displays Shipfolio | GitHub Pages deployment run 46673314253, rerun after Pages enablement | Failed: github-pages environment branch policy permits only main. Live rendering not verified. |
