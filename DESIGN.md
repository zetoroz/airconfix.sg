# AirconFix design system

World: cool, calm and airy, like a room after the aircon is fixed. Pale ice grounds, one clear azure, light wide type. Derived from Mercury's light pages (REFERENCE.md); no Mercury names, logos or fonts are used.

If a skill conflicts with this file, this file wins.

## Colour

| Token | Hex | Role |
|---|---|---|
| `--primary` | #1d63c4 | Primary buttons, links, active states (white text 5.78:1; as text 5.57:1) |
| `--primary-tint` | rgba(29,99,196,.10) | Soft button fill, selected chips |
| `--ice` | #e6f0fa | Feature cards, alternate sections |
| `--frost` | #9cc3e8 | Decorative accents, illustration strokes. Never text |
| `--canvas` | #f9fbfd | Page ground |
| `--surface` | #ffffff | Cards, inputs |
| `--ink` | #14263a | Headings and body (14.80:1) |
| `--ink-2` | #46596e | Secondary text, lead paragraphs (6.95:1) |
| `--slate` | #5f6b78 | Meta, captions (5.24:1 on canvas, 4.72:1 on ice) |
| `--fog` | #c9d3de | Borders and dividers only. Never text |
| `--night` | #0f1c2b | Footer ground |
| `--on-dark` | #eef3f8 | Text on night |
| `--on-dark-muted` | #a9bccf | Secondary text on night (8.83:1) |
| `--whatsapp` | #25d366 | WhatsApp button only, ink text |

## Type

Display: **Sora** (300 to 500). Text: **Hanken Grotesk** (400, 500). Both Google Fonts variable.

| Level | Desktop | Mobile (≤ 640px) | Weight | Use |
|---|---|---|---|---|
| display | 52 / 1.1 | 36 / 1.15 | 400 | Hero h1, big price figures |
| h2 | 40 / 1.15 | 30 / 1.2 | 400 | Section headings, guide h1 |
| h3 | 28 / 1.2 | 24 / 1.25 | 400 | Card titles, guide h2 |
| lead | 22 / 1.35 | 20 / 1.4 | 300 | Hero sub, guide intro |
| body | 18 / 1.55 | 17 / 1.55 | 400 | Running text in guides |
| ui | 16 / 1.4 | 16 / 1.4 | 500 | Buttons, nav, labels, body in cards |
| small | 14 / 1.4 | 14 / 1.4 | 400 | Meta, eyebrows (eyebrows +0.02em tracking, 500) |

Display letter-spacing 0. Guide body max width 66ch.

## Spacing

4px base. Scale: 8, 12, 16, 20, 24, 32, 40, 64, 80, 128.
Section padding: 128 desktop, 80 tablet, 64 mobile. Gutter 32 / 20. Content max width 1180.

## Radius

12 cards, 16 large panels, pill (999) for buttons, inputs and chips.

## Shadow

Almost none; depth comes from ground steps (canvas → surface → ice).
One stack only, under the hero enquiry card and price cards: `0 1px 2px rgba(20,38,58,.04), 0 8px 24px rgba(20,38,58,.06)`.

## Components

- **Nav:** canvas ground, 72px, wordmark left, links centre, primary pill "Get a quote" right. Mobile: full-screen menu.
- **Hero:** h1 and lead left; right, a white price estimator card (no form, no text inputs): unit stepper (1 to 6+), service chips (General servicing, Chemical wash, Chemical overhaul), live price range on ice, primary pill "Send on WhatsApp" carrying the choice; link chips for Not cold, Leaking water, Gas top-up, Install. Floating WhatsApp pill after the hero.
- **Price stat:** big Sora figure ("$25 to $40") with a small slate label beneath, in ice cards in a row of three.
- **Buttons:** primary solid azure pill; secondary tint pill (`--primary-tint` fill, ink text); WhatsApp green pill. 48px tall.
- **Feature card:** ice ground, 12 radius, 32 padding, h3 + ui text.
- **Guide card:** white, 12 radius, 1px `--fog` border, eyebrow, title, summary.
- **Accordion FAQ:** rows divided by `--fog`, chevron rotates 180°.
- **Footer:** night ground, on-dark text.

## Motion

Soft and unhurried, like airflow. Hover: buttons brighten and lift 1px (180ms ease-out); cards lift 2px. Press: scale 0.98. Hero enters once: lead text fades up 12px (400ms, cubic-bezier(.22,1,.36,1)), card follows at 120ms. Accordion opens with height via grid-template-rows, 240ms. No scroll fades. Reduced motion: no movement, instant states.

## Changes from the reference (stage 2 review)

1. **Colour family:** the reference blue-violet #5266eb, lavender #edecfb and violet-tinted inks were replaced with a cool azure, ice and navy family. The Taste skill bans violet and lavender, and azure reads as "cold air" better.
2. **Contrast:** reference slate on lavender was 4.18:1 (fails body text); new slate on ice is 4.72:1. Fog #c3c3cc (1.70:1) kept for borders only.
3. **Type scale:** display 52 and stat 60 merged into one display level; heading-2 28 and lead 24 were too close, so the scale is now 52 / 40 / 28 / 22 / 18 / 16 / 14 with a clear step between each. Legal 12px raised to 14px. Fractional weights (360, 420, 480) rounded to 300 / 400 / 500 for the Google fonts.
4. **Radius:** inputs and buttons at 32 and pills at 40 looked the same; merged into one pill.
5. **Fonts:** proprietary Arcadia replaced with Sora + Hanken Grotesk.
6. **Dark homepage world dropped:** the light world only, so it stays clearly apart from PlumbFix's black bands.
