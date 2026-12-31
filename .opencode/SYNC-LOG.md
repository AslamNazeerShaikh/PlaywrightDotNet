# SYNC-LOG.md

Tracks upstream syncs of the project-local pstack core in `.opencode/`.
Source of truth: https://github.com/backnotprop/pstack (standalone mirror of `cursor/plugins/pstack`).
Vendor packs (dotnet, testing, UI, graphify) and ECC are synced separately; see `docs/18-harness-packs.md`.
The `.claude/` tree is a separate port checkout and is never touched by these syncs.

## 2026-12-31 — AngularStudy comparison: vendored superpowers, ponytail v5.4.0, live model map

- Compared the project-local OpenCode setup in `/Users/aslamshaikh/Projects/AngularStudy` against this repo. Adopted its self-contained plugin pinning and refreshes; did not copy its Angular-focused packs or fixed-agent model-roles plugin.
- Superpowers: replaced the git package entry (`superpowers@git+https://github.com/obra/superpowers.git`, cached v7.0.2 at `22f0b46`) with the unmodified vendored `obra/superpowers` v7.1.0 tree at `.opencode/vendor/superpowers/` (commit `522986d`), loaded as `./vendor/superpowers` in `.opencode/opencode.json`. No git cache or network lookup at load time.
- Ponytail: updated static skills/commands to v5.4.0 (commit `4b36f09c`): `ponytail-review` and `ponytail-help` text, `ponytail-review` command, new `ponytail-task-to-pr` skill and command. Kept it static (no plugin) so no mode-state file is written outside the repo. Local delta: adapted the `ponytail-task-to-pr` command to load the hidden skill via the `skill` tool instead of upstream's nonexistent plugin path.
- Model map (`pstack-models.md`, lean skill, `docs/23`, `docs/24`): retired IDs `opencode/inkling-2-small-free#max`, `opencode-go/beam-free#max`, and `opencode-go/muse-spark-1.3-contributor#high` replaced with live v2.7.0 models: codegen/workers `opencode-go/muse-ember-1.1#max`, judgment/synthesis `opencode-go/deepseek-v4.1-flash#max`, research `opencode-go/subq-savant-1.5#max`, quick/explore/chores `opencode-go/hy4-flash#high`. Variants verified against `opencode api GET /api/model` for a private project server.
- Matt Pocock subset sync: refreshed `domain-modeling` (SKILL/ADR/GLOSSARY), `grilling`, and `improve-codebase-architecture` (SKILL/HTML report) from upstream `558baad` via the AngularStudy vendor; preserved local `license: MIT` frontmatter and `Source:` attribution lines.
- Docs/instructions: `AGENTS.md` (subagent briefs, vendor/config scope, model routing), `docs/18-harness-packs.md` (superpowers vendor + ponytail static sections), and ECC model-selection text in `.opencode/instructions/INSTRUCTIONS.md`. The `.claude/` tree is untouched.

## 2026-11-17 — local divergence: reply evidence rule (both trees)

Deliberate local change, not upstream: the Writing the reply evidence bullet now groups sources once per section instead of tagging every sentence, and keeps verify-before-claim as its own bullet. Mirrored in `.opencode/skills/poteto-mode/SKILL.md` and `.claude/skills/poteto-mode/SKILL.md`. Future pstack re-vendors must preserve this divergence.

## 2026-11-08 — harness freshness audit: mattpocock re-vendor, other packs checked (no changes)

Full audit of all four harness packs against upstream (2026-11-08; design `docs/superpowers/specs/2026-11-08-harness-freshness-design.md`, plan `docs/superpowers/plans/2026-11-08-harness-freshness-plan.md`):

- mattpocock/skills (main, raw.githubusercontent fetch 2026-11-08, HTTP 200): re-vendored 2 files, local MIT attribution (`license: MIT` frontmatter, `Source:` lines, pre-`Source:` blank lines) preserved; no `disable-model-invocation` flags present or dropped.
  - `skills/domain-modeling/ADR-FORMAT.md`: upstream added the "Constraints not visible in the code." bullet under "What qualifies".
  - `skills/codebase-design/SKILL.md`: upstream reworked "Deep vs shallow" (ASCII box diagrams for deep/shallow modules) and added two TypeScript testability examples (`processOrder(order, paymentGateway)`, `calculateDiscount(cart): Discount`) under "Designing for testability".
