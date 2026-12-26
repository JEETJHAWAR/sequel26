# SEQUEL 26

**This site is an archive.** It was the registration site for SEQUEL 26, the BMS
Freshers night at IIM Kozhikode, Kochi Campus (Sunday 20 September 2026).

It now only shows what the site was. Nothing on it collects, sends or stores anything:
no registration, no payments, no backend calls, no contact link, no admin page.

## Files

| File | Role |
|---|---|
| `index.html` | The page: static HTML, its own CSS, and a scroll-in animation. |
| `style.css` | Design tokens and shared components. |
| `pass.js` | Draws the sample pass on a canvas. |
| `fonts/`, `images/` | Self-hosted, used by the page. `cover-ended.jpg` is the link preview (WhatsApp caches by file name, so rename it if it changes). |

The last working version (registration, admin panel, backend script) is commit `0710ae2`.

## Rules

- Do not add registration, payments, payment IDs or QR codes, or tracking to this page.
- **Never** put an admin password in any file in this repo.
- No build step, external scripts or analytics.
- Use **relative** paths (the site is served from `/sequel26/`). Only the `og:` meta
  tags use absolute URLs.
- Test at 390px wide before shipping.
