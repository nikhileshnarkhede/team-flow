---
name: catch-up
description: >
  This skill should be used when the user runs /catch-up or asks "what changed", "what did
  the others do", "am I up to date", "where is the latest version", or "what is waiting for
  me" in a project that follows the team's GitHub and Slack workflow. It reports teammates'
  recent changes, open requests and the latest stamped version without changing anything
  the person has not agreed to.
metadata:
  version: "0.1.0"
---

# Catch up on the team's changes

Argument, if given: a time span such as "since Monday". Default: since the person's last pull.

1. **Fetch, do not merge.** Fetch every branch and tag from GitHub without merging. This only
   looks; it changes no files.
2. **Working copy.** List the commits on GitHub's `dev` that the person's copy does not have
   yet, grouped by person, in plain words: who changed what.
3. **Stamped versions.** Report the latest version tag on `main` and its release page, and
   whether a newer one appeared since last time.
4. **Waiting on the person.** Through GitHub (its command-line tool or a GitHub connector),
   list pull requests that request their review and issues assigned to them. Without either,
   give the two github.com links to check.
5. **Their own unshared work.** Mention any local changes or unpushed commits.
6. **Offer the next step**, one only: pull the new changes now, review the waiting request,
   or carry on. Pull only after a yes, and never over unsaved changes.
