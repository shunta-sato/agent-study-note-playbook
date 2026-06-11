# AGENTS.md - AI agent core instructions

This repository is a reusable playbook for study-note authoring agents.

Keep this file short. Put detailed guidance in the on-demand playbooks under:
- `.agents/skills/<name>/SKILL.md` (repo skills for Codex and GitHub Copilot)

Explicit invocation differs by client:
- Codex: `$<skill>`
- GitHub Copilot CLI / agent mode: `/<skill>`

## Agent Index (generated)

This block is machine-oriented and always present in context.
Do not edit by hand. Update via: `python scripts/generate_agent_index.py --write`

<!-- BEGIN AGENT INDEX (generated) -->
```text
AGENT_INDEX_V1
meta|format=v1|max_bytes=8192|invoke=codex:$<skill>,copilot:/<skill>
defaults|workflow=none|finish=textbook-quality-gate|verify=COMMANDS.md
core|AGENTS.md|COMMANDS.md|PLANS.md|plans/README.md|README.md|REFERENCES.md
skills|name|short|skill_path
skill|problem-framing-narrative-study-workflow|Narrative problem-framing study workflow|.agents/skills/problem-framing-narrative-study-workflow/SKILL.md
skill|technical-essay-study-workflow|Technical essay study-note workflow|.agents/skills/technical-essay-study-workflow/SKILL.md
skill|textbook-learning-content-review|Textbook note semantic usefulness review|.agents/skills/textbook-learning-content-review/SKILL.md
skill|textbook-quality-gate|Study-note pack publication gate|.agents/skills/textbook-quality-gate/SKILL.md
skill|textbook-structured-content-workflow|Textbook-style study-note pack workflow|.agents/skills/textbook-structured-content-workflow/SKILL.md
end|AGENT_INDEX_V1
```
<!-- END AGENT INDEX (generated) -->

## Always-on principles

- Classify the source shape before choosing a workflow: textbook-style, narrative/problem-framing, or technical essay.
- Keep notes privacy-safe. Prefer paraphrase and original learning structure; use only short quotations when necessary and within applicable copyright limits.
- Preserve the learning contract for the selected source type. Do not apply textbook semantic checks to narrative or technical-essay packs.
- For publish/sync readiness, run `textbook-quality-gate` in the correct mode.
- Use the canonical commands in `COMMANDS.md` after changing skills, scripts, evals, generated indexes, or checker behavior.

## Verification commands

Use the canonical commands in `COMMANDS.md` (build, format/lint, tests).
If you cannot run a command, state why and provide a reproducible procedure.

## Required final response format

Return, in this order:
1. Change Brief (what/why, scope, assumptions, risks)
2. What changed (files + intent)
3. Verification (commands + results; or what you could not run)
4. Follow-ups (optional)
