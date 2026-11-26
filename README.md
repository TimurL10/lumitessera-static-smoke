# Lumitessera static smoke site

This directory is the source for a separate **public** GitHub repository used only for G2.03. It contains ready-to-serve files in `dist/` and has no build step, package manager, scripts, or runtime.

Coolify settings for the standalone repository:

- Source: public GitHub repository, branch `main`.
- Build pack: **Static**.
- Base Directory: `/dist` (the Static build pack copies these ready files into its Nginx image).
- Deploy: manual for the first check.

The deployed page must show the heading “Статический сайт опубликован”. `/styles.css` and `/assets/mark.svg` must return HTTP 200. The HTML contains `LUMITESSERA_STATIC_SMOKE_G2_03` as a stable verification marker.

No DNS change is needed for G2.03. Check the deployment logs and the resulting static container first; configuring the project subdomain and HTTPS belongs to G2.04.
