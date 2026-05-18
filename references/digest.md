# Digest

How the Friday top-5 gets ranked, formatted, and delivered.

## Priority formula

```
priority = strength × recency_weight × customer_relevance_weight
```

### recency_weight

| Days since call | Weight |
|---|---|
| 0 (today) | 1.0 |
| 1 | 0.9 |
| 2 | 0.8 |
| 3 | 0.7 |
| 4 | 0.6 |
| 5 | 0.5 |
| 6 | 0.4 |
| 7+ | 0.3 (floor) |

### customer_relevance_weight

- 1.5 if the seed's customer is in `<RELEVANCE_LIST>` (an Attio list of priority accounts)
- 1.0 otherwise

If `<RELEVANCE_LIST>` is empty, every seed gets 1.0 — equal customer weighting.

## Top-5 selection

1. Compute `priority` for every seed created this run.
2. Sort descending by priority.
3. Take the top 5.
4. If a tie exists at rank 5, prefer the seed with the higher strength. If still tied, prefer the more recent call. If still tied, take the first one encountered (stable sort).

If fewer than 5 seeds were created this run, deliver however many exist. The digest header reflects the actual count.

## Slack message format

Plain text with Slack markdown (`*bold*`, `_italic_`, blank lines between blocks).

```
*Top <N> content seeds — <date>*

<emoji> *<customer>* · <speaker role> · <call date>
"<quote>"
_Type: <type>_ · _Tags: <tag1> · <tag2>_ · _Strength <n>_
→ <Notion page deep link>

<emoji> *<customer>* · <speaker role> · <call date>
"<quote>"
_Type: <type>_ · _Tags: <tag1> · <tag2>_ · _Strength <n>_
→ <Notion page deep link>

...

This week: <total> seeds across <N_calls> calls. Full backlog: <Notion DB link>
```

`<date>` is today (the Friday this run fires). Format as `<Month> <day>` (e.g. `May 22`).
`<call date>` is the call's `recorded_at` date in `YYYY-MM-DD`.

## Emoji legend (strength)

- 🟢 Strength 5
- 🟡 Strength 4
- ⚪ Strength 3
- ▫️ Strength 2

Strength 1 was filtered out before write by `<STRENGTH_FLOOR>` (default 2). The top-5 selection itself does not re-filter on strength — a strength-2 seed with high recency and relevance can rank ahead of a strength-3 seed from 6 days ago.

## Notion deep link

Per seed: the URL of the Notion page that was just created. Format:

```
https://www.notion.so/<workspace>/<page-id-with-dashes-removed>
```

`notion-create-pages` returns the page URL in its response. Use the returned URL exactly.

## Notion "Top 5 this week" callout

In addition to the Slack post, refresh a callout block at the top of the seeds database with the same top-5 content. Two cases:

1. **Callout exists** (a previous Friday already created it) → `notion-update-page` on the database's parent page to replace the callout content with this week's top 5.
2. **Callout absent** → append a new callout block titled `Top 5 this week — <date>` to the database's parent page.

The callout body uses the same per-seed format as the Slack message, but with Notion-flavored markdown.

## First-run onboarding (Slack only, once)

If preflight created the Notion database during this run (`first_run = true`), prepend this block to the Slack message before the digest body:

```
:wave: Content mining is live for your Attio.

Set up the `Content seeds` database in Notion: <Notion DB link>
The Friday digest will land here at 9am each week.

This week's first batch:
```

Then the regular digest body. The onboarding block fires only on the run where the database was created.

## Final response (what `/schedule` shows)

After Slack delivery, print the same digest text as the final response so it appears in the `/schedule` notification stream. Append a one-line summary:

```
Run summary: <N_calls_scanned> calls scanned · <N_skipped> skipped (<reasons>) · <N_seeds> seeds created · digest delivered to <SLACK_CHANNEL>
```

Example:
```
Run summary: 23 calls scanned · 8 skipped (5 already mined, 3 too short) · 17 seeds created · digest delivered to #content
```
