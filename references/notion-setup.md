# Notion Setup

How the seeds database gets found or created on the first run, and how the agent writes seeds into it.

## Find-or-create

On every batch run, before the loop:

1. `notion-search` query: `<SEEDS_DB_NAME>` (default `Content seeds`), `filter.value: database`.
2. Walk the results. Match a database with the exact name `<SEEDS_DB_NAME>` whose parent ID equals `<NOTION_PARENT_PAGE_ID>`.
3. If found → cache the database ID. Set `first_run = false`. Continue to the loop.
4. If absent → `notion-create-database` (see schema below). Cache the new ID. Set `first_run = true`.

## Database schema (10 properties)

8 customer-facing + 2 agent-internal. All 10 are created at once via `notion-create-database`.

### Customer-facing properties (8)

| Property | Notion type | Options / config |
|---|---|---|
| Title | `title` | (no options) |
| Type | `select` | Pain quote, Objection, Story, Vocabulary, Use case |
| Format tags | `multi_select` | Blog, Case study, LinkedIn, Tweet, FAQ, Talk |
| Quote | `rich_text` | (no options) |
| Source | `rich_text` | (no options — format the value as `<customer> · <call date> · <Attio call link>`) |
| Speaker role | `select` | Founder/CEO, Exec, Manager, IC, Unknown |
| Strength | `number` | format: `number` (integer 1-5) |
| Status | `select` | Idea, Drafting, Shipped, Killed (default: Idea on create) |

### Agent-internal properties (2)

| Property | Notion type | Notes |
|---|---|---|
| source_call_id | `rich_text` | Attio call recording UUID. Dedup key. **Customer must not edit.** |
| Mined at | `date` | Set to today's date on create. |

## `notion-create-database` payload shape

```json
{
  "parent": { "page_id": "<NOTION_PARENT_PAGE_ID>" },
  "title": [{ "type": "text", "text": { "content": "<SEEDS_DB_NAME>" } }],
  "properties": {
    "Title": { "title": {} },
    "Type": {
      "select": {
        "options": [
          { "name": "Pain quote", "color": "red" },
          { "name": "Objection", "color": "orange" },
          { "name": "Story", "color": "blue" },
          { "name": "Vocabulary", "color": "purple" },
          { "name": "Use case", "color": "green" }
        ]
      }
    },
    "Format tags": {
      "multi_select": {
        "options": [
          { "name": "Blog", "color": "default" },
          { "name": "Case study", "color": "default" },
          { "name": "LinkedIn", "color": "default" },
          { "name": "Tweet", "color": "default" },
          { "name": "FAQ", "color": "default" },
          { "name": "Talk", "color": "default" }
        ]
      }
    },
    "Quote": { "rich_text": {} },
    "Source": { "rich_text": {} },
    "Speaker role": {
      "select": {
        "options": [
          { "name": "Founder/CEO", "color": "red" },
          { "name": "Exec", "color": "orange" },
          { "name": "Manager", "color": "yellow" },
          { "name": "IC", "color": "blue" },
          { "name": "Unknown", "color": "gray" }
        ]
      }
    },
    "Strength": { "number": { "format": "number" } },
    "Status": {
      "select": {
        "options": [
          { "name": "Idea", "color": "default" },
          { "name": "Drafting", "color": "yellow" },
          { "name": "Shipped", "color": "green" },
          { "name": "Killed", "color": "gray" }
        ]
      }
    },
    "source_call_id": { "rich_text": {} },
    "Mined at": { "date": {} }
  }
}
```

The Notion MCP tool name may shape the call differently; the property definitions above are the canonical mapping. Adapt to the tool's schema where needed.

## Writing a seed

For each retained seed: `notion-create-pages` into the cached database ID.

Payload shape:

```json
{
  "parent": { "database_id": "<cached_db_id>" },
  "properties": {
    "Title":          { "title":        [{ "text": { "content": "47-field CRM trap" } }] },
    "Type":           { "select":       { "name": "Pain quote" } },
    "Format tags":    { "multi_select": [{ "name": "Blog" }, { "name": "LinkedIn" }] },
    "Quote":          { "rich_text":    [{ "text": { "content": "We had 47 custom fields..." } }] },
    "Source":         { "rich_text":    [{ "text": { "content": "Acme VC · 2026-05-19 · https://app.attio.com/..." } }] },
    "Speaker role":   { "select":       { "name": "Founder/CEO" } },
    "Strength":       { "number":       5 },
    "Status":         { "select":       { "name": "Idea" } },
    "source_call_id": { "rich_text":    [{ "text": { "content": "<Attio call UUID>" } }] },
    "Mined at":       { "date":         { "start": "2026-05-22" } }
  }
}
```

`Mined at.start` is today's date in `YYYY-MM-DD`.

## Idempotence (dedup query before extracting)

For each candidate call, before extracting seeds:

```
notion-fetch
  database_id: <cached_db_id>
  filter: { property: "source_call_id", rich_text: { equals: "<call_id>" } }
  page_size: 1
```

- Any results → skip the call. Already mined.
- Zero results → proceed to transcript fetch + extraction.
- Query itself errors → skip the call, log the id, continue. Never default to re-mine on filter failure.

## First-run message

If `first_run == true` after the database creation:

1. Prepend the onboarding block to the Slack digest message (see [digest.md](digest.md#first-run-onboarding-slack-only-once)).
2. Print the Notion DB deep link to the run's final response so the customer can paste it into their bookmarks.

`first_run` is a single-run flag — never persisted, never re-triggered. The next Friday run will find the existing DB and proceed with `first_run = false`.

## Top-5 callout block

After the Slack post, refresh the "Top 5 this week — <date>" callout at the top of the database's parent page:

1. `notion-fetch` on `<NOTION_PARENT_PAGE_ID>` to read existing blocks.
2. Find any block of type `callout` whose first line starts with `Top 5 this week —`.
3. If found → `notion-update-page` to replace its content.
4. If absent → append a new callout block (icon: 📌) with the top-5 body.
