---
name: bakery-website
description: Build a distinctive, fully responsive bakery / cake shop / patisserie / home-baker website with handwritten script type, a designed header and footer on every page, and bakery decorations (scallops, waves, doodles, stamps). Use for bakery, cake shop or cafe sites, or "handwriting", "cozy", "artisan" food-business styling.
---

# Bakery Website

Warm and hand-made, never a generic template. Start from `assets/starter.html` (header, footer, decorations, responsive CSS, JS). Pick ONE preset from `references/presets.md`; never mix palettes.

## 1. Brief
Ask only for bakery name + city. Defaults: `classic` preset; single `index.html` (React if the project already uses it); WhatsApp ordering; 6 products with local prices. Fill gaps from `data/bakery.json` (sample menu, hours, FAQ).

## 2. Handwriting
- Script font only for: logo, one hero word, section kickers, price tags, signatures, footer sign-off. Never body, buttons, nav, <18px or >6 words.
- Max once per screen height. Rotate −2 to −4° and overlap the heading/image beside it, with a hand-drawn SVG underline or arrow.
- Size ≥1.4× body, weight 600–700. Serif for headings, sans for body.

## 3. Header
Announcement strip · script logo + spaced tagline · 4–5 nav links with hand-drawn underline on hover/active · "Order on WhatsApp" pill · sticky with blur and scalloped bottom edge. Below 900px: hamburger opening a full-screen sheet.

## 4. Footer — identical on EVERY page
- Wavy top edge, script sign-off, rotating stamp, 4 columns (Visit, Hours with today highlighted, Order, Custom-cake form).
- **Bottom bar**: © year · FSSAI licence · Privacy · Terms · Refunds · Back to top · "Made with ♥ in <city>".
- Every page has it, incl. 404, thank-you, privacy/terms. One source: a React `<Layout>` on all routes incl. catch-all, or `partials/` + the include script in the starter.
- Sticky-footer layout (`body` flex column, `min-height:100dvh`, `main{flex:1}`) so it sits at the screen bottom on short pages.
- Mark the current page in nav and footer. Safe-area padding at the bottom.

## 5. Sections
Hero (serif headline + script word, arch photo, 2 CTAs, doodles) → product marquee → 6 bestseller cards (arch image, tilted script price) → custom cakes (3 steps) → story (polaroid + signature) → 3 reviews on tilted notes → visit (map + hours).

## 6. Responsive on every screen
Mobile-first. Designed at every width, not just unbroken:
- 320–599: 1 column, full-width stacked CTAs, smaller doodles/stamp.
- 600–899: 2-col cards and footer, hamburger.
- 900–1599: full nav, 2-col hero, 3–4 col grids, content max 1180px.
- ≥1600: max 1320px, 18px body; decorative bands stay full-bleed.
- Fluid `clamp()` type and spacing; `repeat(auto-fill,minmax(min(100%,260px),1fr))` grids.
- No horizontal scroll ever (`overflow-x:clip`, doodles kept inside on mobile).
- Tap targets ≥44px; hover effects in `@media (hover:hover)`; inputs 16px.
- `viewport-fit=cover` + safe-area insets; `dvh`/`svh`; landscape phones fit.
- Images: `aspect-ratio` + `object-fit`, lazy below the fold, `srcset`.

## 7. Decorations (use ≥3)
Scalloped edge, wavy divider, scribble underline, rotating stamp, arch mask, polaroid + tape, paper grain, gingham band.

## 8. Content and motion
- Use the user's photos; otherwise Unsplash placeholders with alt text, listed for replacement. Mark sample reviews as placeholders.
- Scroll fade-ins, marquee, stamp spin, card lift, all inside `prefers-reduced-motion: no-preference`.
- WhatsApp: `https://wa.me/<digits>?text=<encoded item>`.

## 9. Before handover
- [ ] Script only in allowed places
- [ ] Every page has the identical header, footer and bottom bar from one source
- [ ] Checked at 320, 375, 414, 768, 1024, 1280, 1440, 1920 and landscape: no sideways scroll, overlap or empty layout
- [ ] All colours from one preset's `:root` tokens
- [ ] SEO: title, meta description, OG image, `Bakery` JSON-LD
- [ ] Placeholder photos, reviews and phone numbers listed
