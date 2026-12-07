# RNDigital — Brand & Website Preview

**راهبرد نوین دیجیتال** · **Modern Digital Strategy**

This repository is the working source of truth for the RNDigital visual identity and the independent website preview.

## Current identity
- Brand: **RNDigital**
- Persian name: **راهبرد نوین دیجیتال**
- English descriptor: **Modern Digital Strategy**
- Domain spelling supplied by the owner: **rndigital.ir**
- Positioning: strategic, technology-led, precise and future-facing.

## Repository map
- `brand/` — editable SVG master marks, brand guide and design tokens.
- `website-preview/` — independent multi-page HTML/CSS/JS preview for review only.
- `docs/` — migration audit and release notes.

## Brand palette
| Role | Hex |
|---|---|
| Navy | `#0B1F4A` |
| Brand blue | `#0878E8` |
| Light blue | `#38BDF8` |
| Amber accent | `#F59E0B` |
| Light surface | `#F4F7FC` |
| Muted text | `#64748B` |

## Status
This is a **conceptual review release**, not final brand approval. The logo's Persian lettering still needs conversion to paths and visual checks at real sizes. Website preview content is not a production website. The repository currently tracks editable SVG masters; PNG exports remain in the local brand-kit folder and can be added in a later binary-asset pass.

## Safety / publishing boundary
- No production website files, domain settings, DNS, or Cloudflare deployment are changed by this repository update.
- Do not publish or migrate the preview until the owner explicitly approves the brand and gives a separate instruction to update the live website.
- The contact form in the preview is local-only; it does not transmit submissions.
- News is illustrative/draft content, not a live feed.
- Privacy text is a draft and must match the eventual real data flows before publication.

## Preview files
- [Home page HTML](website-preview/index.html)
- [Stylesheet CSS](website-preview/styles.css)
- [JavaScript](website-preview/app.js)
- [Brand guidelines](brand/RNDigital-Brand-Guidelines-fa.md)
- [Migration audit](docs/RNDigital-Site-Migration-Audit-fa.md)

## Open in browser
Download the complete repository ZIP, extract it, then open `website-preview/index.html`. Do not open the HTML file alone from GitHub's source viewer: GitHub displays source code there and does not render the CSS preview. Keep the `brand/` folder beside `website-preview/` so relative logo paths resolve.
