# Librarian — Design Document

A bot-first knowledge management system for tech teams, built on top of Claude Code.

---

## 1. Philosophy

**"Strict Librarian":** The bot documents things actively and explicitly, always under human supervision. No autonomous scraping or unsupervised writes. High data trust is the goal.

**"Grown-ups":** No internal access control within the docs repo beyond access to the underlying git host. Everyone on the team can write to any file. Trust-based.

**Fail-safe:** If the bot is down, the markdown files are still human-readable and human-editable. The system degrades gracefully to plain text.

**Human in control of external state:** Anything that touches the outside world (pushing to the shared repo, updating external systems) requires an explicit user action. Local state is always up to date; shared state syncs when the user chooses.

**Markdown is the source of truth.** Activity history is recorded in git commit messages — type-tag prefixes (`log:`, `correction:`, `manual_edit:`, ...) and structured trailers (`Contributors:`, `Source:`, `Refs:`, ...) make the git log a queryable event log. No separate event store.

---

## 2. Interface: Claude Code Skills

The system is built on **Claude Code skills**, not hooks.

- Skills are invoked by the user explicitly (e.g. `/log`) or by Claude contextually when it recognizes the skill is relevant to the conversation.
- Claude is "smart but reactive": it may suggest logging something based on what the user says, but it will not interrupt the user unprompted.
- Skills can run arbitrary bash commands, read/write files, and perform git operations — all the machinery needed.

### Core skills

| Skill                            | Description                                                                                                                                       |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `/log <message>`                 | Record something that happened. Local-only commit on the user branch. Claude decides what to write and where.                                     |
| `/sync`                          | Rebase the user branch onto `origin/main`, evaluate refactors, push. User-initiated, requires network.                                            |
| `/summarize <prompt>`            | Generate a summary. The prompt specifies topic, time period, purpose, and audience.                                                               |
| `/weekly`                        | Summary of the caller's contributions this week, for the internal team sync.                                                                      |
| `/team-update [<subteam>]`       | Weekly external-facing post for the whole team or a subteam. See §10.                                                                             |
| `/ingest`                        | Populate the docs repo from any existing source: paste text, provide a file path, type directly, or (in future) provide a Confluence/Slack link.  |
| `/librarian-init`                | One-time onboarding: clone docs repo, write config, set up shell alias, create the local user branch.                                             |
| `/librarian-offboard [<member>]` | Offboard the caller or a given team member: Document that a person has left the team and is no longer active in any of their previous projects. |

The set is intentionally minimal. Other "moods" — corrections, manual-edit pickups, refactors — are not separate skills; the bot recognizes them from context and tags the resulting commit accordingly (see §5). Specifically for **corrections**: the user says something like *"no, that's Postgres not MySQL"*, and the bot creates a `correction:`-tagged commit without a dedicated skill invocation.

New convenience skills can be added later if obviously useful, but they aren't first-class citizens of the design.

### Skill location and loading

The librarian skills live in a standalone repo (e.g. `path/to/librarian/`). Claude Code loads skills from non-root directories via the `--add-dir` flag. A **wrapper script** `claude-librarian` in the repo root handles this:

```bash
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
exec claude --add-dir "$SCRIPT_DIR" "$@"
```

The script self-locates at runtime — no hardcoded paths, works regardless of where the librarian repo was cloned. It is version-controlled, so any future CLI arguments added here propagate to all users on next pull.

**First-time bootstrap.** Immediately after `git clone`, the wrapper script does not yet have the executable bit. For the very first session, users start Claude Code with `claude --add-dir <librarian-repo-path>` directly. `/librarian-init` then `chmod +x`'s the wrapper and sets up the shell alias so subsequent sessions just run `claude`.

**Setup per context (confirmed):**
- **Terminal:** `alias claude='/abs/path/to/librarian/claude-librarian'` in `.bashrc` / `.zshrc`.
- **JetBrains IDEs (PyCharm, IntelliJ, etc.):** The alias in `.bashrc` is picked up automatically — no plugin configuration needed.
- **VS Code terminal:** The alias in `.bashrc` is active — running `claude` in the terminal works.
- **VS Code dedicated UI pane:** Not supported. Setting the executable path to `claude-librarian` breaks the auth flow (the extension fails to retrieve auth status after login). Leave the executable path as the default `claude`. Users on VS Code should use the terminal for librarian commands instead of the dedicated UI pane.

`/librarian-init` runs `chmod +x` on the script and appends the alias to `.bashrc` / `.zshrc` during onboarding.

**Confirmed:** `--add-dir` cannot be set persistently in `~/.claude/settings.json`.

**Future work — plugin packaging.** Distribute the Librarian as a Claude Code plugin so adopters can install it with a single command instead of clone + alias + `--add-dir`. Worth doing once the design has stabilized and the skills are well-tested.

**Verify first:** confirm that installed plugins are globally available regardless of where Claude Code is invoked. Modular's Mojo skills observed in `.claude/skills/` at a project root may have been project-scoped (not plugin-system installs) — needs confirmation. If plugins turn out to be project-scoped, the UX win is smaller for the librarian's "available everywhere" requirement and we'd still need wrappers / aliases for global availability.

### Onboarding skill

A dedicated `/librarian-init` skill (explicitly named to be self-descriptive, since it is run once and discovered rather than remembered) handles the full onboarding flow interactively. It distinguishes three cases:

**Case 1 — first user on a team (admin / pioneer):**

The docs repo is empty (only the initial commit on `main`). The skill:

