# Librarian

A bot-first knowledge management system for tech teams. You `/log` what's happening as it happens — experiments, decisions, results, meetings — and Claude keeps a shared, searchable, human-readable record for the whole team. Built on Claude Code skills.

For the full design, see [DESIGN.md](DESIGN.md).

---

## What this looks like in practice

It's Wednesday. You wrapped a feature flag rollout, Claude Code is already open in your terminal because you use it all the time:

> `/log payments rollout at 50%, error rate flat over 24h, ramping to 100% Monday`

The bot picks the right markdown file, adds the entry, and saves it — locally for now.

Later in the week your team lead asks for a status update. You type `/weekly`. The bot stitches together what you've worked on this week — the rollout, two design discussions, Monday's bug fix — into a sync-ready post and copies it to your clipboard. Paste, send.

Friday afternoon you run `/sync`. Your week of small `/log`s is shared with the team. From now on, anyone can ask Claude *"what's the latest on payments?"* or *"who's been working on the migration?"* and get an answer grounded in the team's recorded history — not someone's memory.

The loop: log as you go, sync when you're ready, query whenever.

---

## How it works

The team keeps a **docs repo** — a normal git repository of markdown files, some are about team members, others about specific projects, plus team-wide files about operations, meeting structure etc. It can live on any git host (GitHub, GitLab, Bitbucket, internal). The **librarian** is a set of Claude Code skills that reads and modifies that repo.

You **`/log`** as you go; the bot decides what to write where, and saves the change on your machine. You **`/sync`** when you want to share — typically end of day or before switching machines. You **`/summarize`** (or a wrapper like `/weekly`) when you need a write-up. And other than that you can ask the bot questions about projects or any other team knowledge, at any level of detail, and it can help you based on everyone's accumulated logs (with efficient search strategies).

Markdown is the source of truth. If the bot is ever unavailable, you can still read and edit the docs by hand.

---

## Skills

| Skill | What it does                                                                                                                          |
|---|---------------------------------------------------------------------------------------------------------------------------------------|
| `/log <message>` | Record something — an experiment result, a decision, a meeting outcome, anything worth remembering. Saved locally; share via `/sync`. |
| `/sync` | Pull others' work, share yours. Requires network.                                                                                     |
| `/summarize <prompt>` | Write a summary. Specify topic, time window, audience. Refine interactively.                                                          |
| `/weekly` | Your contributions this week, ready for your team-sync weekly meeting.                                                                |
| `/team-update [<subteam>]` | Weekly external-facing post capturing the activities of the whole team or a subteam.                                                  |
| `/ingest` | Bring existing knowledge into the docs repo — paste a Confluence page, point at a file, etc.                                          |
| `/librarian-init` | One-time onboarding. Run once on each machine you use.                                                                                |
| `/librarian-offboard [<member>]` | Document that someone has left the team.                                                                                              |

Corrections aren't a separate skill — if the bot writes something wrong, just tell it, and it will record the correction and adjust.

---

## Setup

The librarian is distributed as a git repository. No installer, no package — clone it and point Claude Code at it.

### First user on a team

You need an empty git repository for the team's knowledge base on whatever host your team uses. We refer to this as the "docs" repository. Give the whole team access. Then:

```bash
git clone git@github.com:tomasssalles/librarian.git path/to/librarian
claude --add-dir path/to/librarian
```

Inside Claude Code, run `/librarian-init`. It will ask for the docs-repo URL, clone it, generate the initial structure (`members/`, `projects/`, `team/`), create your personal profile, and set up a shell alias so future Claude Code sessions launch with the librarian skills automatically.

### Joining an existing team

Same setup, using the docs-repo URL someone shares with you. `/librarian-init` skips the structure generation since the docs repo already has it; it just creates your personal profile and adds you to the subteams roster.

### Adding a new machine

Same setup. `/librarian-init` detects that your profile already exists on the docs repo and skips the personal-file bootstrap — it just configures the new machine.

### Bringing in existing knowledge

If your team has existing docs scattered across Confluence, Slack threads, design docs, meeting notes, etc., use `/ingest` to bring them into the docs repo. Paste a page, point at a file, or type the information directly — the bot extracts what's useful and records where it came from.

---

## Day-to-day

After onboarding, run `claude` to launch Claude Code with all librarian skills loaded (the alias is set up by `/librarian-init`).

- `/log` is local-only, so it does not require access to the git host. `/sync` does.
- Sync often — unsynced work lives only on the current machine.
- If a `/sync` runs into changes that conflict with someone else's, Claude works through them with you. See [DESIGN.md](DESIGN.md) §6 for the mechanics.

---

## Learn more

- [DESIGN.md](DESIGN.md) — full design, including commit conventions, sync mechanics, refactor handling, and the future-work backlog.