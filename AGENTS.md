# ts4mac — Agent Guide

## Purpose & Architecture

`lagueux/ts4mac` is the public, Apache License 2.0 repository for the macOS edition of the `ts4` product family (companion Linux repository: [`lagueux/ts4linux`](https://github.com/lagueux/ts4linux)).

### Current Repository State
- This repository is currently at initial scaffold state containing `LICENSE` (Apache License 2.0) and root AI agent configuration files (`AGENTS.md`, `CLAUDE.md`, `orca.yaml`, `.gitignore`).
- No `README.md`, source tree, build/test scripts, or `.github/workflows/` CI definitions are committed yet.
- Update this section with the verified module layout, platform/toolchain requirements, and architecture details as soon as the initial codebase lands.

## Project Links

- **Repository:** https://github.com/lagueux/ts4mac
- **GitHub Project Kanban Board:** https://github.com/users/lagueux/projects/8 (`ts4`, private)
- **Product Binder:** https://github.com/lagueux/ts4binder (private)
- **Companion Linux Repository:** https://github.com/lagueux/ts4linux

## Build, Test & Preflight Commands

No build system, test suite, or GitHub Actions workflows are configured in this repository yet.

| Purpose | Command |
|---|---|
| Review working tree before commit | `git status` |
| Verify changed files against `main` | `git diff --stat origin/main` |
| Verify `.gitignore` rules | `git check-ignore -v .claude/CLAUDE.md .codex/test .env .env.local uat/sandbox/test uat/sample.zip` |

Update this table with verified build, test, lint, and preflight commands when the initial toolchain and source tree are added.

## Hard Invariants

- **No AI attribution lines:** Never include AI attribution anywhere in commits, PR titles, PR bodies, code, or docs (no AI co-author trailers or tool-attribution footers).
- **Squash-merge only:** Merge pull requests into `main` using squash-merge only.
- **Red -> Green regression test on bug fixes:** Every bug fix must include a regression test proven to fail against pre-fix code and pass after the fix.
- **Never commit secrets:** Never commit credentials, tokens, signing keys, `.env`, or `.env.local`.
- **Never run `git clean -x` or `git clean -X`:** Doing so destroys gitignored local tooling directories (`.claude/`, `.codex/`, etc.).
- **Public Apache-2.0 repository hygiene:** Keep `LICENSE` (Apache License 2.0) intact; never commit secrets, personal machine paths, internal host details, or private binder/board content into tracked files.
- **Keep root agent config aligned with the repo:** Whenever source code, build/test tooling, setup steps, or `.github/workflows/` are introduced, update `AGENTS.md` (and `orca.yaml` if deterministic `scripts.setup` steps or env secret names are needed) in the same PR.
- **UAT artifact & sandbox discipline:** Keep `uat/` fixtures and `.zip` files trackable while keeping runtime sandbox output under `uat/sandbox/` gitignored.
