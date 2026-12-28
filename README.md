# Ciel Studio HQ

A warm beige and soft-blue agency workspace for Ciel Studio.

## Included

- Monthly content calendar with all client items visible in scrollable date cells
- 12 starter client profiles
- Reels, posts, carousels and Stories with Planned / In progress / Ready / Published statuses
- Content bank with search and filters
- Tasks assigned to Noeline and Roman, priorities, due dates and task points
- Filming visit planner with location/branch, time, owner and notes
- Invoice and payment follow-up tracker
- Team check-ins
- Monthly activity overview and client/content breakdowns
- JSON backup export/import
- Installable progressive web app shell and basic offline caching

## GitHub Pages deployment

The workflow in `.github/workflows/pages.yml` deploys the static site after pushes to `main`.

In the repository, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source if Pages is not already configured. Then open **Actions** and check the latest “Deploy Ciel Studio HQ to GitHub Pages” run.

Expected site address:

https://cielstudio.github.io/Ciel-studio-hq/

## Data and privacy

This initial hosted version stores records in the browser's local storage on the current device. It does not yet include shared cloud synchronisation, account authentication, or individual client portals. Do not store sensitive client or financial details in this version. Use the Settings page to export and import JSON backups when moving between devices.

GitHub Pages hosts the static app only. Shared team access, secure client logins and shared data need a separate backend and must be implemented before confidential client information is entered.
