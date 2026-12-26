# team-skill

An AI skill that splits one big job into parts, gives each part to its own helper, passes the answers along, then checks that everything matches.

## Example

An illustration, not a recorded session.

```text
You: /team Plan my school bake sale: the budget, what to sell, and the poster.

AI: 3 helpers. Order: budget, then what to sell, then the poster.
(a short table: each part, what it needs first, how it is checked)
Should I start the team?
```

## What it does

- Says so if the job is too small for a team.
- Splits the job into 2 to 4 parts and shows the plan.
- Starts only after your yes, then runs each part with a subagent, or one at a time if there are none.
- Passes each answer on to the parts that need it.
- Checks names, numbers, dates and choices against each other, then reports what did not match and what it could not check.

## Install

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the team skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/team-skill/main/skills/team/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called team, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as team/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/team-skill.git
mkdir -p "$skills"
if [ -e "$skills/team" ]; then echo "team already exists - nothing copied"; else cp -R team-skill/skills/team "$skills/team"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/team-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\team") { "team already exists - nothing copied" } else { Copy-Item -Recurse team-skill\skills\team "$skills\team" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/team/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. A chat window has no helpers, so it does the parts itself, one at a time. It cannot change your files.

## Use

Run it, then describe the job.

| Tool | How to run it |
|---|---|
| Claude Code | `/team` |
| Codex | `$team`, or pick it from `/skills` |
| Cursor | type `/`, then pick `team` |
| Antigravity CLI | `/team` |
| Gemini CLI | ask for the team skill by name |

Read the plan, then say yes or say what to change.

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/team-skill/main/skills/team/SKILL.md and show me how it differs from my installed team skill (Claude Code: ~/.claude/skills/team/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/team/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `team-skill` folder, move your old `team` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `team` from your skills folder (`~/.claude/skills/team` or `~/.agents/skills/team`).

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| Any chatbot (pasted text) | Partly - no helpers, so the parts run one at a time, and it cannot change your files. Not tested yet |

If there are no subagents, it does the parts itself, one at a time.

## Limits

- More helpers use more of your limit.
- The check compares the parts with each other. It cannot tell you if they are all wrong.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

Made by Ike Lim - ikelim.dev
