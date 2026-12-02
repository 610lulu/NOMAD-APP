# Visual language: Airy Precision

## Design thesis

NOMAD expresses a high-trust smart-travel product. Its visual feel is **airy, precise, calm, tactile, and premium** rather than playful or overly futuristic. The interface blends three idioms: premium consumer hardware storytelling, recognizably native iOS UI, and lightweight geographic/data displays.

## Visual DNA from the supplied screens

### 1. White space creates status

Large bright surfaces and broad margins let the physical product or one metric command attention. Avoid packing every screen with features. Functional density is deliberately low.

### 2. Blue has an assigned job

- Gradient wordmark: brand entrance.
- Saturated blue: primary action, selected navigation state and location pin.
- Blue→cyan: positive range/progress and a distinctive signature.
- Pale ice-blue curves: atmospheric brand decoration, not data.
- Deep navy: dependable typography and high-value metrics.

Do not distribute the strongest blue equally across all cards, labels and decorative areas.

### 3. Soft industrial materiality

Product photos should show a compact smart travel bag with slate-gray woven/leather-like surfaces, metallic piping and small bronze/gold hardware. Use a clean three-quarter view, realistic shadows, soft top-left illumination and a consistent device design across screens.

Avoid plastic toy shading, unmotivated glows, fake holograms, oversized metallic highlights, or changing the product model between screens.

### 4. The glass effect is minimal

White rounded cards cast slight shadows above a map. This is **not** a heavy frosted-glass aesthetic. Prefer opaque white surfaces, pale borders, and a restrained elevation hierarchy.

### 5. Calm spatial context

Map backgrounds are low-saturation light gray with white street separations and occasional muted green parks / pale blue waterways. Blue pin plus circular translucent blue proximity zone supplies the only strong saturation. Map typography should not compete with controls.

### 6. Information as a visual sentence

For weights, show the metric, then the progress bar, then its interpretation. Use units with lower visual emphasis than numeric values. Example: **17.5 kg / 23 kg**, **76% used**, **5.5 kg remaining**. This is a single statement, not an analytics dashboard.

## Suggested palette (inferred, not measured)

| Role | Hex | Usage |
| --- | --- | --- |
| Bright canvas | `#FFFFFF` | Main surface |
| Subtle canvas | `#F7FAFD` | Page variation |
| Navy ink | `#0A2546` | Titles, metric numerals |
| Blue | `#0066D8` | CTA, selected tab |
| Bright blue | `#087DEA` | Active details |
| Cyan | `#28C4F4` | Gradient terminal |
| Pale blue | `#EEF6FF` | Travel card |
| Label gray | `#4A5C78` | Explanatory labels |
| Blue-gray border | `#ABC4E3` | Input border |
| Success | `#21C75B` | Online status |

Contrast must be verified in real implementation. A pretty low-contrast border is not a substitute for a clear focus state.

## UI language

English (en-US) is the default and required language for all visible NOMAD screens. Keep text labels, controls, statuses, navigation and metric explanations in English. The requested font is PingFang SC even for English labels; do not change to SF Pro without a new user instruction. Street and city proper names can appear in locally established Latin spellings.

## Layout & hierarchy

- Logical frame: **393 × 852 pt**, native iPhone 16 standard.
- Use 16–24 pt side margins, with 20 pt as the working default.
- Use 8 pt spacing rhythm; use 4 pt steps for fine spacing.
- Title hierarchy: 40/32/22/17/16/14/11 pt.
- Usual corner-radius family: 10–14 pt controls, 20 pt cards, 999 pt pills.
- Use low soft shadows on floating panels only. Do not shadow every element.
- Place the user task first, brand identity second and supporting metadata third.

## Platform fidelity

- The device model in marketing images may include a Dynamic Island and a home indicator. In actual app layouts, the system renders these features; do not paint fake system UI on top of native UI.
- Use actual safe-area insets. Do not assume one permanent notch/status/tab height from a static screenshot.
- Prefer native navigation patterns, SF Symbols and focus/keyboard behavior.
- Use PingFang SC; platform rendering can vary by OS. Provide font fallbacks for non-Apple preview tools.
- Accessibility matters: Dynamic Type, legibility, contrast and touch targets.

## What this style is not

Not Material Design, not saturated cyberpunk, not hard-edged enterprise data dashboards, not strong glassmorphism, not emoji-driven illustration, not skeuomorphic control panels, and not dark-mode-first.

## Visual quality bar

Generated mockups are useful for aesthetic alignment but can hallucinate street names, placement, iOS status icons or Chinese text. Treat reference imagery as visual intent; implement semantic UI and verify all labels manually.
