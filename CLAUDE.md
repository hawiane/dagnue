# CLAUDE.md

## Branches
- `main` tracks the upstream owner's repo (hawiane/dagnue). Never commit to, merge into,
  rebase, reset, or push `main` unless the owner of this clone says so in that session.
- `cynical-main` is this clone's working main branch. Feature branches start from it and
  merge back into it. Pull requests target it, not `main`.
- Bringing upstream changes in: fetch, then merge `origin/main` into `cynical-main` only
  when asked.

## Agents
- Claude is the primary agent on this repo. Gemini works it too; Codex occasionally.
- No plan mode is fixed: before writing an implementation plan, ask which mode to use
  (solo, direct, or blueprint), with a recommendation.
