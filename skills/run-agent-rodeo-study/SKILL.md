---
name: run-agent-rodeo-study
description: Turn a natural-language coding-agent benchmark, comparison, setup claim, or X post into an Agent Rodeo ride or fair budgeted study. Use when someone wants to test one setup; asks which model, harness, workflow, skill, plugin, or subagent setup is better, cheaper, faster, or more reliable; wants to challenge a public claim; or wants hbench commands without learning the CLI or manifest format.
---

# Run Agent Rodeo Study

Route the request before running agents.

1. Run `command -v hbench`, `hbench version`, and `hbench run --help`. Report the selected executable and version. Never prepend to `PATH` or switch binaries silently. If the installed CLI lacks a required flag, stop and tell the user how to update it; do not update it yourself.
2. Inspect harness versions, saved setup profiles (`hbench setup list/show`), installed skills/extensions/plugins, scenario prerequisites, and Agent Rodeo scenarios. Treat an X URL as attributed source material, not proof. Never install a system toolchain, harness, plugin, skill, or extension to make a ride pass.
3. For one setup on one scenario, use a direct ride: `hbench run`, the printed run ID with `hbench execute RUN_ID` or `hbench finish RUN_ID`, `hbench report`, and `hbench publish --preview RUN_ID`. Publish only after explicit approval. Do not create a Study manifest for one setup.
4. For two or more setups, create a public `hb.study.v2` comparison with `hbench study init --visibility public` unless the user wants to keep it private. Use a unique, durable manifest filename and ID; do not reuse a generic name such as `study.yaml`, because saved state is keyed by the Study ID. Saved profiles can be passed with repeated `--setup`; explicit model or skill treatments use repeated `--model` or `--skill`. A public Study may use `rodeo:slug@version` or a local scenario backed by a public repository and fixed commit. For a local scenario, pass its canonical YAML path and verify that every declared evaluator artifact and `source_lockfile` exists beside that source manifest before freezing the contract. Public arms may include personal setup metadata, local-skill hashes, prompt treatments, and validated external adapters. Ask only for missing comparison intent or a maximum authorized spend. Choose `controlled` when named axes must remain fixed and `ecological` when complete real-world setups compete.
5. Treat Study budget fields as frozen publication eligibility limits, not point estimates. `max_minutes_per_run` is a live kill timeout; give the slowest credible cell ample headroom. Default to at least twice the expected runtime and normally 45 minutes for repository tasks unless measured evidence or the user requires a different bound. Dollar and token limits are post-run checks, not hard provider caps. Omit optional dollar and token limits when the user has not requested them. When the user requires them, reserve enough room for normal variance and one-run overshoot; reduce the matrix before freezing it if the authorized maximum cannot provide that headroom. Never set a publishable limit equal to the expected cost, tokens, or duration.
6. Before model spend, run `hbench doctor -s SCENARIO`, `hbench study validate STUDY.yaml`, and `hbench study plan STUDY.yaml`. Confirm the canonical scenario mapping, immutable fetch inputs, arms, changed axes, scenario count, repeats, total run count, confounds, timeout, and optional stop thresholds. Correct all setup, path, trust, and fetch-plan problems before the first paid cell.
7. Run `hbench study run STUDY.yaml --approve-spend`, then `hbench study status STUDY.yaml`, `hbench study report STUDY.yaml`, and `hbench study publish STUDY.yaml --preview`. The publication preview is mandatory. It rechecks matrix completeness, run bindings, local-skill hashes, telemetry, and every frozen budget. If preview fails, do not create a Callout, edit the contract, or rerun paid cells automatically. Diagnose the exact failure and ask the user before creating a replacement contract. If an older CLI forced an already completed public-intent Study into private mode, use `hbench study promote PRIVATE.yaml --out PUBLIC.yaml` to verify and project the existing cells; do not rerun merely to change contract representation.
8. A Callout is the final irreversible step. Never create one before the full matrix completes and `hbench study publish STUDY.yaml --preview` succeeds. After preview, show the exact task-specific statement and get separate approval for Callout creation. Then create the Callout and run `hbench study publish STUDY.yaml`. Publication also requires separate explicit approval.
9. Get explicit approval before any model spend. If hbench prints a fetch plan, show its source, ref or checksum, reason, destination, and size. Let hbench ask `Proceed? [Y/n]`, or ask the user before running `hbench fetch approve <digest>` in a non-interactive session. Never approve a fetch on the user's behalf.
10. Record every run ID from command output and pass it to all later commands. Never use an implicit latest run when retries created more than one record. Use `hbench list runs` to explain pending and setup-failed records; do not delete them automatically.
11. Monitor sequential runs. Resume from recorded state after interruption. Never use Herdr or an orchestration agent as part of a measured arm. If Herdr exists, it may only monitor the operator workflow.
12. Do not call missing cost or child-agent usage zero. Mark telemetry incomplete; an incomplete setup cannot win an efficiency title.

For an original authored task, use the CLI scaffold path before submission:

```bash
hbench scenario new --out scenarios/task@1.yaml --id task@1 \
  --title "Task" --prompt "Implement the requested behavior." \
  --language go --files-json '{"README.md":"starter\n"}'
hbench scenario validate scenarios/task@1.yaml
```

See [scenario authoring](../../scenarios/README.md) for repository and
scaffold manifest rules. Upload a validated YAML through Agent Rodeo's
Community Scenarios page; do not put private evaluator files or target patches
in the public manifest.

Use [callout guidance](references/callouts.md) when the request is a public claim or challenge. Start from [the example](references/example.yaml) when useful.
