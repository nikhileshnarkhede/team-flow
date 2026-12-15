---
name: share-work
description: >
  This skill should be used when the user runs /share-work or says "share my changes",
  "save my work for the team", "upload my file", "push my changes", or "let the others see
  what I did" in a project that follows the team's GitHub and Slack workflow. It commits the
  changes and pushes them to the dev branch.
metadata:
  version: "0.2.0"
---

# Share work with the team

Argument, if given: a short description of what changed.

Work on `dev` needs no permission: asking to share is the go-ahead. Do not stop to ask for a
yes before committing or pushing to `dev`.

1. **Show what changed.** Check the working copy's status and summarise in plain words: which files are new,
   changed or removed. If nothing changed, say so and stop.
2. **Leave out things that should not be shared.** Passwords, keys, secret environment files, and large or
   fixed files (zips, datasets) stay out of the commit; say which were left out and why. Large
   or fixed files belong on a release page.
3. **Check the branch.** Work goes to `dev` (or a side branch made from it). If the current
   branch is `main`, move the changes to `dev` without losing them and explain that `main`
   only changes through an approved request.
4. **Run the project's tests** if it has them. If they fail, do not push: say what failed and
   offer to fix it. Broken work on `dev` blocks the whole team.
5. **Write the commit message** from the changes and the person's description: one line saying
   what changed and why, since the Slack channel will show it. Commit.
6. **Get teammates' changes first.** Pull the same branch, putting the person's new commits on top
   of the teammates' ones (a rebase). If there is a
   conflict, stop and explain it: show both versions, ask which to keep, and never drop a
   teammate's lines without a yes.
7. **Push to `dev`.** Never force-push, never push to `main`.
8. **Close the loop.** Give the commit link and say it will show in Slack. If the work is being
   handed over, add one line to the issue (done / next) and reassign it. Post a Slack note only
   if there is something the automatic post does not say.