- superpowers (`superpowers@git+https://github.com/obra/superpowers.git`): installed `22f0b46` equals upstream main HEAD `22f0b463e7a5e579904dd6211a520321035526f7`; `opencode plugin check` reports current. No update.
- ECC (`affaan-m/ECC` @ `d2ef2680`, VERSION `2.2.3`): all 29 installed files byte-identical to install base `ce42a22`; upstream drift zero. Local-vs-upstream diffs are all local V2/pstack adaptations; no merge.
- pstack (`backnotprop/pstack` @ `a6342ded43a2437e3c664b46c2cff103787773fd`, 0.15.36): one commit since last sync (`f104aa8`) touching only the mirror's own SYNC-LOG.md; zero commits in `skills/`, `agents/`, `commands/`, `prompts/`. No merge.
- ECC `architect.txt` and `python-reviewer.txt` remain uninstalled (flagged in task-3 report; no decision to install).

## 2026-11-07 — mirror f104aa8 (0.15.36), OpenCode V2 (2.2.6) audit

- Global OpenCode config removed (`~/.config/opencode/`, backed up to `~/opencode-global-config-backup-2026-11-07.tar.gz`). Config is repo-only now.
- Synced 26 files that were still raw upstream to the mirror (architect, arena, automate-me, create-verification-skill, how, interrogate, ketchup, maintain-verification-skill, poteto-help, poteto-mode playbooks and `scripts/worktree-audit.sh`, recall, reflect and its reviewer references, show-me-your-work, statechart scripts, swarm, why).
- Rewrote the mirror's V1 OpenCode lines for V2: `task`/`subagent_type` to `subagent`/`agent`, settings file `.opencode/pstack-models.md`, project skill folder `.opencode/skills/`, transcripts via `opencode session list`/`export`, and repo-local install text in poteto-help.
- `poteto-mode`, `agents/poteto-agent.md`, `no-comments`: `poteto-agent` and `comment-sicko` are registered V2 subagents (verified with `opencode debug agents`); spawn them by `agent` ID.
- `agents/comment-sicko.md`: body now equals the mirror (completes the REVIEW sync); dropped `edit: deny`, which blocked its comment deletions. `skills/no-comments/references/comment-sicko.md` synced too.
- `setup-pstack`, `pstack-models.md` comments, `docs/harness/opencode.md`: role values are `provider/model#variant`; the adapter now maps to V2 tools (`subagent`, `skill` with `id`, `shell`, `background`, `sessionID`).
- `opencode.json`: V1 keys migrated to V2 (`agents`, `system`, `permissions` arrays, `model#variant`); removed the `command` block, which Markdown commands always replaced; dropped MCP `enabled`. Commands use `subagent: true`, and four ECC commands gained frontmatter.

## 2026-11-06 — mirror 0.15.36

- `skills/poteto-mode/SKILL.md`: pulled upstream wording fixes (agent-facing prose rule, deslop line, control-skill line, babysit line, pause-safely line, rejected-slug protocol). Appended an OpenCode-only Harness section adapted from upstream. Kept the project tables rule in Writing the reply.
- `skills/setup-pstack/SKILL.md`: rewrote OpenCode-only. Detection via `opencode models`, settings file `.opencode/pstack-models.md`, budget ladder maps to model choice, `question` tool for prompts. Role list unchanged (17 roles, all `inherit-parent`).
- `skills/no-comments/SKILL.md`: adopted upstream steps 1-2 (general-subagent fallback, REVIEW keeps, go on with accepted findings after a second rejection).
- `skills/no-comments/references/comment-sicko.md`: added from upstream (was missing; step 1 points at it).
- `agents/comment-sicko.md`: added the upstream REVIEW mercy paragraph and REVIEW keeps to the report line. Kept OpenCode frontmatter (`mode: subagent`, edit deny).
- `agents/poteto-agent.md`: corrected the harness note (no `poteto-agent` subagent type here; use `general`/`explore`).
- `skills/statechart/`: SKILL.md already matches upstream; scripts already TypeScript. Renamed package `@cursor-skill/statechart` to `@pstack/statechart`.
- `opencode.json`: registered `harness-audit`, `model-route`, `quality-gate`, `loop-start`, `loop-status` (agentless, matching the existing pattern).
- `commands/learn.md`, `eval.md`, `verify.md`, `checkpoint.md`, `skill-create.md`: removed orphan `agent: build` frontmatter (no such agent is registered).
- `commands/skill-create.md`: "Claude Code skills" now reads "agent skills".
- `commands/loop-start.md`: runbook path `.claude/plans/` now reads `.opencode/plans/`.
- `instructions/INSTRUCTIONS.md`: removed unregistered agent rows (`architect`, `go-*`, `database-reviewer`), pointed architecture decisions at `planner`, `/tdd` now reads `/test-coverage`, fixed the dangling hook-controls anchor, rewrote the Claude model strategy provider-neutral, fixed the header line.
- `README.md`: replaced the benny automation setup with an OpenCode-only note (pack not copied; no automation runtime here).
- Fork note: this tree is intentionally OpenCode-only and diverges from upstream verbatim where upstream names other harnesses. Future syncs are manual three-way merges against the mirror, not clean pulls.
