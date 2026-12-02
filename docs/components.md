# NOMAD components

All dimensions are **iOS logical points (pt)** unless stated otherwise. **All visible product UI copy must be English (en-US)**; PingFang SC remains the chosen system font.

## Brand wordmark

- Text: `NOMAD` in bold, spacious lettering.
- On sign-in: blue→cyan gradient treatment and large optical size (approximately 38–44 pt).
- In app header: solid deep navy uppercase, centered.
- No hardcoded artwork required for text layout; if using a logo asset, preserve proportions.

## System chrome / app header

- Respect top safe-area inset and Dynamic Island.
- Header is white, restrained, about 52 pt content height, with thin bottom separation when needed.
- Left: notification bell with small blue unread dot; center: NOMAD; right: profile icon.
- Use SF Symbols-based visual language; 20–24 pt stroke-based icons with 44 pt tap zones.

## Text fields

- White fill, approximately 1 pt pale blue-gray border, 14 pt radius.
- Leading email/lock symbol, comfortable spacing and 16 pt PingFang SC text.
- Required states: default, focused, filled, error and disabled.
- Focus style: clearly visible blue ring or stronger border. Never rely on a subtle shadow alone.
- Appropriate secure password entry, email keyboard, autofill and accessible labels.

## Primary button

- Full-width within ~20 pt side padding; minimum 44 pt high, recommended 52–56 pt.
- Deep/bright blue background with a controlled vertical or diagonal blue shift.
- White Semibold label (typically 16–17 pt).
- 12–14 pt radius and subtle blue shadow.
- States: default, pressed, loading, disabled. Avoid unusably pale disabled text.

## Floating location card

- Opaque white surface, ~20 pt corners, 16–20 pt internal padding.
- Small device thumbnail at left; two lines of address/context; online dot; chevron at right.
- Floating card lies above the bottom tab bar with margin and modest drop shadow.
- Keep distance and freshness of location explicit; do not claim real-time accuracy without actual tracking.

## Location pin / proximity halo

- Strong blue center marker and white outline.
- Soft translucent concentric rings expand ~48–110 pt depending on zoom.
- Product icon pin above, with fine connective line.
- Keep markers accessible and ensure pin remains visible on a busy map.

## Weight headline + progress

- Main metric 40 pt Semibold navy; unit 18–22 pt and secondary limit number 24–28 pt as required.
- Progress track ~16 pt tall, full pill radius; gradient from `#0066D8` to `#28C4F4`.
- Interpretation labels on one row: used percent | remaining weight.
- Computation: clamp bar fill to 0–100% of permitted maximum; for the example 17.5 / 23 = 76.09% displayed as 76%, remaining 5.5 kg.
- For over-limit values, show an explicit warning state, not merely a longer bar.

## Travel route panel

- Pale blue surface `#EEF6FF`; radius ~20 pt; 16–20 pt padding.
- Origin on left, destination on right, central airplane icon and fine line.
- Airport codes large and navy; city names secondary; cabin label in a small blue pill.
- Treat itinerary as optional contextual information, not live booking truth.

## Bottom tab navigation

- Four entries: **Home / Weight / Locate / Profile**. Render all navigation labels in English only.
- Icon above label, selected active brand blue, inactive muted blue-gray.
- Native-safe tab-bar height with extra bottom safe-area, not a fixed overlay drawn under the home indicator.
- Hide tab bar on authentication screens.

## Elevation and ornament rules

- Apply shadow only to cards floating over other information or to the primary button.
- Repeating blue curves are reserved for hero / brand frames.
- Avoid gradients behind long text blocks, and avoid decorative circles under controls.

## Responsive and accessibility

Minimum 44 × 44 pt hit region; support variable-length English labels, reduced motion, sufficient foreground/background contrast, VoiceOver, and dynamic font sizes. Preserve screen hierarchy when font size increases rather than clipping text.
