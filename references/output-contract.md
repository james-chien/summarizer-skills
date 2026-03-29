# Output Contract

Return exactly this JSON shape:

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

## Field Rules

- `title`: Use the source title when available. Otherwise infer a concise title only when the topic is obvious. Else use `null`.
- `summary`: Keep to 150 words or fewer and preserve the source's core meaning.
- `key_points`: Return 5 to 10 items when the source supports that density.
- `entities`: Return distinct named items or stable concepts that help retrieval and follow-on reasoning.
- `actionable_insights`: Return only decision-relevant or action-oriented items. Use `[]` when absent.
- `confidence`: Return a number from `0` to `1`.

## Self-Check

Before returning the JSON, verify all of the following:

1. Every claim is supported by the source.
2. The `summary` fits within 150 words.
3. `key_points` are non-overlapping and high signal.
4. `entities` are specific enough to be useful.
5. `actionable_insights` are present only when justified.
6. The JSON is syntactically valid and contains all required keys.

## Priorities

Rank tradeoffs in this order:

1. Faithfulness to source
2. Information density
3. Usefulness for downstream agents
4. Structured consistency
