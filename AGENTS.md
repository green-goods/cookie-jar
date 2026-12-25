# Cookie Jar: agent guide

The repository contract for any coding agent (Claude Code, Codex, Cursor). Claude-specific entry
points live in `CLAUDE.md`; path-scoped rules in `.claude/rules/`; deep references in
`.claude/context/`; the deployment runbook in `docs/DEPLOYMENT.md`.

Both tools use the seven coding skills in `.claude/skills/`. Codex discovers that collection
through the relative `.agents/skills` link. Edit only the canonical files.

## What this repo is

Cookie Jar is a funding-pool protocol: a factory creates jars that allowlisted or token-gated
members withdraw from under fixed rules. The guild runs one live jar for the contributor stipend
on Arbitrum One (USDC, gated by the Green Goods "Team" hat, owned by a confirmed Green Goods Safe)
and serves it at `cookies.greengoods.app`. Everything else in the client is secondary to that jar
working correctly.

## Repository map

| Path | Role |
| --- | --- |
| `client/` | Next.js 15 App Router (React 18, wagmi 2, viem 2, RainbowKit, shadcn/ui, Tailwind 3, Vitest) |
| `contracts/` | Foundry: `CookieJarFactory.sol`, `CookieJar.sol`, libraries, scripts (`Deploy`, `CreateJar`, `DeployLocal`), tests |
| `e2e/` | Playwright specs run against `bun dev` (Anvil + seeded jars) |
| `scripts/` | `deploy.sh`, `sync-deployments.ts`, `dev-start.sh`, `oz-compat.sh`, `install-deps.sh` |
| `lib/` | Git submodules: forge-std, openzeppelin-contracts (v5), permit2, protocol-monorepo, universal-router |
| `.github/` | Workflows (quality, unit, contract, integration, e2e, accessibility, security) and Dependabot |
| `docs/` | `DEPLOYMENT.md` runbook, `RELEASES.md` |

## Commands

```bash
bun install --frozen-lockfile   # the lockfile is the source of truth
bun dev                         # Anvil + seed deploy + registry sync + Next dev on :3000
bun check                       # oxlint + Next rules + tsc
bun format:check                # Biome (tabs, double quotes); bun format to fix
cd client && bun run test       # vitest (never `bun test`: Bun's runner ignores the config)
bun run test:contracts          # forge test, dev profile (solc 0.8.30)
bun run test:e2e                # Playwright against a running bun dev
cd client && bun run build:skip-lint   # production build
bun audit --audit-level high    # dependency gate used by CI
bun sync:deployment -- --chain 42161   # merge a broadcast into client/config/deployments.json
bun deploy:arbitrum             # factory deploy (keystore, human only)
bun create-jar:arbitrum         # jar creation from .env.local inputs (keystore, human only)
```

## Global invariants

- viem and wagmi only; no ethers. ABIs come from `client/generated.ts` (`bun generate`).
- Every jar read and write carries the jar's `chainId`; the wallet chain is not the jar chain.
- Access types are the contract enum (Allowlist, ERC721, ERC1155); Hats and POAP are labels.
- Funds enter jars only through `deposit()`; the UI never suggests a plain transfer.
- Solidity never writes client files; `scripts/sync-deployments.ts` owns the registry.
- Immutable jar rules are never "patched": a wrong jar is abandoned and re-created.
- Secrets never enter files, workflows or chat; mainnet transactions are signed by a human after
  a no-broadcast simulation and final review. The Foundry keystore is the default script path;
  the stipend app may submit directly to the existing factory from a human-controlled wallet.
  Agents never sign or send mainnet transactions.
- Semantic Tailwind tokens only (no raw hex classes); `log` from `@/lib/app/logger`, no `console`.
- Conventional commits; PRs target `dev`; `main` only receives release merges and deploys to Vercel.

## Workflow

1. Research before changing anything non-trivial: read the rule file for the path, the context
   map, and the tests that already cover the area.
2. Plan in small verifiable steps; each step ends in a command that proves it.
3. Implement test-first where a seam exists (`.claude/skills/tdd`).
4. Verify: `bun check`, the touched test files, the full suite for the package, a production build
   when routes, config or dependencies changed, `forge build --sizes` when contracts changed.
