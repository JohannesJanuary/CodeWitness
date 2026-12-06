# AGENTS.md

Instructions for AI coding agents working on CodeWitness.

## Ground rules

1. Read this file, `STATUS.md` and `SPEC.md` before making any change.
2. `SPEC.md` is the only source for what to build. If it is missing, unclear or conflicts with a request, say so and ask.
3. Keep it simple. Add no features, abstractions or dependencies the task does not need.
4. Each acceptance check in `SPEC.md` has an automated test.
5. Run tests, linting and type checks before saying work is done. Never claim a check passed unless it was run.
6. Update `STATUS.md` after meaningful progress.
7. Do not commit or push unless the user asks.

## Team workflow

- Never work directly on `main`; use a branch.
- Keep pull requests small and link `SPEC.md`.
- The other fellow approves before merging.
- This repository is public. Never add secrets, `.env` files, recordings, chat exports, the design brief or other private lab files.
