# El Campechano Taco: demo website

Concept site for **El Campechano Taco**, 112 Co Rd 214, Liberty Hill, TX 78642, (512) 954-8473.
Live: https://corbancarroll-1.github.io/el-campechano-taco-demo/

## The pitch
Google shows "Add website": 4.9 stars from 130 reviews, but no menu, prices or hours anywhere except Maps photos. This site puts the full priced menu, live open/closed status and a call-ahead form in one place.

## What's real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.9★/130, hours (Tue–Sat 6–9:30, Sun 7–3, Mon closed) | Google Maps + the truck's own hours sign |
| Menu and every price | The truck's menu board (Google Maps photo, Apr 2026) |
| Carnitas / chicharrón / tinga / fajita taco price | **Guess $3.50** (added by hand, no price) |
| Online order form | **Proposal**, not wired |
| Photos | Google Maps customer photos |

Look: Shrikhand + Manrope, chili red / marigold / charcoal, flame-truck poster look.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL Open Font License 1.1, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. Hours JSON is validated before use and rendered with `textContent` only. Forms have a honeypot and client-side checks; they send nothing yet.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled form fields with inline errors, count-ups announce only the final number, every animation off under `prefers-reduced-motion`. axe-core (WCAG 2 A/AA): 0 violations.
- Live "Open now / Closed" pill in Central Time from `data/hours.json`: the owner edits one file.

## Before going live
- Confirm everything marked with a dotted underline on the page (listed above).
- Wire the form to a real inbox or SMS service and validate on the server too; add that host to `connect-src` / `form-action`.
