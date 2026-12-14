## Architecture

- This is the frontend for a collaborative Planning Poker application: participants join a room, vote privately on a work item, reveal votes together, and agree on an estimate.
- This repository contains a static frontend intended for GitHub Pages. The backend is an external service maintained separately; do not add backend implementation or server-side runtime here.
- Use `docs/api-contract.md` as the source of truth when integrating with the backend, including its WebSocket endpoint, message shapes, validation, and host behavior.
- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
- Follow the project backlog for feature scope and acceptance criteria; do not invent or broaden product behavior beyond the requested work.
