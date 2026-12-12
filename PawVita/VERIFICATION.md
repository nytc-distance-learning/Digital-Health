# PawVita verification

Checked December 11, 2026, in Ego Lite (Chromium). These are browser checks, not native iOS or Android simulator results.

## Passed

- JavaScript syntax check: `node --check dist/app.js`.
- Local HTTP server returned 200; all referenced local assets existed.
- Onboarding preference selection and continuation.
- Changing a plan from 10 to 5 minutes left the saved value at 10 before approval, then saved 5 only after approval.
- A 7-minute comfortable check-in persisted after reload. Insights changed from the fictional sample's 25 minutes and 2 comfort logs to 32 minutes and 3 comfort logs.
- Editing that check-in changed its duration to 8 without duplicating it.
- Single-entry deletion removed the entry; Undo restored it.
- Rest check-in saved successfully. Delete-all confirmation cleared test entries, sample visibility, reflection, and goals.
- All nine Stella controls selected the corresponding state, changed its response, and loaded the original sprite artwork. Wave and roll-over renders were visually inspected.
- Downloaded JSON contained the real test entry, omitted its note when notes were not selected, and excluded fictional sample entries.
- Thirty routes rendered with headings, loaded images, labeled buttons, and no horizontal content overflow at the 320px test viewport.
- Larger text and higher contrast: seven main/supporting routes had no main/header/navigation overflow at 320px.
- iPhone 18 Pro viewport emulation (402 × 874) and Pro Max compatibility emulation (440 × 956): seven main/supporting routes each used the full width without main/header overflow. Synthetic status bar was hidden on both mobile viewports.
- Desktop default preview is 402px wide and at most 874px tall, with a decorative Dynamic Island. It shrinks vertically when the desktop window is shorter.

## Limits

- No physical iPhone, Safari/WebKit, native build, connected wearable, live AI, or full screen-reader audit was tested.
- Mobile-agent-testers GitHub Actions jobs have not run. They require the user's testers-repository/authentication setup and runner access to the deployed target.
- The original Figma contains additional watch/widget/presentation and extended scripted states; this deployment implements the main phone app and its core supporting flows.
- Data stays in browser localStorage. This is a browser-local prototype with functional data entry, not a multiuser clinical system.
