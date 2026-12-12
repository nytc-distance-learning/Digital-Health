# PawVita · Digital Health

Responsive wellbeing web app based on the supplied Figma design. The default desktop preview uses iPhone 18 Pro dimensions, 402 × 874 CSS pixels. On phones, the layout uses the available viewport and safe-area insets.

## Local preview

From this folder run:

```sh
python3 -m http.server 4173 --directory dist --bind 127.0.0.1
```

Open http://127.0.0.1:4173. No dependencies or build step are needed.

## GitHub Pages

GitHub repository: https://github.com/nytc-distance-learning/Digital-Health. This is an independent repository, separate from the NYTC teaching projects. In Settings → Pages, choose GitHub Actions as the publishing source. The included workflow publishes `dist/` on pushes to main, or by manual dispatch.

All app asset references are relative, so project-site subpaths work.

## Features and limits

Working flows include onboarding, plan approval, movement/rest check-ins, insights, nine Stella gesture states, preferences, private reflection, optional weigh-ins, selected-field export, and deletion controls. Entries remain in browser localStorage and do not sync across devices. Companion responses are prepared examples; no live AI, health API, or wearable service is connected.

See DESIGN.md and VERIFICATION.md for source design and browser verification scope. The mobile-agent-testers GitHub Actions suite has not been configured or run.