5. Review along Standards and Spec axes before shipping (`.claude/skills/review`).
6. Use `.claude/skills/ship-change` only through the requested stage. A readiness check leaves files,
   Git and external records unchanged. A commit request ends with a verified local commit.
   A push does not authorize opening a PR, and publication does not authorize deploying. A pull
   request into `dev` is the exception to asking: it merges without further authorization once
   its tier's proof holds on the current head, the listed jobs are green and every review thread
   is answered (afo's decision of 18 Dec 2026). A merge into `main` is a release and waits for afo.
   Follow the active tool’s commit and PR attribution rules using current session evidence.

## Change criticality

Critical: `contracts/**`, `client/hooks/jar/**`, `client/lib/jar/**`, `client/config/**`,
anything touching addresses, chain ids, amounts or gates. Sensitive: `client/components/jar/**`,
`.github/**`, `scripts/**`, dependency manifests. Routine: the rest. See
`.claude/context/values.md` for what each level requires.

Changes that move funds, change who can claim or touch the multi-sig or Hats tree require the
user’s explicit go-ahead in the same turn after a dry run. Only a human signs mainnet transactions
from a Foundry keystore. Follow `.claude/rules/deployment.md` and `docs/DEPLOYMENT.md`.

## Rules and their enforcers

| Rule | Enforcer | Evidence |
| --- | --- | --- |
| Use the jar chain, token decimals and intended access gate for every transaction. | Reviewer traces the read and write paths. Client tests cover input conversion and transaction preparation. | `client/__tests__/hooks/jar/createV2CreateArgs.test.ts` and `client/__tests__/hooks/jar/useJarTransactions.test.tsx` |
| Keep explicit zero fees distinct from the factory default. | Foundry tests for zero, custom and sentinel values | `contracts/test/CookieJarFactory.t.sol` |
| Route deposits through `deposit()` and keep jar rules immutable. | Contract tests plus review of the client and contract together | `contracts/test/CookieJar.t.sol` and `contracts/src/CookieJar.sol` |
| Generate deployment addresses and ABIs from their sources. | Shared local file-tool guards block direct edits to `client/config/deployments.auto.ts` and `client/generated.ts`. | `scripts/sync-deployments.ts` and `bun generate` |
| Use Vitest for client tests. | Claude’s Bash guard and the shared repository command guard block bare `bun test`. | `cd client && bun run test` |
| Rehearse first and leave mainnet signing to a human. | Local guards flag live commands. The signer verifies the dry run, network, amounts and recipient. | `.claude/rules/deployment.md` and `docs/DEPLOYMENT.md` |

### Pull request proof

Use [the local merge policy](.agents/merge-policy.json) for `dev`. Apply the highest matching tier. Treat addresses, amounts, chain IDs and eligibility as critical everywhere. The policy covers the local client and the shared and stipend packages on `dev`. Check the listed jobs on the current head and `Client and stipend production builds` when present on the target branch. Check `Foundry build, tests and coverage` when the contract workflow selects the paths. Its coverage step is best effort. Slither is advisory.

Use merge commits for authorized merges. Keep auto-merge and branch deletion off. [CODEOWNERS](.github/CODEOWNERS) routes review. Local policy does not configure GitHub protection. [Repository guard rules](.agents/policy.json) require the shared local hooks. Notices request review without blocking edits.

## Multi-agent and repo safety

- Stay on the current branch; never reset or rewrite shared history; do not run bulk destructive
  git operations without a fresh, explicit instruction.
- `lib/openzeppelin-contracts` shows untracked content after installs (ERC777 shims); leave it.
- Agent worktrees live under `.claude/worktrees/` (ignored); remove yours when done.

## Verify before claiming success

"Should work", "probably fixed" and unrun commands are not evidence. Quote the command and its last
lines. For chain code, add a read from Anvil or the live contract (`cast call`). For UI, a
screenshot or a Playwright assertion.

## Writing for humans

Lead with the outcome, then evidence, then the next step. Short sentences, no em dashes, no
marketing tone. Linear issues and PR bodies: problem or outcome first, one topic per issue, never
raw agent output.
