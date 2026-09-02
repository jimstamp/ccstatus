# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

ccstatus is a context-reflective statusline for Claude Code. It's a single bash script (`statusline.sh`) that receives JSON via stdin after each assistant message and outputs ANSI-coloured segments to stdout. An npm-based installer (`install.js`) copies the script to `~/.claude/` and wires it into `settings.json`.

## Commands

```sh
npm test                    # run all tests
node --test test/run.test.js        # statusline tests only
node --test test/install.test.js    # installer tests only
node --test --test-name-pattern 'auth guard' test/run.test.js  # single describe block
```

There is no build step and no linter.

## Architecture

**statusline.sh** — the entire statusline logic lives in one bash script. It reads a JSON blob from stdin (via `jq`), computes each segment conditionally, collects them in a `SEGMENTS` array, and joins them with pipe separators. External calls (`claude auth status`, `gh api`, `gh pr view`, `gh run list`) are cached to disk with per-data TTLs to keep the statusline fast.

**install.js** — ESM Node.js script that copies `statusline.sh` to `~/.claude/` and idempotently merges a `statusLine` config block into `~/.claude/settings.json`. Runs as postinstall hook for `npx ccstatus`.

**Test stubs** — tests don't hit real `git`/`gh`/`claude` CLIs. Instead, `test/stubs/` contains bash scripts that shadow the real binaries via `PATH` prepending. Stub behaviour is controlled entirely through `STUB_*` env vars (e.g. `STUB_GIT_IS_REPO`, `STUB_GH_PR_VIEW`). Each test run gets an isolated temp cache dir.

## Testing conventions

- Tests use Node.js built-in test runner (`node:test`) with `node:assert/strict` — no external test dependencies.
- The `run()` helper in `run.test.js` spawns the bash script with stub PATH, writes JSON to stdin, and returns `{ raw, plain, stderr }` where `plain` is ANSI-stripped.
- Colour assertions use `hasColourBefore()` which checks for ANSI escape codes preceding a text match in the raw output.
- To add a test for a new segment: add stub env vars to the `run()` call and assert against `plain` (text content) or `raw` (colour codes).

## Key design details

- Subscription vs token-based plans are auto-detected: presence of `rate_limits` in the input JSON triggers rate limit segments; otherwise cost segments are shown.
- The auth guard cross-references Claude auth domain against GitHub org membership to flag data governance mismatches.
- `path_hash()` generates cache keys per-repo using `md5`/`md5sum` for platform portability.
- Platform differences (macOS vs Linux) are handled via `_IS_LINUX` flag affecting `stat` and `date` invocations.
