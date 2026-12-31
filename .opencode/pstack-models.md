# pstack model configuration. One line per role. Delete a line to fall back to inherit-parent (the parent chat model).
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit the subagent `model`). Alias entries in a panel list still count toward its fan-out.
# Values are `provider/model#variant` (see `opencode models`; variants per model in `opencode api GET /api/model`). The variant carries the effort. Cursor slugs (claude-opus-5-5-xhigh, grok-4.7-xhigh-fast) are not valid here.
# budget: large (xhigh)
# chores: one-shot shell work with no code change to design (kill, clean, build, relaunch, shell checks, formatting, package upgrades, lockfile refresh, git pull/push, PR/CI status checks). A real line, not a comment: the comment form gets skipped.
chores: opencode-go/hy4-flash#high
# thinking: deepseek-v4.1-flash runs #max (orchestrator, judgment, prose, synthesis); muse-ember-1.1 runs #max (codegen, workers, tooling); subq-savant-1.5 runs #max (research); hy4-flash runs #high (exploration, chores). All four models are live in the OpenCode v2.7.0 catalog; keep every provider/model#variant valid there.
# parent session: use the interactive session's selected model; role lines below affect subagents only.
feature, refactoring: opencode-go/muse-ember-1.1#max
bug-fix: opencode-go/muse-ember-1.1#max
perf-issue: opencode-go/muse-ember-1.1#max
hillclimb: opencode-go/muse-ember-1.1#max
judgment and prose: opencode-go/deepseek-v4.1-flash#max
hardest tasks: opencode-go/deepseek-v4.1-flash#max
how explorer: opencode-go/hy4-flash#high
how explainer: opencode-go/deepseek-v4.1-flash#max
why investigators: opencode-go/subq-savant-1.5#max
why synthesizer: opencode-go/deepseek-v4.1-flash#max
reflect tooling: opencode-go/muse-ember-1.1#max
reflect judgment, divergent, synthesizer: opencode-go/deepseek-v4.1-flash#max
arena runners: opencode-go/muse-ember-1.1#max, opencode-go/deepseek-v4.1-flash#max
arena cross-judge pool: opencode-go/deepseek-v4.1-flash#max, opencode-go/muse-ember-1.1#max
swarm workers: opencode-go/muse-ember-1.1#max
architect runners: opencode-go/deepseek-v4.1-flash#max, opencode-go/muse-ember-1.1#max
interrogate reviewers: opencode-go/deepseek-v4.1-flash#max, opencode-go/muse-ember-1.1#max
