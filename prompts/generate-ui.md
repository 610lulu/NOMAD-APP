# NOMAD iPhone 16 — English-only UI generation prompt

## Master prompt

Create one premium, high-fidelity product showcase image featuring **three Apple iPhone 16 standard models** arranged side by side, front-facing, identical size and aligned: **Sign In**, **Locate**, and **Weight**, left to right. Each phone screen uses the iPhone 16 standard 393 × 852 pt layout ratio (1179 × 2556 px @3×), Dynamic Island, status bar, correct screen corner shape, and home indicator. Do not substitute iPhone 16 Pro, Plus, or Max proportions.

**Absolute copy rule:** Every visible user-interface label must be **English only (en-US)**: no Chinese characters in any fields, tabs, buttons, map statuses, details or metadata. Keep `NOMAD` as the brand wordmark. Use **PingFang SC (苹方)** as the typography family for the English-language UI, with Regular, Medium and Semibold hierarchy, sharp readable type and native Apple iOS ergonomics.

**Design language:** NOMAD Airy Precision — large pristine white spaces, premium travel hardware, navy information hierarchy, ocean-blue-to-cyan brand gradients, restrained ice-blue decorative ribbons, generous rounded corners, precise thin strokes, subtle elevation, SF Symbols-like icons and exceptionally clean spacing. All three screens use a visually identical, realistic slate-gray compact smart luggage bag with metallic trim and warm brass details, in a soft studio-lit three-quarter view.

### Left phone: Sign In

- Centered large gradient `NOMAD` wordmark.
- Hero image of the realistic smart travel bag against pale curved ice-blue shapes.
- Two outlined rounded inputs: `Email`, `Password`, with corresponding leading icons.
- Right-aligned `Forgot Password?` link.
- Primary blue button `Sign In`.
- Secondary footer `Don't have an account? Sign Up`.
- No bottom tab bar on the authentication screen.

### Middle phone: Locate

- White header with notification bell, centered navy `NOMAD` and profile avatar.
- Cool desaturated street map; blue user-location dot with subtle concentric cyan rings; product pin above. Keep street map labels in English or Latin alphabet.
- Two circular white map action buttons at upper right.
- Bottom floating white device card with product thumbnail, sample address `400 XX Street Apt XX`, `20 feet away`, green `Online` status and chevron.
- Native-style bottom tab bar `Home`, `Weight`, `Locate`, `Profile` with `Locate` selected in blue.

### Right phone: Weight

- White header sharing NOMAD/nav icon proportions with Locate.
- Large headline `17.5 kg / 23 kg` in deep navy.
- Wide pill progress bar, blue-to-cyan fill showing approximately 76% of the track.
- Supporting labels `76% of limit` and `5.5 kg remaining` separated by a light divider.
- Identical realistically rendered bag hero and product name `Cassie's NOMAD-MOD2`.
- Pale-blue itinerary card `PVG` (Shanghai) → `LAX` (Los Angeles) with an airplane icon and `Economy` label.
- Native-style bottom tab bar `Home`, `Weight`, `Locate`, `Profile` with `Weight` selected in blue.

**Rendering:** bright white/cool off-white photographic studio backdrop, three equally spaced front-facing phones, slender realistic metal frame, soft ground shadows, matching status bars and alignment, clean pixel-sharp English text. Treat the result as a **visual preview only**; validate exact safe areas, labels and system font behavior when implementing.

## Negative constraints

- No Chinese UI copy or mixed-language labels
- No Android / Material Design
- No iPhone Pro / Plus / Max framing
- No neon, strong glassmorphism or dark mode
- No saturated busy base map
- No mismatched product hardware across screens
- No extra decorative objects or crowded layouts
- No weight calculation errors
- No content obscured by Dynamic Island or home indicator

## Implementation reminder

Image generation produces a visual preview, **not** editable Figma source or shippable code. Build native components with semantic tokens and actual safe-area layout constraints instead of tracing generated pixels.
