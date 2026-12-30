# AGENTS.md

## Common rules (same in every PilcQ repo)

- Do not read the whole repository. Start with the files under "What to read first" and read more only when the task needs it.
- Search large files before reading them, and read only the relevant part.
- For bugs, find the cause first: read the failing code and every caller. For security reviews, read all related code.
- Make the smallest change that solves the task. No unrelated refactoring or new dependencies without asking.
- Run the tests before saying a change works. Say what you could not run.
- The repo is public: never commit secrets, private keys, tokens or personal data.
- Work on a branch and open a pull request. Do not push to `main`, tag or release without permission.
- Update `README.md` when behaviour, setup or files change.

## What to read first

Built web version of Ruokaskanneri, served by GitHub Pages. Generated output only.

1. `README.md`

## Where things are

- Source code is in the PilcQ/ruokaskanneri repo

## Test

Nothing to test here. Test in the source repo.

## Do not break

- Do not edit any file here by hand. Make changes in PilcQ/ruokaskanneri and rebuild with `EXPO_BASE_URL=/ruokaskanneri-web npm run build:web`.
- Keep this file when the build output is replaced.
