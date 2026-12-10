# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files in the tree, so trust it over guesses and update it when the facts change.

## What this repository is

Four Bitrefill plugins for SperaxOS, written as TypeScript handlers for Vercel's Edge Runtime. They let an AI agent search Bitrefill products and buy gift cards, eSIMs and phone top-ups with crypto. The plugins are meant to be hosted through [plugin.delivery](https://github.com/nirholas/plugin.delivery) or any host that runs the handlers.

- Documentation site: https://nirholas.github.io/bitrefill-plugin/ (source in `docs/`, published from `main` at `/docs`)
- License: all rights reserved (see `LICENSE`). Do not change it.

## Layout

- `src/*.json`: one plugin definition per plugin (`sperax-bitrefill`, `bitrefill-catalog`, `bitrefill-store`, `bitrefill-openapi`).
- `api/_utils.ts`: shared auth (Bearer or Basic), CORS and response helpers, plus `PLUGIN_DOMAIN`.
- `api/<plugin>/`: one `manifest.ts` per plugin and one file per action.
- `locales/`: translations per plugin.
- `public/index.json`: generated registry. Never edit by hand.
- `scripts/build.ts`: generates `public/index.json` from `src/*.json` (needs `bun`).
- `docs/`: the GitHub Pages site (`index.html`, `getting-started.md`, `examples.md`, `sitemap.xml`, `llms.txt`).

## Commands

| Task | Command |
|---|---|
| install | `bun install` (or `npm install`) |
| regenerate the registry | `bun run build` |
| type check | `bun run lint` (`tsc --noEmit`) |
| local server | `bun run dev` (`vercel dev`) |
| format JSON | `bun run format` |

There is no test suite. Run the build and the type check before you finish a change.

## Rules

- After editing anything in `src/`, run `bun run build` and commit the regenerated `public/index.json`.
- Every handler must answer `OPTIONS` with `handleOptions()` and return CORS headers via the helpers in `api/_utils.ts`.
- Credentials (`apiKey`, or `apiId` plus `apiSecret`) arrive in the request body. Never log them, store them or put them in a URL, and never commit real keys. `.env` files are gitignored.
- TypeScript runs in strict mode. Do not loosen `tsconfig.json` to silence an error.
- Keep `README.md` accurate: action counts, endpoints and payment methods must match the code.
- Do not add or edit anything under `.github/workflows/`.
- No TODO comments, stubs, sample data or commented-out code.
- Commit messages follow `type(scope): summary` and describe the change.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/bitrefill-plugin/issues
- Security issues: see `SECURITY.md`; report privately, never in a public issue.
