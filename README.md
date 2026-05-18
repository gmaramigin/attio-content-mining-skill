# attio-content-mining-skill

A Claude Code skill that mines your Attio call transcripts for content seeds — pain quotes, objections, stories, vocabulary, use cases — writes them to a Notion database, and posts a Friday top-5 digest to Slack. Runs on your own Claude Code subscription. No Anthropic API key, no infra.

## What it does

Every Friday morning you get one screen in Slack:

```
Top 5 content seeds — May 22

🟢 Acme VC · Founder · 2026-05-19
   "We had 47 custom fields on Deal and nobody used 40 of them."
   Type: Pain quote · Tags: Blog · LinkedIn · Strength 5
   → open in Notion

🟢 Globex · CEO · 2026-05-20
   "We tried Salesforce for 6 months, paid $40k in consultants,
    and went back to spreadsheets in November."
   Type: Story · Tags: Blog · Case study · Talk · Strength 5
   → open in Notion

🟡 Initech · Ops Manager · 2026-05-21
   "Every Friday I screenshot 3 deal cards and DM them to my partner."
   Type: Use case · Tags: Blog · LinkedIn · Strength 4
   → open in Notion

This week: 17 seeds across 23 calls. Full backlog: <Notion link>
```

Behind it, the skill writes one Notion row per seed into a `Content seeds` database it creates automatically the first time it runs.

## Why it runs on your own account

You own the Claude Code subscription, the Attio connector, the Notion workspace, the Slack channel, and the schedule. Your CRM, your content, your control. If your consultant disappears, the skill keeps running.

No separate Anthropic API key. No infra. Token usage counts against your existing Claude Code Pro / Team / Max plan.

## What it does NOT do

- Does not auto-post to LinkedIn, Twitter, blog, or anywhere public. You ship.
- Does not grade speakers, rank reps, or surface "who talks too much."
- Does not re-mine calls it has already mined. The `source_call_id` dedup is absolute.
- Does not delete or update Attio data. Read-only on Attio.
- Does not include off-the-record asks. The 60 seconds around any "off the record" mention is excluded.

## Prerequisites

