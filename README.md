# team-skill

A Claude Code skill that splits one big job into parts, gives each part to its own helper, passes the answers along, then checks that everything matches.

## Example

An illustration, not a recorded session.

```text
You: /team Plan my school bake sale: the budget, what to sell, and the poster.

Claude: 3 helpers. Order: budget, then what to sell, then the poster.
(a short table: each part, what it needs first, how it is checked)
Should I start the team?
```

## What it does

- Says so if the job is too small for a team.
- Splits the job into 2 to 4 parts and shows the plan.
- Starts only after your yes, then runs each part with a subagent.
- Passes each answer on to the parts that need it.
- Checks names, numbers, dates and choices against each other, then reports what did not match and what it could not check.

## Install

### Option 1: ask Claude Code

Paste this into Claude Code:

```text
Install the team skill for me.

1. Fetch https://raw.githubusercontent.com/ikeawesom/team-skill/main/skills/team/SKILL.md exactly as it is, and show me what it says.
2. If I already have a skill called team, stop and tell me. Don't overwrite it.
3. Wait for my OK, then save it as ~/.claude/skills/team/SKILL.md
```

### Option 2: by hand

macOS or Linux:

```bash
git clone https://github.com/ikeawesom/team-skill.git
mkdir -p ~/.claude/skills
if [ -e ~/.claude/skills/team ]; then echo "team already exists - nothing copied"; else cp -R team-skill/skills/team ~/.claude/skills/team; fi
```

Windows PowerShell:

```powershell
git clone https://github.com/ikeawesom/team-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
if (Test-Path "$HOME\.claude\skills\team") { "team already exists - nothing copied" } else { Copy-Item -Recurse team-skill\skills\team "$HOME\.claude\skills\team" }
```

Then start a new Claude Code session.

## Use

Type `/team`, then describe the job. Read the plan, then say yes or say what to change.

## Update

Paste this into Claude Code:

```text
Fetch https://raw.githubusercontent.com/ikeawesom/team-skill/main/skills/team/SKILL.md and show me how it differs from my ~/.claude/skills/team/SKILL.md. Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `team-skill` folder, move your old `~/.claude/skills/team` folder somewhere outside `~/.claude/skills` as a backup, then run the copy command again.

## Uninstall

Delete the folder `~/.claude/skills/team`.

## Works with

Claude Code. If there are no subagents, it does the parts itself, one at a time.

## Limits

- More helpers use more of your limit.
- The check compares the parts with each other. It cannot tell you if they are all wrong.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

Made by Ike Lim - ikelim.dev
