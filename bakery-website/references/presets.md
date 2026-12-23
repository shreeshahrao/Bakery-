# Bakery vibe presets

Pick one. Each gives the Google Fonts link and the `:root` tokens. Token names stay the same across presets so `assets/starter.html` works with any of them — just swap the block.

---

## `classic` — Cream & Maroon (default)
Warm, heritage home bakery.

```html
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Fraunces:opsz,wght@9..144,500;9..144,700&family=DM+Sans:wght@400;600;700&display=swap" rel="stylesheet">
```
```css
:root{
  --script:"Dancing Script",cursive; --serif:"Fraunces",serif; --sans:"DM Sans",sans-serif;
  --bg:#F9F3DF; --surface:#FFFBF0; --ink:#3b302c; --muted:#8a7466; --line:#eadfca;
  --primary:#622626; --on-primary:#F9F3DF; --accent:#FFC9CB; --gold:#B9975B; --dark:#3D2418; --on-dark:#F9F3DF;
}
```

## `pastel` — Pastel Patisserie
Macarons, pink boxes, playful.

```html
<link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Playfair+Display:wght@500;700&family=Nunito:wght@400;600;800&display=swap" rel="stylesheet">
```
```css
:root{
  --script:"Pacifico",cursive; --serif:"Playfair Display",serif; --sans:"Nunito",sans-serif;
  --bg:#FFF4F6; --surface:#FFFFFF; --ink:#3A2A33; --muted:#8C6F7C; --line:#F6D9E1;
  --primary:#D9547A; --on-primary:#FFFFFF; --accent:#BDE6DA; --gold:#E7B75F; --dark:#4A2A3A; --on-dark:#FFF4F6;
}
```

## `rustic` — Rustic Sourdough
Flour, wood, kraft paper. Bread-first bakeries.

```html
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@600;700&family=DM+Serif+Display&family=Work+Sans:wght@400;500;700&display=swap" rel="stylesheet">
```
```css
:root{
  --script:"Caveat",cursive; --serif:"DM Serif Display",serif; --sans:"Work Sans",sans-serif;
  --bg:#F2EADB; --surface:#FAF5EC; --ink:#2E2720; --muted:#7A6A58; --line:#DCCFB8;
  --primary:#8A4B2A; --on-primary:#FAF5EC; --accent:#C9D3A6; --gold:#C89B4A; --dark:#2B2118; --on-dark:#F2EADB;
}
```
Caveat reads smaller than other scripts — bump script sizes ~15%.

## `midnight` — Midnight Chocolate
Dark, luxe, dessert bar / brownies / late-night.

```html
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cormorant+Garamond:wght@500;700&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
```
```css
:root{
  --script:"Great Vibes",cursive; --serif:"Cormorant Garamond",serif; --sans:"Inter",sans-serif;
  --bg:#1E1512; --surface:#2A1E19; --ink:#F3E6D3; --muted:#BFA88E; --line:#3E2E27;
  --primary:#D9A55B; --on-primary:#1E1512; --accent:#7A2E3A; --gold:#D9A55B; --dark:#120C0A; --on-dark:#F3E6D3;
}
```
Great Vibes is thin — use ≥ 32px only.

---

## Other handwriting fonts (swap `--script` if asked)
- **Sacramento** — elegant, thin; wedding cakes
- **Kalam** — casual, supports Devanagari; Indian home bakers
- **Amatic SC** — tall, chalkboard menu feel
- **Satisfy** — bold retro diner
- **Homemade Apple** — real-pen look; signatures only
