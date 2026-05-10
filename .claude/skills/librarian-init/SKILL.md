---
description: One-time onboarding for the Librarian knowledge management system. Sets up the docs repo clone, config file, shell alias, and personal files. Run this once when joining the team.
---

You are running the one-time onboarding for the Librarian system. Work through the steps below interactively. Pause to ask the user for input where indicated before proceeding to the next step.

---

## Step 1: Locate the librarian directory

Find this skill's own SKILL.md file — its location reveals the librarian directory:
```bash
find "$HOME" -path "*librarian/.claude/skills/librarian-init/SKILL.md" 2>/dev/null | head -1
```

LIBRARIAN_DIR is three levels above that file's directory (i.e. `../../../` relative to `librarian-init`). Derive it with:
```bash
SKILL_MD="<path from above>"
LIBRARIAN_DIR="$(cd "$(dirname "$SKILL_MD")/../../.." && pwd)"
```

If nothing is found, ask the user for the path to the librarian repo.

---

## Step 2: Make the wrapper script executable

```bash
chmod +x "<LIBRARIAN_DIR>/claude_with_lib_skills"
```

---

## Step 3: Ask for username

Ask: "What username would you like to use? (lowercase, e.g. `tom`)"

Store as USERNAME.

---

## Step 4: Clone the docs repo

Ask: "Where would you like to clone the docs repo? (e.g. `~/team-library`)" — expand `~` to the absolute path.

Ask: "What is the SSH URL of the docs repo?"

Check whether the target directory already exists and is a git repo. If not, clone it:
```bash
git clone "<SSH_URL>" "<DOCS_REPO_PATH>"
```

If it already exists, confirm with the user and skip cloning. Store the absolute path as DOCS_REPO_PATH.

---

## Step 5: Write the config file

Determine the config directory:
```bash
echo "${XDG_CONFIG_HOME:-$HOME/.config}/librarian"
```

Create it and write the config:
```bash
mkdir -p "<config_dir>"
```

Write to `<config_dir>/config.json`:
```json
{
  "username": "<USERNAME>",
  "docs_repo_path": "<DOCS_REPO_PATH>",
  "summary_output_dir": "/tmp"
}
```

---

## Step 6: Add the shell alias

Ask: "Would you like me to add the `claude` alias to your shell config? This makes librarian skills available in every terminal session. (yes/no)"

If yes, detect the shell:
```bash
echo "$SHELL"
```

Append to `~/.bashrc` (bash) or `~/.zshrc` (zsh):
```bash

# Librarian: load librarian skills
alias claude='<LIBRARIAN_DIR>/claude_with_lib_skills'
```

Tell the user to run `source ~/.bashrc` (or `~/.zshrc`) or open a new terminal for the alias to take effect.

---

## Step 7: Print IDE setup instructions

Print:

**PyCharm:** The alias in your shell config is usually picked up automatically — no plugin configuration needed. If skills are not available, set "Claude command" in the plugin settings to the full path: `<LIBRARIAN_DIR>/claude_with_lib_skills`

**VS Code:** Use Claude from the integrated terminal — the alias is active there. The dedicated VS Code UI pane does not support the wrapper script (auth flow limitation), so use the terminal for all librarian commands.

---

## Step 8: Create member files in the docs repo

Check whether each file already exists before creating it (don't overwrite).

`members/<USERNAME>.md`:
```markdown
# <USERNAME>

<!-- Add a short description here — role, focus areas, ongoing projects. -->
```

`members/<USERNAME>-preferences.md`:
```markdown
# Librarian preferences for <USERNAME>

<!-- Add your preferences here. These guide the bot's behaviour when generating summaries and logs for you.
     Examples:
     - "Include meetings and PTO in weekly summaries"
     - "Keep log entries concise, one sentence per item"
     - "For weekly syncs, focus on project contributions only, skip administrative items"
-->
```

`logs/<USERNAME>.jsonl`: create as an empty file if it doesn't exist:
```bash
touch "<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl"
```

---

## Step 9: Update team/subteams.md

Read `<DOCS_REPO_PATH>/team/subteams.md` if it exists, and show the user the current sub-team structure.

Ask: "Which sub-team(s) are you a member of?"

Add the user to the appropriate sub-team(s). If the file does not exist yet, create it with the user's membership and a note that it should be expanded as more team members onboard.

Store the list of sub-teams joined as SUBTEAMS (for the onboarding JSONL entry).

---

## Step 10: Check and update the README

Read `<DOCS_REPO_PATH>/README.md`. It needs to be written or replaced if either:
- The file does not exist, or
- It looks like a host's default-template README (e.g. GitLab's contains "To make it easy for you to get started with GitLab")

If either condition is true, ask: "What is the name of your team?" — this will be used in the README header.

Then write a meaningful README. It should cover:
- What this repo is (the team's shared knowledge base, maintained with the Librarian bot)
- A link to the Librarian README for setup instructions: `https://github.com/tomasssalles/librarian/blob/main/README.md`
- The repo's directory structure (`members/`, `projects/`, `team/`, `logs/`)
- A brief skills reference table (`/log`, `/sync`, `/summarize`, `/weekly`)
- The key usage guidelines (don't commit/pull/push manually; `/sync` requires access to your team's git host; append-only spirit)

Store whether the README was written/replaced as README_UPDATED (true/false).

---

## Step 11: Write the onboarding JSONL entry

Append a single JSON line to `<DOCS_REPO_PATH>/logs/<USERNAME>.jsonl`:

```json
{"id":1,"type":"onboarding","timestamp":"<ISO8601_UTC>","author":"<USERNAME>","files_created":["members/<USERNAME>.md","members/<USERNAME>-preferences.md"],"subteams":<SUBTEAMS_JSON_ARRAY>,"readme_updated":<README_UPDATED>}
```

Use `echo` or a heredoc to append it — do not overwrite the file.

---

## Step 12: Initialise the architecture index

Create or update `<DOCS_REPO_PATH>/logs/index.json` to include all files created or modified during this onboarding session. For each file, record:
- `path` — relative to the repo root
- `summary` — one-line description of contents
- `lines` — approximate line count (run `wc -l`)
- `last_modified` — current ISO8601 UTC timestamp

Include at minimum: `members/<USERNAME>.md`, `members/<USERNAME>-preferences.md`, `logs/<USERNAME>.jsonl`, `team/subteams.md`, `README.md`, and any other files that already existed and were modified. If the index already exists (e.g. not the first team member being onboarded), merge the new entries with any existing ones rather than replacing the whole file.

---

## Step 13: Commit everything

```bash
cd "<DOCS_REPO_PATH>" && git add -A && git commit -m "Add <USERNAME> (librarian onboarding)"
```

---

## Completion

Tell the user:
- Setup is complete. They can now use `/log`, `/sync`, `/summarize`, and other librarian skills.
- If they added the alias, remind them to `source ~/.bashrc` (or equivalent) or open a new terminal before using the skills.
- Run `/sync` to push these onboarding changes so the rest of the team can see them.
- They do not need to run `/librarian-init` again.