# Ghost 404 — Exported Prototype

## What this is

A **standalone, self-contained HTML prototype** — not a React/npm project. Everything (markup, styles, animations, interaction logic, the ghost image, and web fonts) is bundled into a single file: `Ghost404.html`. There is no build step, no `package.json`, and no external dependencies to install.

Internally it's built on a small in-browser component runtime (template + a React-like state/render layer) that ships inlined inside the file itself, so it runs the same way in any modern browser with JavaScript enabled.

## How to run it

1. Unzip this folder.
2. Double-click `Ghost404.html` (or open it via File → Open in any modern browser — Chrome, Edge, Firefox, Safari).
3. That's it — no server, no install, works fully offline.

## What's included

- **Lock / login screen** — glitching "GHOST 404" wordmark lockup, animated ghost hero (float, breathing glow, pulsing eyes), tactical grid background, glassmorphic login panel, mouse-reactive parallax, and the fading cursor-trail line effect.
- **Post-login intro sequence** — cinematic multi-phase reveal ("NOTHING GOES UNSEEN" → "EVERYTHING STAYS UNDER CONTROL") with glitch transitions and a finale flash. Click anywhere during the intro to skip it.
- **Internal app shell** — sidebar navigation and 7 connected screens: Command Center, My Work, Clients, Team, Inbox, Insights, and System. Navigation, hover states, the Clients workspace panel, and the Inbox approve/dismiss actions are all live and clickable.

## Try it

- Type anything into the access key field and hit **Authenticate** to trigger the intro → app flow.
- Move your mouse around the lock screen to see the parallax and cursor trail.
- Click through the sidebar to visit each app screen.

## Project type

**Standalone HTML/JS prototype.** Not a React/Next/Vite project — there's no source tree to `npm install` or build. If you want this rebuilt as a real React/TypeScript codebase (with a package manifest, componentized source files, etc.), that's a separate handoff step — just ask.

## What can't be preserved outside Claude Design

- **In-editor direct manipulation** (click-to-edit text/colors, the Tweaks panel, drag-reorder) is a Claude Design authoring feature, not part of the shipped experience — it's not present here, by design.
- **Speaker/version history, comments, and re-generation** are specific to the Claude Design project, not the exported artifact.
- Everything the user actually *sees and interacts with* in preview — animations, glitch effects, cursor trail, intro sequence, navigation, hover states — is preserved as-is in this export.
