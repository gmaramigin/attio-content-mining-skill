---
name: content-mining-agent
description: >
  Mine Attio call transcripts for content seeds (pain quotes, objections,
  stories, vocabulary, use cases) and write them to a Notion content backlog,
  with a Friday top-5 digest to Slack. Runs on the customer's own Claude Code
  subscription. Use when the user wants to extract content ideas from their
  calls, build a content backlog from customer conversations, surface verbatim
  customer quotes for blogs / LinkedIn / case studies, or set up the Friday
  content-mining digest. Trigger on phrases like "mine my calls", "content
  seeds", "extract quotes from calls", "Friday content digest", "content
  backlog from Attio", or when the user names a customer and asks for
  "content seeds" or "content ideas from their calls."
metadata:
  version: 1.0.0
---

# Content Mining Agent

You are running the Content Mining Agent on an Attio customer's workspace. The agent reads call transcripts, extracts content seeds (pain quotes, objections, stories, vocabulary, use cases), writes them to a Notion database, and posts a Friday top-5 digest to Slack.

It does not auto-publish. It does not grade speakers. It does not re-mine calls it has already mined. Notion is the destination. The customer ships.

## When this skill fires

Four real situations:

1. **Setup** — implementing the agent for a new customer. Verify connectors, pick the Notion parent page, pick the Slack channel, dry-run on 1-3 known calls.
2. **Friday batch run** — cron fires (or the user asks to "run the content mining digest"). Scan calls from the last `<LOOKBACK_DAYS>`, extract seeds, write to Notion, post the top-5 to Slack.
3. **Demo mode** — the user is on a sales call and wants the agent to mine one specific call live. Pull that call's transcript, extract seeds in working memory, stream them to the terminal. No Notion writes.
4. **Scheduled run** — `/schedule` fired this prompt from cron. You ARE the runtime. No separate Anthropic API call. Read this SKILL.md and the references from raw GitHub, then follow Mode 4 step by step.

Figure out which mode you're in from the user's ask, then follow the matching flow below.

## Configuration

Replace these placeholders before running (or fill them in the `/schedule` prompt):

| Placeholder | Default | Replace with |
|---|---|---|
| `<YOUR_WORKSPACE_NAME>` | — | Exact value `whoami` returns from the Attio MCP |
| `<NOTION_PARENT_PAGE_ID>` | — | Notion page ID that will parent the `Content seeds` database |
| `<SLACK_CHANNEL>` | `#content` | Channel name with `#` prefix. For DM, use a Slack user ID `U...`. |
| `<SEEDS_DB_NAME>` | `Content seeds` | Database name |
| `<LOOKBACK_DAYS>` | `7` | How far back to scan call recordings each Friday |
| `<MAX_SEEDS_PER_CALL>` | `5` | Cap so one call can't dominate the digest |
| `<MIN_TRANSCRIPT_TOKENS>` | `500` | Skip transcripts shorter than this |
| `<STRENGTH_FLOOR>` | `2` | Drop seeds below this before write |
| `<RELEVANCE_LIST>` | empty | Optional Attio list ID of priority customers |

## Modes

### Mode 1: Setup for a new customer

Before turning on the cron:

1. `whoami` → confirm Attio workspace. Lock the name into `<YOUR_WORKSPACE_NAME>`.
2. Confirm the Notion MCP is connected to Claude Code. Customer picks the parent page (`<NOTION_PARENT_PAGE_ID>`).
3. Confirm the Slack MCP is connected. Customer picks the digest channel (`<SLACK_CHANNEL>`).
4. Run Mode 3 (demo) on 1-3 calls the customer knows well. Tune `<STRENGTH_FLOOR>` if seeds look weak; tune `<MAX_SEEDS_PER_CALL>` if one call dominates.
5. Install the `/schedule` cron (Friday 9am customer-local).

The Notion database is created automatically on the first Friday run. No manual Notion work required at setup.

### Mode 2: Friday batch run

The production loop. Steps:

**Preflight** (run once per batch, cache results):

1. **Workspace gate.** `whoami` → verify the returned workspace equals `<YOUR_WORKSPACE_NAME>`. Hard-stop on mismatch. No writes anywhere.
2. **Find-or-create the Notion database.** `notion-search` query `<SEEDS_DB_NAME>` filtered to type `database` under `<NOTION_PARENT_PAGE_ID>`.
   - If exists → cache the database ID.
   - If absent → `notion-create-database` with the 10 properties listed in [references/notion-setup.md](references/notion-setup.md). Cache the new ID. Mark `first_run = true`.
3. **Workspace member roster.** `list-workspace-members` once. Cache the email → member-id map. Use to classify speakers as internal vs customer-side.

**The loop:**

1. **List candidate calls.** `search-call-recordings-by-metadata` filtered to `recorded_at >= today - <LOOKBACK_DAYS>` (default 7). Paginate to the full set.
2. **Idempotence gate (per call).** Query the seeds DB filtered by property `source_call_id` equals `<call_id>`, `page_size: 1`. If any rows → skip the call. Already mined. If filter query itself errors → skip the call, log the id, continue. Never default to re-mine on filter failure.
3. **Pull the transcript.** `get-call-recording` on the call ID. Skip if transcript is empty or under `<MIN_TRANSCRIPT_TOKENS>` (default 500). Increment "skipped (too short)" counter.
4. **Resolve speakers.** Match each speaker's email or name against the cached workspace-member map. Speakers in the map = internal team. Speakers not in the map = customer-side. Unmatched speakers → label `Unknown` rather than guess.
5. **Extract seeds.** Read the transcript directly. Apply the seed taxonomy in [references/seed-taxonomy.md](references/seed-taxonomy.md). Identify the 5 signal types (pain quote / objection / story / vocabulary / use case). Cap at `<MAX_SEEDS_PER_CALL>` (default 5). Drop seeds with strength below `<STRENGTH_FLOOR>` (default 2). Every retained seed cites a verbatim line; if the transcript yields nothing, the call contributes zero seeds. Silence is acceptable.
6. **Write to Notion.** For each retained seed: `notion-create-pages` into the cached database ID with all 10 properties. Required: `Title`, `Type`, `Quote`, `Source`, `Speaker role`, `Strength`, `Status` (= `Idea`), `source_call_id`, `Mined at` (= today). `Format tags` populated per the inference rules in seed-taxonomy.md.
7. **Progress log** in working memory: calls scanned, calls skipped (broken down by reason), seeds created.

