# Seed Taxonomy

The 5 signal types Claude scans for in every transcript, plus the evidence rules, strength rubric, format-tag inference, and anti-patterns.

## The 5 signal types

| Type | What it is | What it isn't | Example |
|---|---|---|---|
| Pain quote | Verbatim line where the customer names a frustration, cost, or broken status quo. Customer's own words. | Team interpretation of a complaint. Anything paraphrased. | "We had 47 custom fields on Deal and nobody used 40 of them." |
| Objection | A reason the customer pushed back on a decision (buy, switch, expand). Names who raised it and what's unresolved. | A clarifying question. A request for more info. | "Sarah said procurement wouldn't approve another vendor before Q4." |
| Story | A before-and-after arc with setup, trigger, outcome. | A feature list. A hypothetical. | "We tried Salesforce for 6 months, paid $40k in consultants, and went back to spreadsheets in November." |
| Vocabulary | Domain term the customer used naturally that the team would otherwise invent or borrow. | Generic SaaS words. Terms already in internal use. | "Dry powder", "anchor LP", "champion dilution" — used by buyers, not us. |
| Use case | A specific workflow the customer described that Attio + agents could own. Names actor, trigger, outcome. | A feature wish. A roadmap suggestion. | "Every Friday I screenshot 3 deal cards and DM them to my partner." |

## Evidence rules (hard)

- Every seed cites the call (date, customer name, recording link).
- Pain quotes and stories are verbatim — copied exactly from the transcript. If you paraphrase, drop strength by 1 and prepend `[Paraphrase]` to the quote field.
- Unmatched speakers labeled `Unknown` rather than guessed.
- Never invent a quote. A call with no extractable signal yields zero seeds. Silence is acceptable.

## Strength rubric (1-5)

| Score | Rule |
|---|---|
| 5 | Verbatim, named customer, emotional or specific. Ships as-is into a blog or LinkedIn opener. |
| 4 | Verbatim, useful, needs light editing. |
| 3 | Solid signal, paraphrased or partial quote. |
| 2 | Vague but worth keeping in the backlog. |
| 1 | Below the bar. Dropped before Notion write. |

Seeds with strength below `<STRENGTH_FLOOR>` (default 2) are filtered out before write. Strength ≥ 4 are eligible for the Friday top-5.

## Format tag inference

One seed can carry multiple tags. Tags are assigned in working memory based on these rules; no separate LLM pass.

| Tag | Rule |
|---|---|
| Blog | Story or pain quote with a clear setup and lesson, strength ≥ 4 |
| Case study | Story tied to a named customer with a before-and-after, strength ≥ 4, customer named |
| LinkedIn | Pain quote or vocabulary, short and contrarian, strength ≥ 3 |
| Tweet | Pain quote under 240 chars OR sharp vocabulary, strength ≥ 3 |
| FAQ | Objection — always tagged FAQ regardless of strength |
| Talk | Story or use case, strength ≥ 4 |

If a seed matches no tag rule, set `Format tags` to empty. Don't force a tag.

## Speaker role inference

After resolving the speaker against the workspace-member roster:

| Detected role | When |
|---|---|
| Founder/CEO | Speaker's title in Attio (or call metadata) contains `founder`, `ceo`, `co-founder`, `cto co-founder` |
| Exec | Speaker's title contains `chief`, `vp`, `head of`, `president`, `partner` |
| Manager | Speaker's title contains `manager`, `lead`, `director` |
| IC | Speaker's title is present but matches none of the above |
| Unknown | Speaker not matched to any Attio Person record, or title field is empty |

Never invent a role. If unsure, use `Unknown`.

## Title generation rule

One-line hook, ≤ 10 words. It's the seed's pitch. Examples:

- Pain quote: "47-field CRM trap" (not "Customer hates having too many custom fields")
- Story: "Why VC firm killed HubSpot in 30 days"
- Vocabulary: "Champion dilution"
- Use case: "Friday deal-card screenshot ritual"
- Objection: "Procurement freeze before Q4"

If you can't write a ≤ 10-word hook that's recognizable, the seed is probably weak — drop strength by 1.

## Anti-patterns (always skipped)

These never become seeds:

- **Generic product praise.** "The team loves it." Not a seed.
- **Internal team commentary recorded mid-call.** Skip.
- **Quotes from a competitor's website read aloud.** Skip.
- **Off-the-record asks.** The 60 seconds surrounding any "off the record" mention is an exclusion zone — skip every seed that would draw from it.
- **Self-praise quotes solicited by the team.** "Tell me again why you switched" → the response isn't organic signal. Skip.

## Output shape (per seed, in working memory before Notion write)

```json
{
  "title": "47-field CRM trap",
  "type": "Pain quote",
  "format_tags": ["Blog", "LinkedIn"],
  "quote": "We had 47 custom fields on Deal and nobody used 40 of them.",
  "source": "Acme VC · 2026-05-19 · <Attio call link>",
  "speaker_role": "Founder/CEO",
  "strength": 5,
  "status": "Idea",
  "source_call_id": "<Attio call UUID>",
  "mined_at": "2026-05-22"
}
```

Map field names to Notion property names exactly per [notion-setup.md](notion-setup.md).
