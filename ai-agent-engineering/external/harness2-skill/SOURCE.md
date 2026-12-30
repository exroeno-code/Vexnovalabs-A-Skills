# Source and integration notes — Harness² skill

## Upstream provenance

- **Project:** [kenhuangus/harness2-skill](https://github.com/kenhuangus/harness2-skill)
- **Reviewed branch:** `main`
- **Pinned revision:** `64c373cbd9c2c4520efee84a6340506f546aca32`
- **Commit date:** 2026-10-20
- **License:** MIT; original license is preserved at `LICENSE`.
- **Upstream dependency:** [Google Research Harness²](https://github.com/google-research/harness2), which the upstream skill says to clone at commit `1cfe254`. That project is Apache-2.0; its code is **not** vendored in this import.

## Imported scope

All 29 useful tracked source files from the reviewed skill repository are preserved at this package root, including:
- Original `SKILL.md`, `README.md`, `skill.yaml`, and MIT license.
- All five reference guides.
- All five Python helper scripts.
- Adapter template and both Codex/OpenCode base-harness templates.
- The upstream acceptance test suite.

Only the upstream `.gitignore` was not copied. The import retains upstream layout so relative references and script paths remain meaningful.

## What it does

The skill drives a controlled Propose–Probe–Compose process to improve an agent's editable harness (system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins/hooks) while keeping model weights fixed. It is not a model-training workflow and does not alter model weights.

## Runtime and data boundaries

- Requires a separate Google Research Harness² clone at the pinned commit, plus the Python, Node, `uv`, Git, and platform-specific dependencies described by the upstream setup guide. It is not self-contained.
- Model-backed stages can transmit task prompts, source material, trajectories, deliverables, and harness files to the configured Vertex or Responses API endpoint. The endpoint and exact data classes must be disclosed before the first external call.
- The upstream scripts use subprocesses to invoke Harness². Candidate scripts, plugins, and hooks are supposed to be read as text, never executed as part of proposal review.
- The upstream safety reference states executor network access is unrestricted and that the Codex executor runs with its sandbox disabled. Follow its network-isolation guidance for measured runs.
- The upstream spend wrapper checks the estimate before the run and tallies recorded spend afterwards. The README explicitly says this is **not in-flight enforcement**; usage may exceed a cap before the final tally. A provider-side budget/stop control is required for dependable spend control.
- The upstream scripts and acceptance suite have been imported but were **not executed** in this repository change.

## VEXNOVA boundary

Use the VEXNOVA wrapper skill at `../harness2-optimization/SKILL.md` for the mandatory review, privacy, cost, human-approval, and adoption gates. Never permit an agent to adopt a self-modified harness, alter company-wide guardrails, or merge its own proposed policy changes without independent review and explicit approval.

## Verification status

The upstream repository tree and source files were inspected at the pinned revision. File layout and MIT license were preserved. No dependency installation, external Harness² clone, model call, benchmark run, acceptance test, or runtime validation was performed. This is a source import, not a configured or operating Harness² environment.