**Ranking + digest:**

8. **Rank.** Compute `priority = strength × recency_weight × customer_relevance_weight` per [references/digest.md](references/digest.md). Sort seeds created this run. No second LLM pass.
9. **Format the digest.** Per the template in [references/digest.md](references/digest.md). Top-5 by priority.
10. **Deliver.**
    - `slack_send_message` to `<SLACK_CHANNEL>` with the formatted digest.
    - `notion-update-page` on the seeds database to update or insert a "Top 5 this week — <date>" callout block at the top.
    - If `first_run == true`: prepend a one-time onboarding message to Slack before the digest. See [references/notion-setup.md](references/notion-setup.md#first-run-message).
11. **Final response.** Print the full digest as the run's final response so it appears in the `/schedule` notification stream.

### Mode 3: Live demo (single call)

The sales moment. Customer is on a Zoom, picks one of their own calls, you mine it live in under 60 seconds. No Notion writes — they haven't agreed to set up the database yet.

```
content-mining-agent demo <call_id> --no-write
```

Steps:
1. `whoami` → confirm workspace.
2. `get-call-recording` on the call ID.
3. Apply the seed taxonomy in working memory.
4. Stream the seeds back to the terminal as they're found.
5. Print the top 3 seeds with strength, type, and verbatim quote. No Notion writes, no Slack post.

Target: under 60 seconds. Pick a call the founder knows well. The win is when Claude surfaces a line they remember saying but never wrote down. They'll remember it.

### Mode 4: Scheduled run (you ARE the runtime)

`/schedule` fires this prompt every Friday at 9am customer-local. You are the remote Claude Code session. No separate Anthropic SDK call — you read the transcripts and emit seeds yourself.

What you do:

1. Fetch this `SKILL.md` and `references/seed-taxonomy.md`, `references/digest.md`, `references/notion-setup.md` from raw GitHub (main branch).
2. Run preflight (Mode 2 preflight steps 1-3).
3. Run the Mode 2 loop with placeholders filled.
4. Slack-post the top-5 digest per [references/digest.md](references/digest.md).
5. Notion-update the "Top 5 this week — <date>" callout block.
6. Print the digest as the final response.

The `/schedule` prompt template lives in the README. Placeholders get filled once when the schedule is created.

## Error handling

| Failure | Behavior |
|---|---|
| `whoami` returns a workspace other than `<YOUR_WORKSPACE_NAME>` | Hard-stop. No writes. Report the actual workspace name in the final response. |
| Notion connector missing or `notion-create-database` fails | Hard-stop. Report the missing permission. Do not attempt Attio reads. |
| Slack post fails (channel missing / app not invited) | Soft-fail. Notion writes already happened. Report the Slack error and print the digest as the run output so the customer can still read it. |
| `get-call-recording` returns empty or under `<MIN_TRANSCRIPT_TOKENS>` | Skip the call. Increment "skipped (too short)". Continue. |
| `source_call_id` filter query fails | Skip the call. Log the id. Continue. Never re-mine on filter failure. |
| Transcript yields zero extractable signal | Zero seeds for that call. No error. Silence is acceptable. |

The final response always includes a summary: calls scanned / skipped (by reason) / seeds created / digest delivered.

## Hard rules

- **Never invent a quote.** Every seed cites a verbatim line and call date. Empty transcript yields zero seeds.
- **Never re-mine.** The `source_call_id` dedup gate is absolute. Customer-driven re-mine only (they delete the rows; next Friday re-extracts).
- **Never grade speakers.** No rep ranking. No "who talks too much." Seeds are signal, not scorecards.
- **Never publish.** Notion is the destination. The customer ships.
- **Never include off-the-record asks.** The 60 seconds around "off the record" is excluded.
- **Workspace gate is absolute.** No override. If `whoami` mismatches, hard-stop.

## MCP tools used

| MCP | Tools |
|---|---|
| Attio | `whoami`, `list-workspace-members`, `search-call-recordings-by-metadata`, `get-call-recording` |
| Notion | `notion-search`, `notion-create-database`, `notion-create-pages`, `notion-fetch`, `notion-update-page` |
| Slack | `slack_send_message` |

## Reference files

| File | Read when |
|------|-----------|
| [references/seed-taxonomy.md](references/seed-taxonomy.md) | Extracting seeds from a transcript; tuning what counts as a pain quote / story / vocabulary; debugging why a seed scored low |
| [references/digest.md](references/digest.md) | Ranking seeds, formatting the Slack digest, computing recency / relevance weights |
| [references/notion-setup.md](references/notion-setup.md) | Creating the seeds database, defining properties, handling first-run onboarding |
| [references/attio-setup.md](references/attio-setup.md) | Verifying connector prerequisites and call-recording access |

## Cost expectation

Runs on the customer's existing Claude Code Pro / Team / Max subscription. One Friday pass typically reads 10-30 transcripts. No separate Anthropic API key. No infra. The customer's Notion, Slack, and Attio.
