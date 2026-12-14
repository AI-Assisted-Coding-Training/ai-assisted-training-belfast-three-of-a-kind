## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.

## Project context

- This repository is the frontend for **Planning Poker**, a static web application deployed to GitHub Pages.
- The backend is maintained separately and exposes a WebSocket endpoint at `wss://planning-poker-backend-ymq7.onrender.com/ws`.
- There is currently no application entrypoint or package/build configuration in the repository. Keep implementation within the single HTML file required above unless the project requirements explicitly change.
- The project backlog is the source of truth for feature scope, UI, and behaviour. Backlog project configuration is in `.backlog/config.json` (`Planning Poker`, organisation `AI-Assisted-Coding-Training`, project `23`).

## WebSocket integration

- Connect with `room`, `name`, and optional `deck` query parameters. The frontend generates room IDs; valid room IDs use lowercase alphanumeric segments separated by dashes.
- The server sends `welcome` first, then full `state` snapshots. Replace local state from each snapshot rather than merging it.
- Before reveal, vote values are hidden (`votes: null`); use `users[].hasVoted` for voted indicators. After reveal, `votes` maps user IDs to strings.
- Only the current `hostId` may send `reveal` and `reset`. Treat server `error` messages as authoritative; UI-only controls are not a security boundary.
- Votes are sent as strings with `{ "type": "vote", "value": "..." }`. Re-voting overwrites the current vote; voting is locked after reveal until reset.
- Connections are not resumable. Reconnects create a fresh user/session, and a host disconnect promotes the remaining user with the smallest join sequence.
- Implement reconnect handling for normal connection loss and server close code `1001` with reason `server_shutdown`.
- See [docs/api-contract.md](docs/api-contract.md) for the complete message schema, validation rules, errors, and lifecycle behaviour.

## Repository workflows

- Use the local skills under `.agents/skills/` when their trigger applies:
  - `process-transcripts` processes every supported file in `transcripts/in/`, writes summaries to `transcripts/out/`, and archives successfully processed originals in `transcripts/archive/`. These contents are ignored by Git.
  - `backlog-assistant` handles backlog ticket workflows and must not implement application code. Local ticket Markdown is ignored; `.backlog/config.json` is tracked.
  - `grilling` is for explicitly stress-testing a plan or decision.
  - `create-pull-request` prepares ticket-named branches and pull requests using the repository naming conventions.
- There is no dependency installation or build command currently defined. Validate HTML/JavaScript changes with the smallest available browser or static checks, and do not add tooling unless the task requires it.
- Keep generated transcript files and local backlog ticket files out of commits; only the folder placeholders and backlog configuration are tracked.
