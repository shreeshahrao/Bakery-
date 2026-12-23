# Bakery Website Skill

A Claude skill that builds warm, hand-made-looking websites for bakeries, cake shops, patisseries and home bakers. It started with a home bakery in Mangalore.

Ask Claude for *"a bakery website for Sweet Crumbs in Mangaluru, pastel style"* and you get a complete, responsive site with:

- **Handwritten type**: a script font for the logo, one hero word, price tags and the sign-off. It's never used for body text or buttons.
- **Designed header**: an announcement strip, script logo, hand-drawn underline on the menu links, an "Order on WhatsApp" button, a scalloped edge, and a full-screen menu on phones.
- **Footer on every page**: wavy top edge, script sign-off, rotating "FRESH · DAILY · HANDMADE" stamp, today's opening hours highlighted, and a bottom bar with © · FSSAI · Privacy · Terms · Refunds · Back to top.
- **Bakery decorations**: scalloped edges, wavy dividers, arch photos, polaroids with tape, a paper-grain texture and a gingham pattern.
- **Every screen size**: designed for 320px phones up to 2560px monitors, plus phones held sideways, with no sideways scrolling.
- **WhatsApp ordering** and search basics (title, description, Open Graph image, `Bakery` structured data).

## What's inside

```
bakery-website/
├── SKILL.md              # the instructions Claude follows (under 4,000 characters)
├── assets/
│   └── starter.html      # ready-made header, footer, hero, decorations, responsive CSS and JS
├── references/
│   └── presets.md        # 4 colour + font styles
└── data/
    └── bakery.json       # sample bakery: menu, prices, hours, delivery, custom cakes, FAQ, SEO
```

## Styles

| Preset | Look | Fonts (script / heading / body) |
|---|---|---|
| `classic` (default) | Cream and maroon, heritage home bakery | Dancing Script / Fraunces / DM Sans |
| `pastel` | Pink macaron patisserie | Pacifico / Playfair Display / Nunito |
| `rustic` | Flour, wood and kraft paper, for sourdough | Caveat / DM Serif Display / Work Sans |
| `midnight` | Dark chocolate dessert bar | Great Vibes / Cormorant Garamond / Inter |

## Install

**claude.ai (web or desktop app)**
1. Zip the `bakery-website` folder.
2. Go to **Settings → Capabilities**, turn on code execution, then **Skills → Upload skill** and choose the zip.

**Claude Code**
```bash
git clone https://github.com/shreeshahrao/Bakery-.git
cp -R Bakery-/bakery-website ~/.claude/skills/
```
Restart Claude Code, then ask for a bakery website or type `/bakery-website`.

## Sample data

`data/bakery.json` holds a complete fictional bakery: 8 products with prices in ₹, opening hours, delivery areas, custom-cake steps and flavours, story, FAQ and SEO text. Claude uses it to fill anything you don't specify. **Everything in it is a placeholder.** Replace the name, address, phone, FSSAI number, photos and reviews with real ones before publishing. The reviews are marked `_placeholder` and must not be shown as genuine.

## Preview the template

Open `bakery-website/assets/starter.html` in a browser to see the header, hero and footer in the `classic` style.
