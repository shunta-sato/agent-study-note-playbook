# Study-Note Playbook Migration

## Purpose / Big Picture

Move the study-note authoring and validation skills out of `agent-instructions-playbook` into this focused repository so the main software-development playbook can stay scoped to engineering workflows while study-note workflows continue to evolve independently.

## Scope

In scope:

- Migrate the five study-note skills from `agent-instructions-playbook`.
- Preserve the study-note trigger evals, checker script, validation scripts, and command wrapper needed to verify the migrated assets.
- Initialize focused repository docs: `AGENTS.md`, `README.md`, `COMMANDS.md`, `REFERENCES.md`, and plan scaffolding.
- Open a companion cleanup PR in `agent-instructions-playbook` after this migration branch is published.

Out of scope:

- Changing the study-note skill behavior during migration.
- Adding non-study-note software-development skills to this repository.
- Closing or modifying older hold PRs outside the companion cleanup PR.

## Constraints / Quality Targets

- The migrated repository must pass `make verify`.
- The generated agent index and README catalog must be current.
- Study-note workflow contracts remain separated by source shape: textbook-style, narrative/problem-framing, and technical essay.
- The source repository cleanup must remove only assets that now live here.

## Context & Orientation

- Migrated skills live under `.agents/skills/`.
- The study-note checker lives at `.agents/skills/textbook-quality-gate/scripts/check_study_notes.py`.
- Trigger boundary seeds live at `evals/skill-triggers/study-note-workflows.json`.
- Canonical commands are documented in `COMMANDS.md` and implemented in `Makefile`.

## Design

This repository has no default software-development workflow skill. Its always-loaded routing in `AGENTS.md` points agents to classify the source shape first, then use the matching study-note workflow and finish publish/sync work with `textbook-quality-gate`.

The migration keeps generic repository scripts because they provide deterministic validation for generated indexes, skill metadata, trigger evals, and inventory drift.

## Validation & Acceptance

Acceptance criteria:

- `python3 scripts/generate_agent_index.py --check` passes.
- `python3 scripts/validate_skills.py` validates exactly the migrated study-note skills.
- `python3 scripts/validate_skill_trigger_evals.py` validates study-note trigger evals against the migrated skill set.
- `python3 scripts/report_skill_inventory.py --check --format text` reports no errors.
- `make verify` passes.

## Progress (WBS)

- [x] Clone `agent-study-note-playbook`.
- [x] Copy study-note skills, trigger evals, checker, validation scripts, and command wrapper.
- [x] Replace broad source-repo docs with focused study-note docs.
- [x] Regenerate the agent index and README skill catalog.
- [x] Run focused validation commands and `make verify`.
- [ ] Publish the migration branch and open the destination repository PR.
- [ ] Publish the companion source repository cleanup PR.

## Surprises & Discoveries

- The destination repository initially contained only `LICENSE`, so this PR also initializes the repository-level playbook scaffolding.
- `COMMANDS.md` could be marked initialized only after `make verify` passed in the destination repository.

## Decision Log

- Decision: Keep the generic validation scripts in this repository.
  Reason: the migrated study-note skills still rely on generated indexes, skill metadata checks, trigger eval validation, and inventory reporting.

- Decision: Do not migrate `dev-workflow` or `quality-gate` from the source repository.
  Reason: study-note work has its own final gate, and this repository should not inherit unrelated software-development routing.

## Handoff

Current branch: `codex/migrate-study-note-skills`.

Completed:

- Initial migration and focused repository docs are staged for review.
- Destination repository `make verify` passed after adding this plan.

Next:

- Commit and push this branch.
- Open a draft PR against `main`.
- Create the source repository cleanup branch and PR against `codex/skillset-goal-alignment`.

## Outcomes & Retrospective

Pending PR publication.
