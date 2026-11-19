---
name: share-work
description: >
  This skill should be used when the user runs /share-work or says "share my changes",
  "save my work for the team", "upload my file", "push my changes", or "let the others see
  what I did" in a project that follows the team's GitHub and Slack workflow. It commits the
  changes and pushes them to the dev branch.
metadata:
  version: "0.1.0"
---

# Share work with the team

Argument, if given: a short description of what changed.

1. **Show what changed.** Run `git status` and summarise in plain words: which files are new,
   changed or removed. If nothing changed, say so and stop.
2. **Check for things that should not be shared.** Flag passwords, keys, `.env` files, and
   large or fixed files (zips, datasets). Large or fixed files belong on a release page, not
   in a commit. Leave flagged files out unless the person confirms.
3. **Confirm the branch.** Work goes to `dev` (or a side branch made from it). If the current
   branch is `main`, stop: explain that `main` only changes through an approved request, and
   move the changes to `dev` without losing them.
4. **Run the project's tests** if it has them. If they fail, say what failed and ask whether
   to fix first. Do not share work that breaks the tests without the person saying so.
5. **Write the commit message** with the person: one line saying what changed and why, since
   the Slack channel will show it. Then commit.
6. **Get teammates' changes first.** `git pull --rebase` on the same branch. If there is a
   conflict, stop and explain it: show both versions, ask which to keep, and never drop a
   teammate's lines without a yes.
7. **Ask, then push.** Say: "This sends your changes to GitHub on `dev`; the team will see it
   in Slack." Push after a yes. Never force-push.
8. **Close the loop.** Give the commit link. If the work is being handed over, add one line to
   the issue (done / next) and reassign it. Offer a one-line Slack note only if there is
   something the automatic post does not say.