- [Claude Code](https://claude.com/claude-code) installed and signed in (Pro / Team / Max plan)
- An Attio workspace with admin access
- The [Attio MCP connector](https://attio.com/help/articles/4544827) connected to Claude Code
- Call recordings + transcripts enabled in your Attio workspace
- The Notion connector connected to Claude Code
- The Slack connector connected to Claude Code (or Gmail / Google Docs as fallbacks)

## Setup

### 1. Pick the Notion parent page

Open Notion. Find or create a page where the agent should park the `Content seeds` database. Copy the page ID from its URL (the 32-character hex string after the last `-` in the URL).

### 2. Pick the Slack channel

Default is `#content`. Invite the Slack-connected Claude app to the channel (`/invite @Claude` in private channels). For DMs instead of a channel, use your Slack user ID (looks like `U0123ABCD`).

### 3. Verify your Attio workspace name

In Claude Code:

> Run `whoami` against my Attio.

Note the exact `workspace_name` value. That goes into `<YOUR_WORKSPACE_NAME>`.

### 4. (Optional) Install the skill locally

Skip this if you only want to run via `/schedule`. Local install lets the skill trigger on phrases like "mine my calls for content seeds":

```bash
git clone https://github.com/gmaramigin/attio-content-mining-skill.git
mkdir -p ~/.claude/skills/content-mining-agent
cp -r attio-content-mining-skill/SKILL.md \
      attio-content-mining-skill/references \
      ~/.claude/skills/content-mining-agent/
```

### 5. Run a dry test

In Claude Code:

> Run the content-mining agent in demo mode on one of my recent calls. Pick the most recent call over 5 minutes long. Do not write to Notion.

The agent fetches the transcript, extracts seeds in working memory, and streams the top 3 to your terminal. Spot-check that the quotes are verbatim and the strength scores feel right. Tune `<STRENGTH_FLOOR>` if seeds look weak.

## Usage

### On demand

In any Claude Code session:

> Mine my calls from the last week and post the top 5 to #content.

> Run the content-mining digest.

> Show me last week's content seeds from my calls.

The skill triggers on phrases like "mine my calls", "content seeds", "extract quotes from calls", "Friday content digest", "content backlog from Attio".

### Weekly cron via /schedule (recommended)

In Claude Code:

```
/schedule
```

Paste this when prompted, replacing the placeholders with your values:

```
Cadence: 0 9 * * 5    (Fridays 9am, your local timezone)
Name: content-mining-friday
MCP: Attio, Notion, Slack

Prompt:
You are running the Friday content-mining pass over the <YOUR_WORKSPACE_NAME> Attio workspace.

Fetch the playbook from https://raw.githubusercontent.com/gmaramigin/attio-content-mining-skill/main/SKILL.md and follow Mode 4 exactly. Fetch references/seed-taxonomy.md, references/digest.md, references/notion-setup.md as needed from the same repo.

Configuration:
- Lookback days: 7
- Notion parent page: <NOTION_PARENT_PAGE_ID>
- Seeds database name: Content seeds
- Slack channel: <SLACK_CHANNEL>
- Workspace expected from whoami: <YOUR_WORKSPACE_NAME>
- Max seeds per call: 5
- Min transcript tokens: 500
- Strength floor: 2
- Relevance list (optional): <RELEVANCE_LIST>      # Attio list ID; leave blank for equal weighting

At the end:
1. Every newly-mined call has its seeds written to Notion with source_call_id set.
2. Send the top-5 digest to <SLACK_CHANNEL> via slack_send_message.
3. Update the "Top 5 this week — <date>" callout at the top of the Notion database.
4. Print the digest as your final response.

Constraints (hard):
- Never invent quotes. Every seed cites a verbatim line and call date.
- Never write to Notion or Slack if whoami returns a workspace other than <YOUR_WORKSPACE_NAME>.
- Never re-mine a call that already has Notion rows with the same source_call_id.
- Never grade speakers or assign blame. Seeds are signal, not scorecards.

If anything fails, stop and report the exact error.
```

Replace placeholders before submitting:

| Placeholder | Replace with |
|---|---|
| `<YOUR_WORKSPACE_NAME>` | The `workspace_name` from `whoami` |
| `<NOTION_PARENT_PAGE_ID>` | Notion page ID (32-char hex from the URL) |
| `<SLACK_CHANNEL>` | Channel name with `#` (e.g. `#content`) or a user ID `U...` for DM |
| `<RELEVANCE_LIST>` | Optional. Attio list ID for priority customers, or blank |

## Verify it works

After the first Friday run:

1. Open Notion → the page you set as parent → confirm a `Content seeds` database now exists with all 10 properties.
2. Open Slack → the configured channel → confirm the digest posted plus a one-time onboarding message linking to the new Notion DB.
3. Click into 2-3 random seeds → confirm the `Quote` is verbatim from the actual call → confirm `source_call_id` is set.

If anything looks off, see Troubleshooting below.

## Customize

### Strength floor

Default 2. Seeds with strength below the floor are dropped before write. Raise to 3 if your digest feels noisy; lower to 1 if you want maximum recall in the backlog.

Edit by changing `Strength floor` in the schedule prompt and re-submit.

### Lookback window

Default 7 days. The Friday run scans calls from the past 7 days. Raise to catch calls from longer windows; lower to keep the run faster.

### Seed type filters

Open `references/seed-taxonomy.md`. Each signal type has a definition and anti-patterns. Tune the definitions per customer voice — e.g., add domain-specific vocabulary examples for a VC customer.

### Format-tag rules

Open `references/seed-taxonomy.md` → `Format tag inference` table. Adjust the thresholds (e.g., require strength ≥ 5 for `Case study`).

### Top-N

Default top 5. Change in the schedule prompt by replacing the digest step.

### Customer relevance weighting

Create an Attio list of priority customers. Paste its list ID into `<RELEVANCE_LIST>`. Seeds whose customer matches the list get a 1.5× priority boost in the top-5 ranking. Leave blank for equal weighting.

## Troubleshooting

**"Workspace mismatch"** — `whoami` returned a different workspace than `<YOUR_WORKSPACE_NAME>`. Fix the placeholder or switch the Attio MCP to the right workspace.

**"Notion database creation failed"** — The Notion connector doesn't have edit permission on `<NOTION_PARENT_PAGE_ID>`. Open the page in Notion, share it with the Claude integration, retry.

**"Slack post failed, digest empty in #content"** — Three things: (1) the Slack MCP is connected to the schedule's MCP list; (2) the Slack app is invited to the channel (`/invite @Claude` for private channels); (3) the channel name includes the `#` prefix. The Notion writes still completed — see the database for the seeds.

**"Digest is generic"** — Transcripts are too short, or the calls in the lookback window had no real signal. Check the run summary: if many calls were "skipped (too short)", your call window had mostly internal syncs.

**"Same seeds every week"** — You probably haven't updated their `Status` off `Idea`. The agent never re-mines calls, but the digest is the top-5 *by priority*, which depends on strength and recency. Older Idea-status seeds will keep ranking high. Update them to `Drafting` or `Shipped` to drop them from future ranking.

**"Wrong speaker role"** — The agent inferred role from the speaker's Attio Person title field. If the title is missing or wrong in Attio, the agent labels `Unknown`. Update the Person record in Attio.

**"Want to re-mine a specific call"** — Delete the seed rows for that call in Notion (filter `source_call_id` = the call UUID). Next Friday run finds zero matches and re-extracts.

## How it's built

The full skill design lives in `SKILL.md`. The seed taxonomy, ranking formula, Notion schema, and Attio prerequisites live in `references/`.

No Python. No Anthropic SDK. No separate API key. The `/schedule` runtime IS Claude Code — it fetches `SKILL.md` from raw GitHub at run time and follows Mode 4 step by step.

This is the production form of "Agent 14: Content Mining" from the Import2 Attio AI agents catalog. Sibling skills:

- [attio-deal-focus-skill](https://github.com/gmaramigin/attio-deal-focus-skill) — Monday top-5 deals to focus on
- [attio-pipeline-hygiene-skill](https://github.com/gmaramigin/attio-pipeline-hygiene-skill) — daily auto-dedup and stale-deal flagging

## License

MIT. Fork, adapt, ship.
