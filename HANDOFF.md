# HANDOFF: craft-anything

Updated: 2026-12-14 from `main` at `078cf0c4842c72d0b3d86a8c208515e2223510cc`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- Craft Anything: understand how any software works, and craft your own.
- Repo: adibirzu/craft-anything (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-11-04 ci: add SonarCloud analysis
- Recent history:
  - 078cf0c 2026-11-04 ci: add SonarCloud analysis
  - 1221428 2026-11-04 Let people resize the plan above the prompt box, and keep the size (#829)
  - cd6dbdf 2026-11-04 Add a copy button to each message and answer in the conversation (#828)
  - cf414ff 2026-11-04 Apply replay body limits after redaction (R3.11) (#717)
  - f3efc1e 2026-11-04 Delete private browser profiles when the browser closes (#822)

## Next
1. unknown: no NEXT.md, STATUS.md or open PR found; the owner must state the next step here.

## Branch and PR
- Base: `main` at `078cf0c4842c72d0b3d86a8c208515e2223510cc`.
- Open PRs:
  - none
- Open issues (up to 10):
  - none

## Resume
```sh
git clone https://github.com/adibirzu/craft-anything.git && cd craft-anything
cargo test
```
- CI workflows: ci.yml, freebsd.yml, packaging-lint.yml, release.yml, sonarcloud.yml, windows-arm64.yml.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: see `AGENTS.md` and `CLAUDE.md`.

## Pointers
- Status owner: unknown.
- Other state files present: `AGENTS.md`, `CLAUDE.md`.
- Re-check with `python3 -I tools/hl-handoff-audit.py --check --repo .` from harness-library.
