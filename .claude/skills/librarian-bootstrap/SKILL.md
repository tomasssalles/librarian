---
description: Populate the docs repo from existing sources — paste text, provide a file path, type directly, or (future) provide a Confluence/Slack link. Usage: /librarian-bootstrap
---

## Context

The Librarian is a bot-assisted knowledge management system for a tech team. It maintains a shared git repository (the "docs repo") of markdown files documenting the team's work — projects, experiments, decisions, and personal activity logs. Each team member also has a JSONL event log that serves as the append-only source of truth for their activity. You are one of the skills that makes this system work.

Your job right now is to help the user populate the docs repo from existing sources — Confluence exports, Slack threads, meeting notes, files, or anything else they can provide. You process one source at a time. After each source is processed, ask if the user has more.

Work through the steps below in order for each source.

---

## Step 1: Load config

Read the config file:
```bash
cat "${XDG_CONFIG_HOME:-$HOME/.config}/librarian/config.json"
```

Extract `username` (USERNAME), `docs_repo_path` (DOCS_REPO_PATH).

---

## Step 2: Detect manual edits

Check for uncommitted changes in the docs repo:
```bash
git -C "<DOCS_REPO_PATH>" diff HEAD
```

If there are uncommitted changes:

1. Read the diff carefully and describe what changed in plain English. The description should be specific enough to replay the edit if the markdown files have been refactored by the time the user next syncs — name the file, section, and what was changed.
2. Determine the next JSONL ID (see Step 6 for how).
3. Append a `manual_edit` entry to `<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl`:
   ```json
   {"id":<new ID>,"type":"manual_edit","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","description":"<plain-English description of what changed>"}
   ```
4. Re-read the affected files and update their entries in `logs/index.json` (lines, summary, last_modified).
5. Commit:
   ```bash
   git -C "<DOCS_REPO_PATH>" add -A && git -C "<DOCS_REPO_PATH>" commit -m "manual edit by <USERNAME>"
   ```

Then continue to Step 3.

---

## Step 3: Read context

Read the following files to understand what already exists:
- `<DOCS_REPO_PATH>/members/<USERNAME>-preferences.md` (if it exists) — the user's personal preferences
- `<DOCS_REPO_PATH>/logs/index.json` — the current file architecture

Use the index to understand what project and member files exist. Do not read the markdown files themselves yet — use the index summaries to identify relevant files, then read only those before writing.

---

## Step 4: Accept the source

**Check the invocation message first.** If the user included content or a file path directly in the `/librarian-bootstrap` command (e.g. `/librarian-bootstrap Read <filepath> and extract project info` or `/librarian-bootstrap <pasted text>`), use that as the source and skip asking. Only prompt the user if no source was provided in the invocation.

Accepted forms:
- **Pasted text** — paste Confluence page content, Slack thread, meeting notes, email body, etc.
- **File path** — a local text file, PDF, or other readable path (read it with your file-reading tool)
- **Typed directly** — the user types the information in the prompt
- **Confluence/Slack link** (future) — not yet supported; if the user provides a URL, tell them you can't fetch it automatically yet and ask them to paste the content

