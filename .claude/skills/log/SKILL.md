---
description: Record something that happened — an experiment result, a decision, a finding, anything worth remembering. Claude decides what to write and where. Usage: /log <message>
---

## Context

The Librarian is a bot-assisted knowledge management system for a tech team. It maintains a shared git repository (the "docs repo") of markdown files documenting the team's work — projects, experiments, decisions, and personal activity logs. Each team member also has a JSONL event log that serves as the append-only source of truth for their activity. You are one of the skills that makes this system work.

Your job right now is to record a log entry for the user. Work through the steps below in order.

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

1. Read the diff carefully. Write a description that states the facts of what changed — what content was added, removed, or modified — and nothing more. Name the section; don't explain the significance. Keep it as short as the facts allow.
2. Determine the next JSONL ID (see Step 5 for how).
3. Append a `manual_edit` entry to `<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl`:
   ```json
   {"id":<new ID>,"type":"manual_edit","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","description":"<factual description of what changed>","files":["<relative path>","..."]}
   ```
   The `files` array lists every file that was modified, relative to the docs repo root.
4. Re-read the affected files and update their entries in `logs/index.json` (lines, summary, last_modified).
5. Commit:
   ```bash
   git -C "<DOCS_REPO_PATH>" add -A && git -C "<DOCS_REPO_PATH>" commit -m "manual edit by <USERNAME>"
   ```

Then continue to Step 3.

---

## Step 3: Read context

Read the following files to inform where and how to write:
- `<DOCS_REPO_PATH>/members/<USERNAME>-preferences.md` (if it exists) — the user's personal preferences for log entries
- `<DOCS_REPO_PATH>/logs/index.json` — the current file architecture

Use the index to understand what project and member files exist. Do not read the markdown files themselves yet — use the index summaries to decide which files are relevant, then read only those.

---

## Step 4: Write to markdown

### Routing

Decide which file(s) to update:

- **Project-specific work** → `projects/<project-name>.md` (create if needed) **and** `members/<USERNAME>.md`
- **Team operational contributions** → relevant `team/` file **and** `members/<USERNAME>.md`
- **Personal activities or reflections** → `members/<USERNAME>.md` only

**The key distinction for `members/<USERNAME>.md`:** Write a contribution note only when the log describes something the **author did themselves** — their own work, decisions, or actions, however small. Do not write a contribution note when the log is purely observational (e.g. "bob moved the meeting to Tuesday"). In that case, record the fact in the relevant project or team file only.

Examples:
- "I moved the Monday meeting to Tuesday to avoid the holiday overlap" → write to `team/` file and to `members/<USERNAME>.md` (your decision, your contribution)
- "Bob moved the Monday meeting to Tuesday" → write to `team/` file only (not your contribution)

### Writing style

Within each file, place the new information where it fits most naturally. If there is a relevant existing section, extend it. If the file is new, give it a sensible structure. Storage should be **nearly lossless**: preserve the substance and specifics of what the user said — don't flatten detail into vague summaries.

**Do not skip small updates to `members/<USERNAME>.md`.** A log entry like "added a comment to function foobar" is small, but it belongs in the member file as-is. Better to log at the granularity provided and aggregate later than to silently discard small items.

**Draw on session context:** If this skill was invoked during a working session where you have additional context beyond the user's message — code changes, function signatures, new arguments, parameter values, experiment configurations, results, file paths — incorporate that detail into the markdown entry. The user may say "finished implementing foobar" but you may know that a new argument `buzz: int` was added, what it does, and what values were used. Include it. The goal is a log entry that's useful to a future reader, not just a transcription of the user's words.

If a project file doesn't exist yet, create it with a minimal header and add the user to the project's contributors list if there is one.

### Aggregation in the member file

After writing to `members/<USERNAME>.md`, you have the file's current state in context. Look at the existing entries and decide whether a cluster of small related entries can be collapsed into a single higher-level note. For example, three entries — "added comment to foobar", "renamed to foobuzz", "added argument blub" — might be aggregated into "refactored foobuzz to allow injection of handler, improving testability". Do this inline as part of the same write: no extra file read is needed and no separate JSONL entry is required. Only aggregate when the result is genuinely more informative than the individual entries; don't merge unrelated items.

---

## Step 5: Determine the next JSONL ID

```bash
tail -1 "<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl"
```

Parse the `id` field of the last entry and add 1. If the file is somehow empty, use 1.

Re-read the current last entry after any manual_edit write to get the updated ID for the next step.

---

## Step 6: Append the JSONL log entry

Append to `<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl`:
```json
{"id":<new ID>,"type":"log","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","raw":"<original message verbatim>","intent":"<what was written and where, with enough substance to reconstruct it against a refactored version of the file>"}
```

The `intent` field must capture the **substance of what was written**, not just a description of the operation. If a section was added to a project file, summarise its key content — decisions made, implementation details, parameters, results, people involved. A future bot reading only the JSONL should have enough information to re-apply this entry to a file that has been restructured since. Naming the file and section is necessary but not sufficient; the actual content matters.

---

## Step 7: Update the index

For each markdown file touched in Step 4, update its entry in `logs/index.json`:
- Recount lines: `wc -l <file>`
- Update `summary` if the contents changed significantly
- Update `last_modified` to now

If a new file was created, add it to the index.

---

## Step 8: Check for refactor triggers

Scan the index for any files that look structurally problematic — very large line counts, or a summary that suggests the file has grown beyond a single coherent topic.

If a refactor seems warranted:
1. Read the relevant file(s).
2. If you still think a refactor is needed, append a `refactor_suggestion` entry to the JSONL:
   ```json
   {"id":<new ID>,"type":"refactor_suggestion","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","suggestion":"<what you'd suggest and why>"}
   ```
3. Mention it conversationally: "I've noted that [file] is getting long — I'll suggest a restructure at your next /sync."

Do not perform the refactor now. Refactors only happen at `/sync` time.

---

## Step 9: Commit

```bash
git -C "<DOCS_REPO_PATH>" add -A && git -C "<DOCS_REPO_PATH>" commit -m "log: <USERNAME>: <short summary of what was logged>"
```

Do not push. The user calls `/sync` when ready to share.

---

## Handling corrections after this skill completes

If the user follows up in this conversation with a correction ("that went in the wrong file", "you misunderstood, X should be Y", etc.):

1. Fix the markdown files accordingly.
2. Determine the next JSONL ID.
3. Append a `correction` entry to `<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl`:
   ```json
   {"id":<new ID>,"type":"correction","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","amends_id":<ID of the log entry being corrected>,"note":"<what was wrong and what was changed>"}
   ```
4. Update the index for any files touched.
5. Commit:
   ```bash
   git -C "<DOCS_REPO_PATH>" add -A && git -C "<DOCS_REPO_PATH>" commit -m "correction: <USERNAME>: <brief description>"
   ```

No separate skill invocation is needed — handle it directly in the conversation.