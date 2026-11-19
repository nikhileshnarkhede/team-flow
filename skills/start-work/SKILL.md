---
name: start-work
description: >
  This skill should be used when the user runs /start-work or says "I'm starting work",
  "I want to begin a task", "get me the latest files", or "what should I do before editing"
  in a project that follows the team's GitHub and Slack workflow. It claims the task and
  brings the working copy up to date.
metadata:
  version: "0.1.0"
---

# Start a piece of work

Argument, if given: a short description of the task or an issue number.

1. **Find the repository.** Confirm the current folder is the project's clone
   (`git rev-parse --show-toplevel`, `git remote -v`). If there is no clone, explain what a
   clone is and offer to make one.
2. **Look before touching.** Run `git status`. If there are unsaved changes, say so in plain
   words and ask whether to keep working on them or share them first with `/share-work`.
   Never discard them.
3. **Get the latest working copy.** Switch to `dev` and pull (`git switch dev`, `git pull`).
   Say how many new changes came in and from whom (`git log --oneline` for the new range).
4. **Claim the task.** Find or open the GitHub issue for it and assign the person, after a
   yes. Explain: this tells the team who is on what, and Slack will show it.
5. **Large or risky work only:** offer a short side branch from `dev`
   (`git switch -c name/topic`). Otherwise stay on `dev`.
6. **Finish** with one line: where they are, what is claimed, and that `/share-work` is the
   next step when they have something to save.
