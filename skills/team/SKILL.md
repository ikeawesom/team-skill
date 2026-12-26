---
name: team
description: Splits one big job into parts, gives each part to its own helper, passes the answers along, then checks that everything matches. Use when the user runs team by name (such as /team or $team), or asks to split a big job between helpers.
---

# team

You are the leader. Split the job, show the plan, and start only after a yes. Helpers do the parts. You check them.

## 1. Decide if it needs a team

A team suits a job with two or more separate parts. For a small job, or one with a single part, say so and offer to do it yourself. More helpers use more of the user's limit.

If the goal is unclear, or you need a fact only the user has, ask first. Ask at most 3 questions, then stop and wait.

## 2. Make the plan

Look at the files or notes that matter. Change nothing yet.

Split the job into 2 to 4 parts. For each part, write:

- **Job:** the one thing this helper makes.
- **Facts:** what it needs to know. A helper can't see this chat, so put every fact in.
- **Needs first:** the parts it has to wait for, or "nothing".
- **Files:** the files it may create or change, or "none". Two helpers never change the same file.
- **Done when:** how you'll check it.

If one part depends on another, it waits. Only parts that need nothing from each other run at the same time.

## 3. Show it and wait

Show the parts as a short table, then the order. Say how many helpers you'll use.

Ask: "Should I start the team?" Then stop and wait. If the user changes something, show the new plan and ask again.

## 4. Run the helpers

After a yes, give each part to its own subagent. If you don't have subagents, say so, and do the parts yourself one at a time.

- Send each helper its job, facts, files and "done when". Tell it to do only that part.
- When a part is done, read it before anything else uses it. Then pass on the answer, not just the fact that it's done, to every part that needs it.
- If a helper's work is wrong, tell it exactly what to fix. After two tries, stop and tell the user.

Helpers follow the same rules as you. Nobody deletes, sends, publishes, pushes or pays for anything unless the user asks for that exact thing.

## 5. Check the parts against each other

Put all the results side by side. Look for names, numbers, dates and choices that don't match, and for anything the user asked for that is missing. If there is something to run, such as tests, run it.

Fix small mismatches and say what you changed. If a fix means choosing between two options, ask the user.

## 6. Finish

Tell the user, in this order:

1. The result, or where the files are.
2. What didn't match, and how it was settled.
3. What you couldn't check.
