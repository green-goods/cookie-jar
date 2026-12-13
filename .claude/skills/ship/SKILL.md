---
name: ship
description: Check Cookie Jar readiness or verify a requested local commit, push or pull request. Stop at the authorized stage.
disable-model-invocation: true
argument-hint: "[--dry-run] [--no-commit] [--no-pr] [--base dev]"
---

# Ship

Follow [AGENTS.md](../../../AGENTS.md) and [the quality contract](../../context/values.md).
Use existing authorization. A deployment, merge, tracker write, message or transaction needs its
own authority. Only a human may sign mainnet transactions after a dry run.

| Request | Stop after |
| --- | --- |
| `--dry-run` | Describe the checks without running them. |
| Readiness or `--no-commit` | Check without changing working files, Git or external records. Report unavailable proof. |
| Commit | Verify the approved local commit and stop. |
| Push | Push approved commits, verify the remote head and stop. |
| Open or update a PR | Publish only the changes requested, verify the PR head and check CI. |

Check-only flags take precedence. `--no-pr` skips PR creation and edits. It never authorizes a push.

## 1. Resolve the branch

- Inspect `git branch --show-current`. Stop before writing on `main`, `dev` or a detached HEAD.
  Only create or switch branches when explicitly authorized.
- Use the existing PR base when available, otherwise default to `origin/dev`. Honor an approved
  `--base` override. Only release merges from `dev` target `main`.
- `git status --short`: refuse to continue with credential-looking files (`.env*`, keystores,
  `*.pem`), staged files over 5 MB, or unrelated changes mixed in. `lib/openzeppelin-contracts`
  showing untracked content is expected (the ERC777 shims).

## 2. Prove the change

Run the smallest direct check that exercises what changed, then the gate:

- Client: `bun check`, the touched vitest files, `cd client && bun run test` once, and
  `cd client && bun run build:skip-lint` when routes, config or dependencies changed.
- Contracts: `bun run test:contracts`; `cd contracts && forge build --sizes` when the jar or its
  libraries changed (factory under 24,576 bytes).
- Deploy tooling: `bash -n scripts/*.sh`, `bun scripts/sync-deployments.ts --chain 42161 --dry-run`.
- Dependencies: `bun install --frozen-lockfile` only when installation is authorized, and `bun audit --audit-level high`. Report missing proof if a required step is outside scope.
- Formatting: `bun format:check` (Biome, tabs and double quotes).

Report each command and its last line. A failed required check stops the requested stage.
For checks only, use non-mutating forms and stop before staging.

## 3. Commit only when authorized

Stage approved paths by name. Read `git diff --cached` and run `git diff --cached --check`.
Keep unrelated changes and credentials out of the commit. Use one logical change per commit
with a conventional `type(scope): description` subject and the active tool’s attribution rules.
Verify the new commit and working tree. Stop here for a local commit request.

## 4. Publish only when asked

Verify the remote and branch. Push with `git push -u origin <branch>` only when the requested
stage includes publication. Compare the remote head with the expected SHA. A push-only request
ends here.

For a requested new PR, use `gh pr create --draft --base <resolved-base>`. Include Summary,
Test plan, results and applicable Linear links. For an existing PR, update only the requested
fields. If GitHub CLI access is unavailable, report the blocker and give the compare URL
`https://github.com/greenpill-dev-guild/cookie-jar/compare/<resolved-base>...<branch>?expand=1`.

## 5. Verify PR readiness

Read the current PR head and use `gh pr checks <number>`. Report the PR link and current-head
results. Use `READY` only when all required checks passed, `BLOCKED` for missing proof or required
owner action, and `FAILED` for a failing check. Unrequested PR steps do not block a verified
local commit or push.