1. Asks for the user's **full name** (suggested from `git config --global user.name`; user can override).
2. Asks for a **username** (suggested from the prefix of `git config --global user.email` — everything before the `@`; user can override). The username is used for filenames in `members/`, for contributor lists in commit trailers, and for the `refs/sync-backups/<username>/...` namespace and needs to be _unique_ within the team and _consistent_ across the user's devices.
3. Asks where to clone the docs repo, and clones it there.
4. Writes the config file (see §2a).
5. Runs `chmod +x` on `claude-librarian` and optionally appends the shell alias to `.bashrc` / `.zshrc`.
6. Prints setup notes for IDE integrations (JetBrains, VS Code terminal, etc.).
7. Generates initial docs-repo structure: `members/`, `projects/`, `team/`, a generated `README.md`, plus the user's own `members/<username>.md` (static profile, see §3) and `members/<username>-preferences.md` (empty).
8. Asks which sub-team(s) the user belongs to and updates `team/subteams.md`.
9. Creates the local user branch `<username>` from `main`, makes a single `onboarding:` commit on it that captures all of the above, and pushes the result to `main`.

**Case 2 — new user on an existing team:** Same setup steps; docs repo already has structure. The skill creates the user's `members/<username>.md` (static profile only), adds them to `team/subteams.md`, makes an `onboarding:` commit on the local user branch, and pushes to `main`.

**Case 3 — existing user on a new machine:** The skill detects that `members/<username>.md` already exists on `origin/main`. It configures the machine (clone, alias, config), creates the local user branch from `origin/main`, and skips personal-file bootstrap. Idempotent: re-running on the same machine is a no-op or refresh.

Rationale for email-derived usernames: professional, familiar (people already know each other by these prefixes in most companies), and unique by construction. Edge cases (email unset, unusual format) drop into the prompt-with-explanation path.

The full name is stored in `members/<username>.md` and listed alongside the username in `team/subteams.md` so the bot can resolve mentions like *"discussed product strategy with Bob"* → look up `Robert Doe` → add `robert.doe` to the `Contributors:` trailer.

Project membership is handled lazily: the first time someone logs something about a project, Claude adds them to that project file if they are not already listed. Requiring a full project list during onboarding would be friction with little benefit.

**Future work — generated README:** Use a template with placeholders (stored here in the librarian repo), either for strict substitution or at least as inspiration for the bot when onboarding the first team-member (if a standard default or empty README is found in the docs repo). This will result in more consistent READMEs and less risk of the bot making a mistake at this point.

### Offboarding skill

`/librarian-offboard [<member>]` documents that a person has left the team and is no longer active in any of their previous projects. Run without an argument, it offboards the caller; with `<member>`, it offboards the named user (useful when someone departs without running it themselves).

The skill:

1. Marks the member as inactive in `members/<username>.md` — the file is preserved as a historical profile, never deleted.
2. Removes them from the active rosters in `team/subteams.md` (or moves them to an "alumni" section if present).
3. Updates `projects/*.md` files where the member is currently listed among active contributors, marking them as past contributors instead.
4. Leaves the preferences file in place as a historical record.
5. Creates a single `offboarding:` commit on the local user branch capturing all of the above.

Past activity is never erased. Queries for what the departed member did continue to work — `Contributors:` trailers and git `--author` records survive offboarding intact.

When the departing user runs `/librarian-offboard` on themselves, the resulting commit gets pushed to `main` via the usual `/sync` flow. The skill ends with an explicit reminder to `/sync` so the offboarding actually lands on `main` before the user steps away.

### Config file (§2a)

Written by `/librarian-init`, read by all skills at startup.

**Location:**
- **Linux / macOS:** `$XDG_CONFIG_HOME/librarian/config.json`, falling back to `~/.config/librarian/config.json`
- **Windows (native, future):** `%APPDATA%\librarian\config.json`

**Contents:**
```json
{
  "username": "alice.doe",
  "docs_repo_path": "/abs/path/to/docs-repo",
  "summary_output_dir": "/tmp",
  "sync_reminder_threshold": 20
}
```

- `summary_output_dir` defaults to `/tmp`. Users who want to retain a history of generated summaries can point it to a permanent directory.
- `sync_reminder_threshold` is the number of unsynced commits that triggers a non-intrusive reminder at the end of `/log` (see §4). Defaults to 20; per-machine by construction — each machine reads its own config; multi-machine consistency is explicitly out of scope.

---

## 3. Docs Repo

A **separate git repository** from the librarian skills repo, hosted on whatever git host the team already uses (GitHub, GitLab, Bitbucket, internal git server). Access is controlled at the host level.

### Branch strategy

`main` is the only shared branch. No feature branches, no reverts. The docs repo is effectively append-only in spirit: even failed experiments are logged. Work was done; it should be remembered.

Each user has a **local-only** branch named `<username>` on each of their machines. No `origin/<username>` ref ever exists. `/log` commits to the local user branch without any network operation; `/sync` rebases it onto `origin/main` and pushes the result to `main`. Each machine syncs independently. See §4.

A merge conflict surfacing during `/sync` most likely signals a real coordination issue between team members rather than a git problem. The replay strategy (§6) is the bot's tool for resolving such cases.

### File structure

Three scopes, with mostly disjoint writers — the main mechanism for keeping conflicts rare:

```
docs-repo/
├── .librarian/          # Bot-managed state
│   └── index.json       # See §9
├── members/             # Personal files — one or more per team member
│   ├── alice.md
│   ├── alice-preferences.md
│   ├── bob.md
│   ├── bob-preferences.md
│   └── ...
├── projects/            # Project files — one or more per project
│   ├── payments-v2.md
│   └── ...
└── team/                # Team-level files — operational/organizational
    ├── subteams.md      # Sub-team membership (read by the /team-update skill)
    ├── ops.md
    └── ...
```

