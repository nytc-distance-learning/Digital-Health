# PawVita web implementation

The user supplied the Figma file `E93TVV5pfd04a7UJF2JEqQ` for this deployment. Its live main screens on page `6:3` are the visual authority. The prior coursework project's Paper & Cobalt DESIGN.md was read; its palette does not match this supplied file, so the linked file's orange and blue are used here.

- Canvas #FAF8F5, white surfaces, ink #2D2C2B, secondary #595755, border #E7E1D9.
- Orange #FF9C55, tint #FFF0E4, action blue #0061EF, support #E7F1FF.
- Local DM Sans 400, 500, 600, 700. Phone heading 28px, body 16px.
- Main content gutters 20px, 24px card radii, 28px hero radius, 52px main controls.
- Five persistent navigation tabs; scrollable content keeps header and navigation available.
- User-selected device: iPhone 18 Pro. Desktop preview targets a 402 × 874 CSS-pixel screen, with height reduced only to fit a smaller desktop viewport. A decorative Dynamic Island appears only in the desktop device preview. On actual phones the app uses the full available viewport and safe-area insets, without a duplicate system status bar. The 440 × 956 Pro Max viewport remains a responsive compatibility check, not the default preview.
- Preserve human wellbeing as the primary task. Stella supports the user; she does not need feeding or maintenance.
- Weigh-ins are optional and off by default. Plan changes require explicit approval. Notes and reflections are excluded from suggestions.
- Original Figma raster artwork and SVG icons are stored under dist/assets. Nine gesture crops use the original sprite and crop geometry.

Source nodes: onboarding 7:1092; home 7:1145; plan 7:1232; tracking 7:1335; companion 7:1424; insights 7:1518; settings 7:1609. Supporting flows were read with design context and interaction context before implementation.

This is a responsive, browser-local web implementation of the main phone experience. Watch, widgets, presentation boards, live AI, connected health services, and native device integrations are outside this version.
