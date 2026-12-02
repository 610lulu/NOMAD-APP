# Screen recipes and extension patterns

These are **English-language UI** reusable compositions, not pixel-exact captures. Use the iPhone 16 standard frame (393 × 852 pt) and actual safe-area layout.

## A — Sign in (Brand-first)

**Visual focus:** wordmark + compact luggage hardware.

1. White canvas; generous top whitespace beneath safe area.
2. Large centered gradient `NOMAD` logo.
3. Realistic three-quarter view of the slate-gray smart luggage item on two very pale blue curved ribbon shapes.
4. Spacious vertical gap, then outlined email and password fields with left-side symbols.
5. Right-aligned Forgot password link.
6. One full-width blue Sign in button anchored in lower content area.
7. Low-emphasis sign-up row; account creation is a text link.
8. No tab bar.

**Avoid:** too-large product image that crowds the form, floating desktop-style field labels, visible keyboard covering CTA, oversaturated decorative ribbon.

## B — Locate (Spatial-first)

**Visual focus:** blue location pulse over a desaturated map.

1. White app header with bell, centered NOMAD title and profile icon.
2. Edge-to-edge pale map fills available content between app header and tab bar.
3. Blue user-location dot and soft transparent cyan rings, with compact luggage icon pin above it.
4. Two white rounded floating map action buttons in upper right; navigation and recenter.
5. Bottom opaque white card: product thumbnail, location string, distance or freshness and green `online` state if supported by live data, chevron to detail.
6. Four-item bottom tab; Locate is selected.

**Avoid:** vivid Google-like multi-color road map, overly deep shadows, fabricated "live" status, controls covering each other.

## C — Weight (Data-first)

**Visual focus:** the 17.5 kg / 23 kg reading.

1. Shared app header.
2. At content top, large weight reading centered horizontally.
3. Blue-to-cyan full-width pill progress bar beneath.
4. Two short supplementary labels: `76% of limit` and `5.5 kg remaining`.
5. Center the same smart bag product image with softly realistic shadow.
6. Single line product identifier `Cassie's NOMAD-MOD2`.
7. Pale blue flight information card: `PVG` → `LAX`, city names and cabin label.
8. Four-item bottom tab; Weight is selected.

**Avoid:** over-dense analytics, changing product shape, contradictory weight numbers, ambiguous airline ticket claims.

## D — Extending the system

Use the three modes as templates, not strict page limits:

| New screen | Composition method |
| --- | --- |
| Home dashboard | White header + one prioritized product/status card + restrained utility tiles |
| Device details | Hero product image + concise status + grouped settings |
| Notifications | Native list rows + subtle dividers + small blue unread markers |
| Travel history | Low-density timeline / route cards with selective blue accents |
| Profile | Native iOS grouped sections, sparse typography and minimal decoration |
| Overweight alert | Keep weight layout, introduce clear warning text and icon, do not rely on color alone |

## Content logic and localization

Maintain honest data states: live location, weight sensor and flight details require actual integrations. For static mockups, use clearly fictional sample addresses. Use consistent en-US copy and number/unit formatting, and inspect all English text in generated screenshots before product use. Do not use Chinese UI strings.