The files shown are illustrative. Claude determines the actual file structure and evolves it over time as complexity grows (e.g. a single `payments-v2.md` may later become `payments-v2-current.md`, `payments-v2-history.md`, etc. — see §8). The three-scope hierarchy is fixed; the files and subdirectories within each scope are not.

Claude decides which files to write to based on the content of a `/log` message. It will not write a user's log to another user's personal file, or to a project file for a project they are not part of.

### Personal files

**Static profile**, not an activity log. Each member's `members/<username>.md` holds:

- Full name (used by the bot to resolve mentions in `/log` messages and add the right username to the `Contributors:` trailer)
- Current and past projects, owned documentation pages, areas of responsibility
- Ongoing initiatives
- Sub-team(s) and role(s)

Activity contributions are **not** appended here. They are reconstructed on demand from the git log (see §5 and §11). Consequently, personal files stay short, are truly human-readable and -editable, and rarely require refactoring.

`/log` only touches `members/<username>.md` for genuine profile updates (e.g. *"I'm now responsible for project X"*).

### Personal preferences

Each team member can have a `members/<username>-preferences.md` file that instructs Claude on their personal preferences for librarian behavior. Examples:

- What to include or exclude from summaries (e.g. "include meetings, training courses, and PTO" vs. "project contributions only")
- Preferred level of detail in log entries
- Preferred tone or format for specific output types (weekly sync, performance review, etc.)

Claude reads this file at the start of any skill where it is relevant (especially `/summarize` and `/log`). If no preferences file exists, Claude uses sensible defaults.

Preferences are written and maintained by the user. Claude may suggest additions after observing repeated corrections. Preferences files are committed and synced like any other file in the docs repo.

---

## 4. Git Operations

### `/log`

`/log` performs **no git network operations**. It is intentionally lightweight and works regardless of whether the docs repo's git host is reachable.

1. Detect any uncommitted changes in the working tree (manual edits — see §7) and commit them first as a `manual_edit:` commit.
2. Edit the relevant files.
3. `git add` and `git commit` on the local user branch, with a properly type-tagged message and trailers (see §5).
4. If `git rev-list --count origin/main..HEAD` ≥ `sync_reminder_threshold`, print a short reminder:
   > *"You have N unsynced changes in your team's knowledge repository. Remember to /sync frequently!"*

Reasons for keeping `/log` and the user-branch local-only:

- **Git-host independence.** In some companies, pushing to and pulling from the docs repo requires not only an internet connection but additional authentication (e.g. a VPN), which can be annoying for a command used very frequently.
- **Behavioral incentive.** Local-only unsynced work creates natural urgency to `/sync` to make changes permanent and shareable. A networked user branch would reduce that urgency by making unsynced work feel "safe enough."
- **Latency.** Keeps `/log` light and effortless.

Consequence: `origin/<user-branch>` never exists. Each machine has its own local user branch, syncing independently to `main`.

### `/sync`

`/sync` is the only network-touching operation. Procedure:

