# Agent Study-Note Playbook

This repository provides reusable Agent Skills for creating, reviewing, and validating structured Markdown study-note packs.

The goal is a focused study-note operating system: clear source classification, privacy-safe note authoring, semantic review by source type, and deterministic mechanical checks before publish or sync.

## Core files

- `AGENTS.md` - always-loaded core rules and the generated skill index
- `.agents/skills/*/SKILL.md` - repo-local Agent Skills for Codex and GitHub Copilot
- `evals/skill-triggers/study-note-workflows.json` - trigger boundary seeds for study-note skills
- `COMMANDS.md` - canonical build / lint / test commands
- `Makefile` - command wrapper used by `COMMANDS.md`
- `PLANS.md` - guide for ExecPlan operations
- `REFERENCES.md` - reference links and source notes

## Quick Start

1. Open `AGENTS.md` first. It contains the always-on study-note rules and generated skill index.
2. Choose the workflow by source shape:
   - textbook-style concept/method/pattern taxonomy
   - narrative/problem-framing case source
   - technical essay or argument-first source
3. Use `$skill-name` in Codex or `/skill-name` in GitHub Copilot CLI / agent mode for explicit invocation.
4. Run `textbook-quality-gate` before publish or sync.
5. After changing skills, scripts, evals, or generated indexes, run the validation commands below.

## Skill Map

### Study-note authoring and review

- `textbook-structured-content-workflow` - build textbook-style learning packs from expository sources with stable concepts, methods, patterns, or taxonomies
- `textbook-learning-content-review` - semantic review for textbook-style notes that risk definition-only or mechanically summarized content
- `textbook-quality-gate` - final gate for textbook learning packs and shared mechanical-only checks for other study-note packs
- `problem-framing-narrative-study-workflow` - build narrative/problem-framing learning packs around misframing, reframing, consequence, and reader application
- `technical-essay-study-workflow` - build technical essay learning packs around claim, reasoning, context, practice, and applicability limits

The generated full index in `AGENTS.md` is the authoritative machine-readable list.

## Generated Skill Catalog

This block is regenerated from `.agents/skills/*/SKILL.md`. Keep the role-based Skill Map above hand-authored for humans.

<!-- BEGIN README SKILL CATALOG (generated) -->
| Skill | Description | Source |
| --- | --- | --- |
| `problem-framing-narrative-study-workflow` | Narrative problem-framing study workflow | `.agents/skills/problem-framing-narrative-study-workflow/SKILL.md` |
| `technical-essay-study-workflow` | Technical essay study-note workflow | `.agents/skills/technical-essay-study-workflow/SKILL.md` |
| `textbook-learning-content-review` | Textbook note semantic usefulness review | `.agents/skills/textbook-learning-content-review/SKILL.md` |
| `textbook-quality-gate` | Study-note pack publication gate | `.agents/skills/textbook-quality-gate/SKILL.md` |
| `textbook-structured-content-workflow` | Textbook-style study-note pack workflow | `.agents/skills/textbook-structured-content-workflow/SKILL.md` |
<!-- END README SKILL CATALOG (generated) -->

## Skill layout

Project skills live only under `.agents/skills`. Do not mirror them into `.github/skills`; current Codex and GitHub Copilot both support `.agents/skills` as a project-skill location.

Use `$skill-name` in Codex and `/skill-name` in GitHub Copilot CLI / agent mode when explicit invocation is needed. Keep short, always-on rules in `AGENTS.md`; move detailed procedures, examples, and templates into skills, `references/`, or `templates/`.

## Validation

Run these after changing skills or the agent index:

- `python scripts/validate_skills.py`
- `python scripts/validate_skill_trigger_evals.py`
- `python scripts/report_skill_inventory.py --check --format text`
- `python scripts/generate_agent_index.py --check`

Run the full repository chain with:

- `make verify`
