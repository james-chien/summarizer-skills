# Summarizer Skill

`summarizer` is a lightweight skill that turns source text into a compact, faithful JSON summary for both humans and downstream agents.

The skill is optimized for articles, documentation, transcripts, notes, and code explanations where structured output matters more than prose style.

## What It Produces

The skill returns exactly one JSON object with this shape:

```json
{
  "title": "string or null",
  "summary": "string, max 150 words",
  "key_points": ["string"],
  "entities": ["string"],
  "actionable_insights": ["string"],
  "confidence": 0.0
}
```

## Design Goals

- Preserve the source's actual claims without inventing missing facts.
- Keep summaries dense, compact, and easy to parse.
- Produce consistent fields that other agents and tools can rely on.
- Surface uncertainty explicitly through the `confidence` score.
- Distinguish between descriptive content and actionable content.

## How It Works

The skill instructs the model to:

1. Read the full source before summarizing.
2. Identify whether the input is technical, narrative, or mixed.
3. Extract the central claim, supporting facts, key entities, and any decisions or next steps.
4. Remove repetition and low-signal detail.
5. Return a single JSON object that matches the output contract.

## Repository Layout

- `SKILL.md`: primary instructions for the summarizer skill.
- `references/output-contract.md`: required JSON schema, field rules, and self-check.
- `agents/openai.yaml`: minimal agent-facing metadata and default prompt.

## Usage

Invoke the skill and provide either raw text or the contents of a fetched page:

```text
$summarizer
```

Typical uses:

- summarize an article into machine-readable JSON
- compress technical docs without losing important constraints
- convert meeting notes or transcripts into high-signal structured output
- extract entities, decisions, and next steps when they are present

## Field Behavior

- `title`: source title when available, otherwise `null` unless the title is obvious.
- `summary`: one paragraph, 150 words or fewer.
- `key_points`: usually 5 to 10 non-overlapping items when the source supports it.
- `entities`: named items or stable concepts that improve retrieval and follow-on reasoning.
- `actionable_insights`: only include real recommendations, risks, decisions, or next steps.
- `confidence`: score from `0.0` to `1.0` based on source clarity and completeness.

## Quality Bar

The skill explicitly avoids:

- unsupported claims
- redundant bullets
- generic entities
- fake action items
- flattening technical distinctions that change meaning
- schema drift

## Contributing

Contributions are welcome.

Please read **CONTRIBUTING.md** for contribution guidelines.

## Changelog

Project history and release notes are maintained in **CHANGELOG.md**.

## License

MIT
