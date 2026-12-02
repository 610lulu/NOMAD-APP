---
name: nomad-airy-precision
description: Reusable design skill for building consistent NOMAD smart-luggage interfaces on the standard iPhone 16, using English-only copy, PingFang SC, native iOS patterns, premium hardware imagery, blue-cyan accents and whitespace-first composition.
---

# NOMAD — Airy Precision Design Skill

## When to activate

Use when asked to design, extend, redesign, audit or implement NOMAD mobile screens, smart-luggage controls, luggage locating, weight tracking, trip information, onboarding, sign-in or related iOS interfaces. Also apply when generating visual mockups or Figma-ready specifications for NOMAD.

## Source of truth, in order

1. Explicit requirements in the user's current prompt.
2. This SKILL.md and `tokens/nomad.tokens.json`.
3. `docs/components.md`, `docs/screen-recipes.md`, `docs/visual-language.md`.
4. The supplied NOMAD screenshots and product references.

Treat screenshot dimensions, colors and spacing as estimates unless exported design-source values are available.

## Non-negotiable constraints

- **Device:** standard Apple iPhone 16; design frame **393 × 852 pt**. Export at **1179 × 2556 px** for native @3× raster output. For full-device marketing composites, preserve the 393:852 *screen* aspect ratio inside the phone frame.
- **UI language:** **English only (en-US) is mandatory for all user-facing strings**: buttons, hints, field labels, tab names, map labels, alerts, device status, units and travel details. Do not produce Chinese UI copy. Keep the product's brand name NOMAD unchanged.
- **Typography:** use **PingFang SC (苹方)** as the requested app typeface even when rendering English; use Regular 400, Medium 500, Semibold 600. On platforms without it, fall back to system UI sans-serif; do not bundle Apple-owned font binaries.
- **Platform:** iOS-first patterns. Account for Dynamic Island, status bar, variable system safe areas and home indicator; do not place interactive content under system UI. Use SF Symbols or closely equivalent stroke icons.
- **Colors:** white/off-white bases; ink navy headings; functional blue accents and blue→cyan gradients; light blue support shapes. Avoid purple, neon pink, loud multi-color surfaces, and indiscriminate gradients.
- **Interaction:** minimum recommended touch target **44 × 44 pt**; maintain legibility and sufficient contrast; design for variable-length English strings and Dynamic Type adaptation.
- **Hardware:** one consistent, realistic NOMAD smart luggage/bag visual with slate-gray materials, metallic edging and a warm brass accent. Do not replace it with unrelated suitcases or generic illustration unless asked.
- **Hierarchy:** maximum one visually dominant CTA or primary metric per viewport; leave generous white space.

## Visual composition algorithm

1. Identify the user's task and choose a screen recipe (sign in, locate, weight, or extrapolate carefully).
2. Define one focal point: product, position, or metric.
3. Establish top system area and bottom safe area.
4. Compose with an **8 pt base rhythm**, 16–24 pt side padding, subtle 1 pt strokes and card radii around 16–24 pt.
5. Set text using the typography scale from tokens. Prefer navy for high-emphasis content, muted gray-blue for supporting labels.
6. Apply one blue emphasis mechanism only as needed: blue CTA, blue pin/pulse, blue progress bar, or selected navigation item.
7. Keep backgrounds calm: white and #F7FAFD; in maps use desaturated road details, not colorful clutter.
8. Check readability, hit areas, numerical consistency, label alignment, safe areas and real iOS ergonomics.

## Screen modes

- **Sign in:** oversized gradient NOMAD wordmark, realistic hardware hero, air-blue abstract ribbons, outlined email/password fields, one solid blue sign-in button, understated secondary actions. No tab bar before authentication.
- **Locate:** compact white app navigation header; cool, quiet street map; centered blue location indicator with soft concentric rings; product pin; white floating luggage status card above bottom tab bar; selected Locate tab.
- **Weight:** huge metric such as 17.5 kg / 23 kg; pill progress with blue→cyan filled section; explicit remaining amount and percent; realistic centered hardware; device label; a soft-blue travel itinerary card; selected Weight tab.

For finer implementation details, consult `docs/screen-recipes.md`.

## Canonical English UI vocabulary

| Element | Copy |
| --- | --- |
| Authentication | Email, Password, Forgot Password?, Sign In, Don't have an account?, Sign Up |
| Tabs | Home, Weight, Locate, Profile |
| Locate | 400 XX Street Apt XX, 20 feet away, Online |
| Weight | 17.5 kg / 23 kg, 76% of limit, 5.5 kg remaining |
| Device | Cassie's NOMAD-MOD2 |
| Travel | PVG, Shanghai, LAX, Los Angeles, Economy |

Map place names may remain local proper nouns or romanized spellings, but UI control labels must always use English.

## Token usage

Use semantic values from `tokens/nomad.tokens.json`, not arbitrary recolors. Approximate reference values are starting points, not claims about an existing brand source file.

## Required delivery / self-review checklist

Before presenting design output, verify:

- [ ] Frame uses iPhone 16 standard 393 × 852 pt, not Pro/Plus/Max.
- [ ] All visible UI strings are English only; typography specifies PingFang SC throughout.
- [ ] Dynamic Island and system bars are visibly or structurally respected.
- [ ] Content is not obscured by a home indicator or tab bar.
- [ ] Headers, side padding, icon strokes, shadows and cards are consistent.
- [ ] CTA, selected tab, map location and progress use brand blue intentionally.
- [ ] Numeric labels are correct (e.g. 17.5/23 = 76% rounded, 5.5 kg remaining).
- [ ] The device imagery is consistent across screens.
- [ ] Color contrast is checked; do not use pale cyan for essential body text.
- [ ] Any generated mockup is labeled as a *visual preview*, not editable Figma source or production implementation.

## Prompt assembly

For AI image generation, begin with the camera/framing direction, then state three screen states, followed by device, typography, tokens, layout, rendering and quality constraints. Use `prompts/generate-ui.md` for a reusable complete prompt.

For code or Figma implementation, prefer actual layout primitives, semantic tokens and native safe-area constraints over screenshot tracing. Do not hard-code all vertical offsets to an image.
