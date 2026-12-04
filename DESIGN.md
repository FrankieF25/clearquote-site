# ClearQuote Pools — DESIGN.md

Direction: **"the honest price sheet," photo-led.** Bold, sunlit, confident (layout patterns inspired by modulpools.com: full-bleed photo hero, dark stat band, photo cards per size; our own teal/sun palette). The page should feel like a clear printed price list from a trustworthy local expert, not a lead-gen funnel. Numbers are the hero; everything else gets out of their way.
(Chosen from the existing brand and the price-transparency positioning. UXKIN was not connected, so this is not benchmarked against reference sites.)

## Color
| Token | Value | Role |
|---|---|---|
| --ink | #0f1f2a | Body text, headings, dark summary panel |
| --ink-2 | #44545e | Secondary text (≥ 7:1 on --paper) |
| --ink-3 | #5a6972 | Fine print only (≥ 4.5:1 on --paper) |
| --line | #e2e3dc | Borders, dividers |
| --paper | #f8f6f1 | Page background (warm limestone, like pool coping) |
| --card | #ffffff | Panels, inputs, selectable options |
| --water | #0b6f78 | Primary: buttons, links, selected state (5.6:1 with white) |
| --water-dark | #08525a | Primary hover, link text |
| --water-tint | #e4f1f1 | Selected option fill, info boxes |
| --sun | #f0b03a | Single accent: the one CTA on the dark summary panel, small highlights. Never body text. |
| --danger | #b3261e | Form errors |
| --ok | #1f7a4d | Success confirmation |
No gradients, no dark mode (single light theme).

## Typography
- One family: **Inter** 400/500/600/700/800. Headings 800 with tight tracking (-.03 to -.04em); prices 800 with `tabular-nums lining-nums`.
- Scale (px / line-height): 13/1.5 fine · 15/1.55 small · 17/1.6 body · 20/1.5 lede · 22/1.2 h3 · 48/1.04 h2 (clamp 32–48) · 76/1 h1 (clamp 42–76) · 52 summary total.
- Highlight word in the hero H1 uses --sun on the dark photo overlay.
- Measure: 60–68ch for paragraphs. Eyebrows: 13px, 600, uppercase, .08em tracking.

## Spacing
8-based: 4, 8, 12, 16, 24, 32, 48, 64, 96. Section padding 96 desktop / 64 mobile. Content width 1160px, text column 680px. Gutter 24 (20 on phones).

## Shape and depth
Radius: 8 (inputs, chips) · 14 (option cards) · 22 (panels). Buttons are pills (999).
One shadow: `0 24px 60px -32px rgba(15,31,42,.35)` for the hero price sheet and summary panel only.

## Components
- **Buttons**: primary (water fill, white text), secondary (white, water border), quiet (text link with arrow). Hover darkens; focus = 3px --sun ring offset 2px; disabled 50% opacity. Min height 48px.
- **Option cards** (pool sizes, add-ons, chips): white, 1.5px --line border; hover border --water; selected = --water border + --water-tint fill + check mark. Real `<button aria-pressed>` / checkbox semantics.
- **Inputs**: 48px tall, 1.5px border, 8px radius, focus border --water + sun ring.
- **Price sheet**: rows with dotted leaders between name and price, tabular numerals, like a printed menu.
- **Summary panel**: --ink background, big Fraunces total, sun CTA.
- **Nav**: sticky, paper background, logo left, one CTA right.
- **Footer**: two columns, referral disclosure in full.

## Imagery and icons
- AI-generated illustrations (KIE nano-banana via n8n "Vantage - Site Images") in `img/`: hero.jpg (16:9), plunge/classic/family/resort.jpg (4:3), one per size.
- Style bible: modern rectangular concrete pool, light waterfall-edge porcelain coping, matching waterline tile, mini-pebble turquoise water, SoCal backyard, natural light, no people, no text, no logos.
- Always labeled: "AI-generated illustration" tag on the hero, and a note under the size cards that they are not photos of completed projects. Swap for real, permission-cleared Modul build photos when available.
- Hero photo gets a dark left-to-right overlay so white text holds 4.5:1.
- Icons: inline SVG, 1.75px stroke, rounded caps (Lucide-style); no emoji.

## Don'ts
No purple/blue gradients, glass effects, gradient text, three identical icon cards, fake reviews, logos or stats, countdown timers or "only X spots left."