1. `git fetch origin main`.
2. Establish a safety ref:
   1. `git update-ref refs/sync-backups/<username>/<timestamp> HEAD` — local ref, instant, no network. Enables `--abort` even offline.
   2. `git push origin refs/sync-backups/<username>/<timestamp>:refs/sync-backups/<username>/<timestamp>` — pushed for cross-machine / disaster recovery. If this push fails (network), abort the `/sync` entirely (we can't push to `main` either).
3. `git rebase origin/main`.
   - Clean → step 4.
   - Conflict → `git rebase --abort`, enter LLM-assisted replay mode (§6).
4. **Refactor evaluation.** The bot evaluates accumulated `refactor_suggestion:` commits on the user-branch plus other signals (file size, fragmentation). If anything warrants action, it makes one or more `refactor:` commits on top of the user-branch tip. See §8.
5. `git push origin HEAD:main`. If rejected (someone else pushed mid-sync), re-fetch and retry from step 3.

**Recovering a pre-sync state from another machine:**
```
git fetch origin 'refs/sync-backups/*:refs/sync-backups/*'
git checkout refs/sync-backups/<username>/<timestamp>
```

Safety refs are kept **indefinitely** — trivial storage cost; full audit trail.

`/sync` displays a clear error message on failure (e.g. network unavailable) and takes no action. The user calls it again when ready.

### Sync frequency

Frequent `/sync` is **encouraged via documentation** — the librarian repo's README and the generated docs-repo README both nudge users to *"sync often, especially before switching machines or stepping away."* Unsynced work lives only on this machine.

The threshold-based reminder at the end of `/log` (default 20 unsynced commits) provides a soft nudge. Users who want to be more cautious can lower their threshold; users on prolonged offline stretches can raise it.

A frequent `/sync` also keeps the bot's view of the docs up to date — the user branch is the source of truth for all bot reads (§5), so the answers to questions improve as the user pulls in others' recent work.

Rationale for count-only over time-based: a "1 week since last sync" signal would have value (`main` may have changed significantly, increasing replay-conflict risk), but the available local signals are imperfect proxies for that risk and adding bookkeeping refs to make them precise isn't worth it. Documentation-based encouragement plus a count-based reminder is good enough.

---

## 5. Commits as the Event Log

Activity history lives in git commit messages, not in a separate event store. Type-tag prefixes and structured trailers make the git log a queryable event log.

### Type tags (subject prefixes)

| Tag | Used for                                                                                                 |
|---|----------------------------------------------------------------------------------------------------------|
| `log:` | General activity log (the default — `/log` produces these)                                               |
| `correction:` | Correcting a previous claim (recognized conversationally; no dedicated skill)                            |
| `manual_edit:` | Recording a user's direct edit to the docs repo (auto-detected, see §7)                                  |
| `refactor:` | Bot reorganizing file structure or content; produced at `/sync` time only (see §8)                       |
| `refactor_suggestion:` | Bot's empty-diff record of a refactor opportunity, accumulated on the user-branch between syncs (see §8) |
| `ingest:` | `/ingest` skill output (see §13)                                                                         |
| `onboarding:` | New team member added (typically by `/librarian-init`)                                                   |
| `offboarding:` | Team member departure (typically by `/librarian-offboard`)                                                |

### Trailers

Trailers go in a final block separated by a blank line from the body. Use the standard `Key: value` format so `git log --pretty='%(trailers)'` parses them cleanly.

| Trailer | Meaning |
|---|---|
| `Contributors:` | Comma-separated usernames of everyone who contributed to the change. Typically includes the git author plus anyone else, but may *exclude* the git author when they were merely recording someone else's work (e.g. `/log Bob did this and that`). This trailer is the **canonical attribution**: queries for "what has Bob done?" should match against `Contributors:`, not against the git `--author` field. |
| `Source:` | Provenance pointer for ingested content (URL, file path, repo+hash). May be repeated. Caveat: non-permalink sources are volatile (§12). |
| `Refs:` | References to tickets, MRs, related commits, release tags, refactor-suggestion commit hashes, etc. May be repeated. |
| `Replay-noop:` | Bot-managed; set on `--allow-empty` commits produced by `/sync` replay when `main` has fully absorbed the original commit's intent. Value is a brief reason. |

### Body conventions

- Capture intent / motivation, not a summary of the diff (the diff is already in git).
- Free prose under the subject line; trailers go in a final block separated by a blank line.
- Additional structured-but-low-volume metadata (e.g. for `ingest:` commits, the local file's commit hash + remote URL) lives in the body as free prose. Promote to dedicated trailers later only if structured filtering becomes necessary.

### Tolerance for manually-written commits

The docs repo is intentionally human-readable and -editable. Users may commit directly without going through the bot's skills. Such commits may have no type-tag prefix, no trailers, and free-form file selection. Bot queries degrade gracefully: type-tag-prefix queries miss them (acceptable; they're a minority); author / path / text-grep queries still find them.

### Bot reads from the user branch

The user branch is the source of truth for **everything** the bot reads: answering questions, `/summarize`, context-aware logging, refactor decisions. Reasons:

- The user-branch is what the user sees if they open the docs repo directly. The docs are intentionally human-readable and -editable, so the user's "view of the world" is the user-branch.
- Returning a different answer (from `main`) than what the user can see in their files would be confusing.
- If the user gets an outdated answer because they haven't synced in a while, that's their responsibility — and is another reason to sync frequently.

### Querying the event log

Activity reconstruction uses `git log` invocations on the local user-branch. Representative queries — not exhaustive (the librarian stays flexible), but enough to confirm the trailer surface is sufficient:

**User-facing queries (typically via `/summarize`):**

- **A.** What did Alice do in the past week? (Everything — code contributions, experiments, presentations, meetings, discussions, doc updates, PTO, sick days, training. Logged by Alice or by someone else mentioning Alice.)
- **B.** What did Alice do in the past week worth sharing in a weekly sync? (Like A, but skip team-irrelevant items like PTO, 1-on-1s, tiny doc updates.)
- **C.** What major project / team-org / professional-growth milestones did Alice achieve in the past quarter / semester / year? (Not just filtering A by importance — also aggregating sequences of small steps that culminate in something significant.)
- **D.** Same as B/C for a sub-team or the entire team.
- **E.** What has happened in project X in the past week? (Milestones, small improvements, bugs, member changes, incidents, new docs.)
- **F.** Same as E for a quarter / semester / year (zooming out, possibly aggregating).
- **G.** Same as E/F as a release changelog: everything important since the previous release.
- **H.** Combinations: "what did Bob do in the past year working with me?", "my contributions to project X from beginning to end."

**Bot-internal queries:**

- **I. Pre-log context.** Before committing, check recent commits touching the same files to avoid duplicates / surface contradictions. `git log --since=... -- <pathspec>`.
- **J. Source dedup for `/ingest`.** Has this URL/file been ingested before? `git log --grep '^Source: <url>'`. **Caveat:** non-permalink external sources are volatile — the URL's content may have changed since last ingest, so "already ingested by URL" doesn't mean "no work needed." Treat dedup as a hint, not a hard skip: for non-permalink sources, surface that a previous ingest exists and let the user decide whether to re-ingest.
- **K. Correction learning.** Recent `correction:` commits in a project/topic. `git log --grep '^correction:' -- <pathspec>`.
- **L. Contributor suggestion.** Active people on a project, for trailer suggestions. `git log --pretty='%an %(trailers:key=Contributors)' -- projects/X.md`, then aggregate.
- **M. Refactor / hygiene candidates.** Files with many small commits in a window — feeds into the compactification future-work below.
- **N. Replay-time absorption check.** During LLM-assisted replay, find commits with overlapping intent (similar `Source:`, similar pathspec, similar text) to detect "already absorbed" cases.

Every query maps cleanly to `git log` with combinations of `--author`, `--since`/`--until`, `--grep`, `--pretty='%(trailers)'`, pathspec filters, plus content reading and LLM synthesis. No structural gap; no additional trailer keys required for these patterns.

**Not explicitly marked:** "milestone" / "important." The bot judges importance from commit bodies + diffs at synthesis time. A `Milestone:` trailer could be added later if users want explicit control over quarterly summaries, but it's not blocking.

**Future work — correction-learning mechanism.** Query K identifies past corrections, but how those corrections should bias future bot behavior (in-context retrieval at `/log` time, periodic distillation into a "lessons learned" file the bot reads, explicit user opt-in, etc.) is undefined. Decide after we have real correction data to look at.

**Future work — compactification of small contributions.** If `/summarize` gets overwhelmed by long sequences of tiny commits over long periods (e.g. 200 small edits on a project file across two months), add a mechanism to aggregate them into more meaningful chunks. Could be a periodic LLM pre-pass that produces summaries the bot reads as context, a squash-style operation gated by the user, or something else. Decide if and when this becomes a real problem in practice.

---

## 6. Replay on Conflict

When `/sync`'s `git rebase origin/main` hits a conflict, the rebase is aborted and the bot enters **LLM-assisted replay** mode.

For each unsynced commit, in original order:

- **Inputs:** the original commit's message (including trailers), author, and diff; the current state of `origin/main` plus cumulative replay state.
- **Goal:** achieve the commit's *intent* against current state — synthesize whatever change is needed now, not reapply the old diff verbatim. Partial absorption is handled implicitly (only touch what still differs).
- **Always preserve the sequence.** Even if `main` has fully absorbed the commit's intent, still create an `--allow-empty` commit. Keep the original message subject (including its type-tag prefix) intact, and add a `Replay-noop: <brief reason>` trailer (e.g. `Replay-noop: main already absorbed this change`). The original type-tag prefix stays so queries like `git log --grep '^log:'` keep matching.
- **No splitting, merging, or reordering.** All synthesized changes for one original commit go into one new commit. Order matches the original.
- **Author/committer:** on `/sync`, the replayer is the original author, so author == committer (no special handling needed).

**Refactor commits in `origin/main`** that the user-branch hadn't seen yet are read by the bot as context to:

- Translate old paths to new paths when applying user-branch commits whose intent targeted the pre-refactor structure.
- Re-evaluate pending `refactor_suggestion:` commits on the user-branch: main already addressed → `Replay-noop:`. Partially addressed → replay a reduced suggestion. Orthogonal → keep as-is.

### When the bot can't proceed

If replay of a commit can't be done confidently, the bot prompts the user for interactive help (clarification questions). The user can abort at any point during interactive help.

**Abort:** `git reset --hard refs/sync-backups/<username>/<timestamp>` on the local user branch. `main` is untouched (nothing was pushed). The safety ref stays as an audit record. The next `/sync` starts fresh.

Every `/sync` ends in exactly one of:

1. Native rebase succeeds → sync succeeds.
2. Bot replays all unsynced commits without user help → sync succeeds.
3. User helps interactively to completion → sync succeeds.
4. User picks abort (immediately or partway through interactive help) → reset to safety ref, fresh start next time.

No mid-rebase limbo: native rebase is `--abort`-ed before replay starts, and replay-mode aborts always reset to the safety ref.

**Future work — round-trip optimization:** if the user-branch made A→B→C and `main` is already at C, ideally the bot would skip the round-trip. The simple per-commit replay produces correct (if verbose) results: both A→B and B→C become `Replay-noop:` commits. Optimize later if it matters in practice.

**Future work — always-replay:** instead of rebase-first, replay every commit on every `/sync`. Motivation: rebase auto-succeeds on text-non-overlapping changes that are semantically conflicting (e.g. the same fact documented by two users in different files, or non-overlapping but logically contradicting edits). Replay-by-bot can catch and resolve these. Cost: LLM calls per commit per sync — slower and more expensive. Ship rebase-first; observe whether semantic conflicts actually happen; escalate if needed.

---

## 7. Manual Edits

Manual edits are part of the intended use. Logging information via bot-skills is preferred because the resulting commits are guaranteed to follow the librarian protocols/format and make future refactors, replays and queries more accurate. But the mechanisms used here are robust enough to deal with manual edits, commits and even syncs (hopefully).

Because `/log` commits after every write, any uncommitted changes at the start of the next `/log` or `/sync` are by definition manual edits. Claude detects them via `git diff HEAD`, summarizes them in a commit message, commits them with the `manual_edit:` type-tag prefix, and then proceeds with the actual command.

This guarantees manual edits land on the user branch before any subsequent operation observes them. They flow through `/sync` like any other commit and are queryable with `git log --grep '^manual_edit:'`.

Manual edits are not a corrective signal in themselves — they may simply be the user fixing a typo. The bot treats them as routine. The `correction:` tag is reserved for explicit corrections to bot-produced content, recognized from conversational signals like *"no, that's wrong"*.

---

## 8. Refactoring

Refactors **only happen at `/sync` time**. The bot decides; no user confirmation is required.

### Between syncs

When the bot notices a refactor opportunity during `/log` (file is getting long, fragmentation, etc.), it commits a `refactor_suggestion:` entry on the user-branch — **empty diff**; subject + body describe the opportunity. Suggestions accumulate harmlessly.

A user-facing reminder may surface when suggestions are pending — black-box-flavored, no git-plumbing language:

> *"The librarian has noticed an opportunity to reorganize. Run `/sync` when convenient."*

The reminder doubles as a sync nudge. The principle: hide the implementation (commits / branches / pushes) from routine messaging.

### At `/sync` time

After rebase/replay but before push (step 4 of §4's `/sync` procedure), the bot:

1. Reads accumulated `refactor_suggestion:` commits on the user-branch.
2. Combines them with file-size / fragmentation signals.
3. Decides whether and how to refactor.
4. If warranted, makes one or more `refactor:` commits on top of the user-branch tip.
5. The whole thing gets pushed to `main` in step 5.

The final `/sync` message briefly states what was done.

### Refactor commit format

The diff alone is insufficient — the bot must capture intent in the body so future replays can reason confidently about what's preserved, consolidated, or dropped:

```
refactor: split projects/foo.md into architecture.md and timeline.md

projects/foo.md grew past N lines; split by topic:
- Architecture → projects/foo/architecture.md
- Timeline / milestones → projects/foo/timeline.md
- Open questions stayed in projects/foo.md

Refs: <suggestion-commit-1> <suggestion-commit-2>
```

`Refs:` ties back to any `refactor_suggestion:` commits being addressed.

### Replay treatment

Refactor commits are not replayed outbound — they only live on `main`. The replay-time handling of refactor commits the user-branch hadn't seen yet is described in §6.

When deciding how to restructure files, the bot keeps the summary use case in mind (§11): archiving outdated historical content into clearly named files (e.g. `<project>-history.md`) lets current-state summaries skip them without reading everything.

---

## 9. File Index

The bot maintains a lightweight index at `.librarian/index.json` to support cheap decisions during `/log`, `/sync`, and `/summarize` without reading every file. The leading dot signals "bot-managed state, not human-authored docs"; the directory also leaves room for any future bot-state files.

The index is committed in the same commits as the file changes it describes — there are no separate index-only commits.

### Contents

A JSON object keyed by repo-relative file path. Example:

```json
{
  "projects/payments-v2.md": {
    "description": "Current state of project payments-v2 — architecture, ownership, recent decisions, open questions. Audience: team members working on or near the project. Granularity: medium — enough to brief a new contributor without going into implementation detail.",
    "size": 184
  },
  "projects/payments-v2-history.md": {
    "description": "Archived narrative of project payments-v2 — completed phases, deprecated approaches, retrospectives. Audience: archival reference and onboarding context. Granularity: timeline, not actively edited.",
    "size": 421
  },
  "members/alice.md": {
    "description": "Static profile for Alice Doe — current projects, owned documentation, areas of responsibility, sub-team membership. Audience: bot (mention resolution) and teammates curious about who owns what.",
    "size": 22
  },
  "team/ops.md": {
    "description": "Team operations reference — meeting cadence, on-call rotations, shared tooling, escalation paths. Audience: whole team, especially newer members. Granularity: practical/operational, expected to stay brief.",
    "size": 47
  }
}
```

### Description field

Deliberately richer than a one-line topic summary. A good description packs **topic + scope + audience + granularity** into one short string so the bot can use a single index entry for several distinct decisions without re-reading the file:

- **Topic** — what the file is about.
- **Scope** — single project, whole team, personal profile, archival, etc.
- **Audience** — who reads this, and with what level of interest.
- **Granularity** — overview vs. full detail, narrative vs. terse reference, actively edited vs. frozen.

These dimensions are expressed in free prose; there are no required keywords. The bot rewrites the description whenever it substantively touches the file or refactors it. A description that has drifted from the file's actual content is itself a signal — it tells the bot that scope or granularity may have shifted, which is a refactor cue.

### Size field

Line count, used as a cheap bloat signal. Authoritative on-disk size can always be re-derived with `wc -l`; the cached value is for batch comparison across files without reading any of them.

Last-modified timestamp is not stored — `git log -1 --format=%ct -- <path>` is authoritative and free.

### Updates

The index is refreshed within the same commit as the file changes it describes:

- `/log`, `/ingest`, `manual_edit:` pickup → entries for touched files updated.
- `/librarian-init` → entries created for every file generated during onboarding.
- `/librarian-offboard` → entries updated for files touched (typically the offboarded member's profile and any project files they appeared in).
- `refactor:` commits at `/sync` time → entries rewritten for renamed / split / merged files.

If a manual hand-edit changes only the file body without updating the index, the next `manual_edit:` pickup re-derives the index entry as part of the same commit. The index file itself is excluded from the index (no self-entry).

### Uses

- **At `/log` time** — quick scan to decide whether to write a `refactor_suggestion:` commit: files whose `size` is large relative to what their `description` implies, or whose scope has drifted from the description, are refactor candidates.
- **At `/sync` time** — input to the refactor evaluation (see §8) alongside accumulated `refactor_suggestion:` commits.
- **For `/summarize` and `/team-update` (see §11)** — narrow the candidate file set before reading bodies. Topic + scope filter for relevance; granularity hints at how deeply to read.
- **For mention resolution and contributor suggestion** — the bot can shortlist which `members/` and `projects/` entries to consult without reading them all.

---

## 10. Media

**Current workflow:** Manual. Store files in whatever shared drive the team already uses (e.g. Google Drive, OneDrive, Dropbox) and paste links into the markdown.

**Future:** Potential drive MCP integration — drag a file onto the terminal, Claude uploads it to the shared drive and inserts the reference. Avoids bloating the git repo with binary files that every team member would have to store locally. Other similar integrations are also interesting.

---

## 11. Summary Output

Every skill that produces a summary (including `/summarize`, `/weekly`, and any future summary-like skills) follows this output pattern:

1. Print the summary inline in the chat (markdown formatted).
2. Write the same content to a uniquely named temp file, e.g. `/tmp/librarian-1746345678.md`.
3. Attempt to copy the file contents to the system clipboard using the platform-appropriate command:
   - **macOS:** `pbcopy < file` (always available).
   - **Linux:** `xclip -selection clipboard < file`, falling back to `xsel --clipboard --input < file`.
   - **Windows/WSL:** `clip.exe < file`.
4. Report the outcome at the end of the response:
   - If clipboard copy succeeded: `Copied to clipboard. Written to: /tmp/librarian-....md`
   - If no clipboard tool was found: `Could not copy to clipboard (<reason>). Written to: /tmp/librarian-....md`

This allows the user to paste directly from the clipboard into Confluence, Slack, etc., while also having the file available as a fallback (e.g. to open in an editor for further editing before pasting).

The output directory defaults to `/tmp`. It can be overridden via `summary_output_dir` in the config file (useful if the user wants to retain a history of generated summaries).

### `/summarize` behavior

The `/summarize` skill takes a natural-language prompt that should specify:

- **Topic:** "my contributions", "project payments-v2 progress", etc.
- **Time period:** "past week", "since v3.2", etc.
- **Purpose and audience:** "for the team weekly sync", "for my performance review", etc.
- **Confidentiality level** (if relevant): shapes what to include or omit.

Claude reads the personal preferences file (§3) to further shape the output — e.g. whether to include meetings, training, PTO, and administrative work alongside project contributions.

**Efficiency:** Claude uses `git log` with appropriate filters (see §5's representative queries) to identify relevant commits, then reads only the markdown files those commits affected. Person-centric summaries filter via the `Contributors:` trailer (canonical attribution) augmented with `--author`. Project-centric summaries filter by pathspec on `projects/<project>/**`. Time scoping is `--since` / `--until`.

**Iteration:** Summaries are refined interactively. The user follows up with corrections ("drop the meeting items, focus more on the model results"), and Claude regenerates.

**Dedicated skills:** Frequently requested summaries have thin wrapper skills that encode the defaults. For example, `/weekly` wraps `/summarize` with topic="my contributions", interval="past week", audience="team-internal weekly sync". These reduce the prompt to zero for common cases.

### `/team-update [<subteam>]` skill

Generates a weekly post for the broader org, covering the past week's work across the whole team or the provided subteam.

**Membership:** Reads `team/subteams.md` to get its member list, then queries `git log` for each member's contributions over the past week (using the `Contributors:` trailer plus `--author`).

**Partial adoption:** If not all team members have been onboarded and are consistently using the librarian, the skill generates what it can from members with commit activity. This makes the output immediately usable and reduces the effort of writing the final team-update post/document.

**Tone:** Audience is the broader org, not just the team — so higher-level, less jargon-heavy than `/weekly`.

---

## 12. External Output (Confluence, Slack, JIRA)

No external integrations at the moment. The workflow is:

1. Use `/summarize` (or a dedicated wrapper skill) with a prompt that specifies purpose, audience, and confidentiality.
2. Refine iteratively in the chat if needed.
3. Copy the output from the temp file (see §11) and paste into Confluence, Slack, JIRA, or wherever.

It is the user's responsibility to review the output before pasting. Claude does not push to any external system without explicit user action.

→ See below for intended future integrations.

---

## 13. Ingest

Teams adopting the librarian typically have large amounts of fragmented, partially outdated documentation spread across Confluence, Slack, and other sources. Rather than starting from scratch, `/ingest` uses this existing material to populate the docs repo immediately.

### Input types

The skill accepts any input Claude can read or understand:

- **Pasted text:** Confluence page export, Slack thread, meeting notes, email, etc.
- **File path:** A local text file, PDF, code directory, or any other readable path.
- **Typed directly:** The user types the information in the prompt.
- **Future:** Confluence link, Slack link (once integrations are available — no manual export needed).

### Workflow

The user provides sources one at a time. After each source, the bot:

1. Extracts what it can — current project state, team members, historical decisions, future ideas.
2. Updates the relevant markdown files immediately (does not wait for all sources).
3. Creates **one `ingest:` commit per source** on the local user branch, capturing provenance in a `Source:` trailer (and any source-specific metadata in the body).
4. Flags anything uncertain or potentially outdated directly in the markdown (e.g. `> ⚠ Extracted from Confluence Nov 2025 — please verify`).

This incremental approach means the docs repo becomes useful after the very first source, and improves with each addition.

`/ingest` commits behave like `/log` commits — local-only, synced later.

### Source trailer

- **Pasted/typed content, no URL:** no `Source:` trailer.
- **Pasted with a URL mentioned by the user:** URL goes into `Source:` as-is — the bot does not second-guess whether it's a permalink.
- **Future `/ingest <URL>`** (after integrations land): same flow — URL into `Source:`.

The bot does not prompt for permalinks. `/ingest` stays quick and quiet.

### Local files

For each local file ingested:

- Always capture the absolute file path in the `Source:` trailer.
- If the file is inside a git repo (`git rev-parse --is-inside-work-tree` from the file's directory), also capture the HEAD hash (`git rev-parse HEAD`) and the remote URL (`git remote get-url origin` if one exists). Both are local operations, no network.
- Record hash + remote URL in the **commit body** as free prose, not as additional trailers — this avoids provider-specific URL construction (GitHub vs. GitLab vs. internal) and keeps the trailer surface minimal. Promote to dedicated trailers later if a real structured-filtering need emerges.
- Volatility caveats (squash merges, branch deletion, force-pushes can render the hash dangling) are accepted silently — the captured content (the diff in the `ingest:` commit) is the truth; the hash is a hint.

### Handling conflicts

When two sources contradict each other, the bot flags the conflict rather than silently picking one. The user confirms the current truth, and the markdown reflects it clearly.

### Permalink awareness (informational)

Different source systems have different permalink properties:

- **Permalinks by default:** Slack messages, Zoom transcripts, Jira tickets / ticket-comments. Trust the URL the user gives.
- **Volatile:** Confluence pages, in-repo file URLs at `blob/main/...`. A versioned permalink would be nicer but requires integration to construct.

**Future work — permalink upgrade via integrations.** Once Confluence (and analogous) integrations exist, the bot can upgrade a plain page URL to a versioned permalink: parse the page ID from the URL, call the API for the current version, construct the versioned URL (Confluence Cloud uses `?pageVersion=N`; exact format depends on flavor). Result replaces the original URL in `Source:`. Same idea applies to in-repo file URLs (upgrade `blob/main/path` to `blob/<hash>/path`) and any other system with versioned content.

---

## 14. Nice-to-have Integrations

- **Confluence** (read/update/create project documentation, generate weekly sync summaries and more)
- **Jira** (read/create tickets, add assignees, change ticket status, add comments with progress notes, experiment results and more)
- **Slack** (extract knowledge from discussion threads, post team-internal project updates, post weekly team-updates for other teams to see and more)
- **Drive** (read/upload PDFs, PNGs, docs, sheets with experiment results/analysis, read/upload slides for presentations and more)
- **Git host APIs** (GitHub / GitLab / Bitbucket: access knowledge from code/doc files via versioned permalinks, without relying on the stability of local versions, reduce verbosity in the docs repo by using permalinks as additional sources of truth and more)
- **Zoom** (extract knowledge from AI meeting summaries/transcripts)

---

## 15. Development Notes

**TODO — permissions and verbosity.** Skills currently prompt for permission on every operation and narrate each step. Target behavior:

1. Permissions scoped specifically to reading/writing the docs repo (e.g. `path/to/<docs-repo>`), not broad project-level grants.
2. Skills work silently and print only a single summary message at the end (e.g. *"Logged: training finished, new checkpoint at path/to/model"*).
3. The one required interaction is approving diffs to markdown files — bot-managed bookkeeping commits (manual-edit pickups, refactor-suggestion records) should be auto-approved.

Requires changes to both `settings.json` (permissions) and skill instructions (verbosity). Open question: how can the permission changes in `settings.json` be easily adopted by other team members? Could part of `/librarian-init` be a suggestion to add certain permissions?

**TODO — build-time skill composition.** Hand-written SKILL.md files would duplicate instruction fragments across skills (manual-edit detection, type-tag conventions, docs-repo path lookup, etc.). Proposed structure:

```
librarian/
├── skill-sources/         # one template per skill
│   ├── log.md.tmpl
│   └── ...
├── snippets/              # reusable instruction fragments
│   ├── docs-repo-path-lookup.md
│   ├── manual-edit-detection.md
│   ├── type-tags.md
│   └── ...
├── build_skills.py        # plain placeholder substitution
└── .claude/skills/        # generated, also committed
    ├── log/SKILL.md
    └── ...
```

`build_skills.py` walks templates, expands `{{ snippet-name }}` placeholders with snippet contents, writes `.claude/skills/<name>/SKILL.md`. Plain text substitution, no template engine — ~30 lines of Python.

Two policy decisions:

- **Commit both sources and outputs.** Adopters use the librarian without running a build. A pre-commit hook (or CI check) runs the build and fails if the generated tree is dirty afterwards — keeps source and output honest without trust.
- **Discipline on snippet granularity.** Extract a snippet only when it's used by ≥ 2 skills *and* is stable enough to substitute verbatim. Inline otherwise. A snippets directory that grows faster than the skill catalog is a smell.

Per-skill leanness as a side benefit: each generated SKILL.md contains only what that skill needs, rather than every skill having to load a fat shared handbook at runtime.

**TODO — free-form Q&A about team knowledge.** The README's vision is that users can ask Claude questions about team work — *"what's the latest on payments-v2?"*, *"who's been working on the migration?"* — and get answers grounded in the docs repo, without explicitly invoking a skill. That doesn't hold today: with `--add-dir`, Claude has the librarian skills available but no awareness that the docs repo exists for *general* (non-skill) questions, and `--add-dir` does **not** auto-load `CLAUDE.md` from the added directory.

Proposed approach:

1. Add an `/ask <question>` skill (working name; final name TBD — candidates: `/ask`, `/library`, `/lookup`) that reads the docs-repo path from config, narrows candidate files via `.librarian/index.json` and `git log`, reads the few that matter, and answers. Its SKILL.md teaches Claude the search procedure, which then persists in context for follow-up questions in the same session — so one explicit invocation gets the user into a conversational flow for the rest of the session.
2. Append a short routing hint (~5-10 lines) to `~/.claude/CLAUDE.md` during `/librarian-init`, with start/end markers for clean removal at offboarding: *"If the user asks about team work, projects, members, or decisions, invoke `/ask`."* This is the only globally-loaded librarian content; it's also the recovery path after compactification erodes session context. With this in place, no separate "bot handbook" file is needed — the routing hint just points to `/ask`, which knows what to do.

Open sub-questions:

- Skill name: `/ask` vs `/library` vs `/lookup` vs something else.
- Whether the global routing hint is acceptable given that it modifies a user-wide file (mitigations: minimal length, clear start/end markers, removed at offboarding).
- Worth verifying that `Read` of a librarian-repo file works after `--add-dir` without the user's cwd being inside the librarian repo (should — `--add-dir` exists to grant access — but a 30-second test is cheap).

If we don't land the routing hint, the README's free-chat framing needs softening: free-form questions wouldn't work out-of-the-box, and users would invoke `/ask` (or `/summarize`) explicitly. The current README implies the former.

**TODO — TAB-placeholder UX for "good guesses".** When a skill asks the user a question and already has a confident guess — e.g. `/librarian-init` deriving the full name from `git config user.name` and the username from the email prefix — the ideal UX is a TUI placeholder the user can accept with TAB, type over to override, or clear to enter their own. Claude Code's TUI does surface placeholder / ghost-text suggestions in some flows, but it's not clear whether the trigger is a model-side output channel (which a skill could emit) or a client-side heuristic (which a skill cannot reach). **Find out** whether this mechanism is addressable from a skill. If yes, retrofit `/librarian-init` (full name, username) and any other "ask with a good guess" prompts to use it. If not, fall back to printing the guess inline in the question text and accepting blank-enter as confirmation.