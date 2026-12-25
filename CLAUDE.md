@AGENTS.md

# Cookie Jar in Claude Code

Read the path-specific rules before editing. The shared guide owns branch, attribution,
verification and deployment requirements.

## Entry points

- `.claude/rules/*.md` attach by path glob: `frontend.md` (client), `contracts.md`, `testing.md`,
  `deployment.md`.
- `.claude/context/values.md` is the quality contract and criticality matrix every skill points
  at; `.claude/context/architecture.md` is the codebase map.
- `.claude/skills/`: `/review`, `/ship-change`, `/audit` and `/deploy` are user-invoked; `tdd`, `debug`
  and `research` fire on their own when the task fits.
- `docs/DEPLOYMENT.md` is the runbook for the live stipend jar.
- `.claude/launch.json` starts the dev stack for the browser pane (`cookie-jar` = Anvil + seed
  deploy + Next on port 3000).
- `.claude/settings.json` wires the hooks in `.claude/scripts/`: a Bash guard (blocks `bun test`,
  dotenv reads and shared-branch rewrites, asks before mainnet commands) and Biome formatting on
  every edit.