After receiving the source, determine its type:
- `confluence_paste` — pasted content that originated in Confluence (look for Confluence-style markup, breadcrumb paths, or the user's description)
- `slack_paste` — pasted content from Slack (look for @-mentions, channel references, Slack-style formatting)
- `file` — a file path was provided
- `typed` — the user typed the content directly

Store the SOURCE_TYPE.

If the user has not provided a description of where this came from (page name, file path, channel name, etc.), ask for one now. Store as SOURCE_DESCRIPTION.

---

## Step 5: Ask for a permalink

**If SOURCE_TYPE is `file`** tell the user:

> "If this file is in a git repository, please provide a permalink (e.g. from your git host). Local files can change or be moved and we might need the information again to replay this command in case of a refactor/merge conflict."

Accept a URL or "skip"/"no". Store as PERMALINK (null if skipped).

**If SOURCE_TYPE is `confluence_paste` or `slack_paste`** (or any other URL-addressable resource) and the user has not already provided a permalink, ask:

> "Do you have a permalink for this? (e.g. the Confluence page URL, Slack message link) — it helps trace information back to its origin."

Accept "no" or a blank response. Store the permalink as PERMALINK (null if not provided).

**If SOURCE_TYPE is `typed`:** Skip this step. Set PERMALINK to null.

---

## Step 6: Determine the next JSONL ID

```bash
tail -1 "<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl"
```

Parse the `id` field of the last entry and add 1. If the file is somehow empty, use 1.

Re-read the current last entry after any `manual_edit` write to get the updated ID.

---

## Step 7: Extract and write to markdown

Read the source content carefully. Extract:
- Current project state, goals, and status
- Team members involved and their roles
- Historical decisions and the reasoning behind them
- Completed work, experiments, results
- Deprecated approaches and why they were abandoned
- Ongoing initiatives and future plans
- Any other information worth preserving

Decide which file(s) to write to based on the content:
- **Content about a specific project** → `projects/<project-name>.md` (create if it doesn't exist)
- **Content about a specific person** → `members/<username>.md` (only write to your own unless the content explicitly concerns another member and there is no project file for it)
- **Content that spans multiple projects or the whole team** → write to each relevant file
- **Content that is operational or organisational** → `team/ops.md` or similar

For each file, read it first (if it exists) so you can merge the new content with what's already there. If a file doesn't exist yet, create it with a sensible structure.

**Storage should be nearly lossless.** Preserve the substance and specifics — don't flatten detail into vague summaries. Include names, dates, model names, paths, numbers, and decisions wherever the source provides them.

**Flag uncertain or potentially outdated content** with a blockquote warning immediately after the relevant section:
```
> ⚠ Extracted from <SOURCE_DESCRIPTION> — please verify this is still current.
```

Use the flag whenever:
- The source is more than a few months old
- The content describes a current state that could easily have changed (e.g. "current model is...", "we are using...", "the team is...")
- The source has an explicit date that predates recent known work

**Handle conflicts with existing content.** Before writing, check whether the new information contradicts what is already in the docs repo. If it does:
1. Show both versions to the user explicitly
2. Ask which is correct, or whether to record both (e.g. "previous approach" vs. "current approach")
3. Never silently overwrite existing content with newer (or older) information

**Add the user to project contributor lists** if not already listed, when writing to a project file.

---

## Step 8: Append the JSONL bootstrap entry

Append to `<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl`:
```json
{"id":<new ID>,"type":"bootstrap","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","source_type":"<SOURCE_TYPE>","source":"<SOURCE_DESCRIPTION>","permalink":<PERMALINK or null>,"summary":"<for each markdown file touched: what was added or changed and the key facts written, specific enough to replay the edit against a refactored version of that file — name sections, decisions, people, dates, model names, paths, numbers>"}
```

---

## Step 9: Update the index

For each markdown file touched in Step 7, update its entry in `logs/index.json`:
- Recount lines: `wc -l <file>`
- Update `summary` if the contents changed significantly
- Update `last_modified` to now

If a new file was created, add it to the index.

---

## Step 10: Check for refactor triggers

Scan the index for any files that look structurally problematic — very large line counts, or a summary that suggests the file has grown beyond a single coherent topic.

If a refactor seems warranted:
1. Read the relevant file(s).
2. If you still think a refactor is needed, append a `refactor_suggestion` entry to the JSONL:
   ```json
   {"id":<new ID>,"type":"refactor_suggestion","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","suggestion":"<what you'd suggest and why>"}
   ```
3. Mention it conversationally: "I've noted that [file] is getting long — I'll suggest a restructure at your next /sync."

Do not perform the refactor now.

---

## Step 11: Commit

```bash
git -C "<DOCS_REPO_PATH>" add -A && git -C "<DOCS_REPO_PATH>" commit -m "bootstrap: <USERNAME>: <short summary of source and what was extracted>"
```

Do not push. The user calls `/sync` when ready to share.

---

## Step 12: Ask for more sources

After committing, ask:

> "Done. Do you have another source to add?"

If yes, return to Step 4 (skip Steps 1–3, which only need to run once per session). If no, you're finished.

---

## Handling corrections after this skill completes

If the user follows up with a correction ("that went in the wrong file", "you misunderstood, X should be Y", etc.):

1. Fix the markdown files accordingly.
2. Determine the next JSONL ID.
3. Append a `correction` entry to `<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl`:
   ```json
   {"id":<new ID>,"type":"correction","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","amends_id":<ID of the bootstrap entry being corrected>,"note":"<what was wrong and what was changed>"}
   ```
4. Update the index for any files touched.
5. Commit:
   ```bash
   git -C "<DOCS_REPO_PATH>" add -A && git -C "<DOCS_REPO_PATH>" commit -m "correction: <USERNAME>: <brief description>"
   ```