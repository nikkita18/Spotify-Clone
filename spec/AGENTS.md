# Project Rules: Single-Page Music Player

## Core Architecture
- **Single File Application**: The entire app must be contained within a single `index.html` file.
- **Styling**: All CSS must be inline within `index.html`.
- **Logic**: All JavaScript must be vanilla JS and inline within `index.html`.

## Hard Constraints
- **No Frameworks**: Do not use any frameworks (React, Vue, etc.) or CSS libraries (Tailwind, Bootstrap, etc.).
- **No Build Tools**: Do not use npm, webpack, or any build steps.
- **No CDNs**: Do not load external scripts or stylesheets via CDN.
- **Execution Environment**: The app must run on a local live server (e.g., Antigravity preview). It is NOT meant to be opened by double-clicking the HTML file directly.
- **Track Data**: The music tracks must be hardcoded, sourced exactly from `TRACKS.md`.
- **State Management**: All application state must be persisted using `localStorage`.
- **Specifications**: Any specs or testing documentation must go in the `spec/` directory.
