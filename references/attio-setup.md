# Attio Setup

What the customer needs in Attio before the agent can run.

## Prerequisites

1. **Attio workspace** with admin access for the person installing the skill.
2. **Attio MCP connector** added to Claude Code: https://attio.com/help/articles/4544827
3. **Call recordings enabled** for the workspace. The agent reads transcripts via `get-call-recording`; if the workspace has zero recordings indexed, the agent has nothing to mine.
4. **Recordings must include transcripts.** If recordings exist but transcripts are not generated (some Attio plans require enabling transcription), the agent will skip every call as "too short" and emit zero seeds.

The agent does NOT need any custom attributes on Attio objects. Unlike `attio-deal-focus-skill`, it never writes to Attio — read-only.

## Verifying connector access

In Claude Code, after connecting the Attio MCP:

> Run `whoami` against my Attio.

Expected: returns the workspace name, member info, and permissions. The workspace name returned here is what goes into `<YOUR_WORKSPACE_NAME>` in the schedule prompt.

> Search call recordings from the last 7 days.

Expected: returns a list of recordings with `recorded_at` timestamps. If the list is empty, the customer either has no recent calls or the recordings tool isn't enabled — fix before scheduling.

> Get one call recording's content.

Expected: returns the transcript text. If it returns metadata only with no transcript body, transcription isn't enabled for the workspace — escalate to the customer.

## Permissions checklist

The connected Attio MCP needs read permission on:

- Workspace metadata (`whoami`)
- Workspace members (`list-workspace-members`)
- Call recordings (`search-call-recordings-by-metadata`, `get-call-recording`)

If the customer's Attio plan or role restricts call recording access, the agent cannot run. Surface this in setup before installing the cron.

## What this skill never does to Attio

For clarity to customers worried about CRM mutations:

- Never writes records (no `create-record`, `update-record`, or `upsert-record`)
- Never creates tasks, notes, or comments
- Never reads emails or meetings (only call recordings)
- Never touches data outside the configured `<YOUR_WORKSPACE_NAME>`

The agent's effect on Attio is the same as a teammate clicking through call recordings to read transcripts. Read-only.
