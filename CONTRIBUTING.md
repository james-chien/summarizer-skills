# Contributing

Thanks for contributing to `summarizer`.

This repository is small and documentation-driven. Most changes will involve refining the summarization instructions, tightening the output contract, or improving agent-facing metadata.

## Scope

Contributions are most useful when they improve one of these areas:

- faithfulness to source text
- output consistency for downstream agents
- clarity of the JSON contract
- guidance for technical versus narrative inputs
- reduction of ambiguity, redundancy, or hallucination risk

## Repository Structure

- `SKILL.md`: core behavior and summarization guidance
- `references/output-contract.md`: required JSON schema and self-check
- `agents/openai.yaml`: display metadata and default prompt
- `README.md`: project overview and usage
- `CHANGELOG.md`: notable project changes

## Before You Change Anything

Read `SKILL.md` and `references/output-contract.md` end to end before making edits.

Changes should preserve these core properties:

- exactly one JSON object is returned
- `summary` stays at 150 words or fewer
- unsupported claims are never introduced
- `actionable_insights` are only included when justified by the source
- field behavior stays stable enough for downstream tooling

## Contribution Guidelines

- Keep instructions concrete and testable.
- Prefer tightening ambiguous language over adding more prose.
- Do not expand the schema unless there is a strong downstream need.
- Avoid examples or wording that encourage the model to invent facts.
- Preserve distinctions that matter for technical material, such as APIs, constraints, prerequisites, and failures.
- Do not force action items into descriptive or narrative-only sources.

## Updating the Skill

When editing `SKILL.md`:

- keep the workflow ordered and easy to follow
- keep field guidance aligned with the output contract
- avoid duplicate rules that can drift over time
- make failure modes explicit when they prevent common model mistakes

When editing `references/output-contract.md`:

- treat it as the source of truth for output shape
- keep the schema minimal and stable
- update the self-check if you add or tighten any output rules

When editing `agents/openai.yaml`:

- keep descriptions short and accurate
- ensure the default prompt matches the actual skill behavior

## Validation

Before submitting a change, verify:

1. The README, skill instructions, and output contract do not contradict each other.
2. The documented JSON shape matches the contract exactly.
3. New wording improves precision rather than adding noise.
4. The change does not weaken safeguards against hallucination or redundancy.
5. `CHANGELOG.md` is updated for notable user-facing or maintainer-facing changes.

## Changelog

Add notable changes to `CHANGELOG.md` under `Unreleased`.

Good changelog entries include:

- schema changes
- behavior changes that affect summary output
- new validation rules
- meaningful documentation or integration updates

## Pull Request Notes

A good pull request includes:

- a short explanation of the problem
- the exact files changed
- why the change improves reliability or usability
- any example inputs or outputs that helped validate the update

## License

By contributing, you agree that your contributions will be licensed under the MIT License that applies to this repository.
