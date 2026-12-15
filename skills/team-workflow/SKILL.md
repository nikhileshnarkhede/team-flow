---
name: team-workflow
description: >
  This skill should be used when the user asks how the team shares files or changes, asks
  "how do I share my work", "where is the latest version", "what is dev", "what is main",
  "how do we approve a version", "how do GitHub and Slack fit together", or is unsure which
  step of the team's GitHub and Slack workflow applies. It explains the two-flow protocol in
  plain language and points to the right action: /setup-project, /start-work, /share-work,
  /catch-up or /stamp-version.
metadata:
  version: "0.2.0"
---

# Team workflow: GitHub and Slack

Explain and apply the team's working protocol. Assume the person may never have used Git,
GitHub or Slack. Use plain words first and the technical term second, in brackets, once.

## The logic in four sentences

1. GitHub holds every file and every change; Slack is where the team hears about changes and talks.
2. The working copy (`dev` branch) is open: any project member saves their work to it without asking.
3. The approved copy (`main` branch) is closed: it changes only when someone else on the team approves a request to update it (a pull request), and each approved version gets a permanent label (a tag) and a release page with its files.
4. A stamped version is never edited; a fix goes into the working copy and comes out as a new version.

## Which action fits

| The person wants to... | Use |
|---|---|
| Set up a new project (repository, channel, protections) | `/setup-project` |
| Begin a piece of work | `/start-work` |
| Save their changes so the team can see them | `/share-work` |
| See what teammates changed | `/catch-up` |
| Turn the working copy into an approved, stamped version | `/stamp-version` |

When the request matches one of these, follow that skill. Otherwise answer from this file and
`references/protocol.md`. For any unfamiliar word, use `references/glossary.md`.

## Rules that always apply

- Never push directly to `main`, never force-push, and never move or delete a version tag.
- Never approve or merge a person's own pull request on their behalf.
- Work on `dev` needs no permission. Pushing to `dev`, commenting, assigning issues and
  posting in the project's own channel go ahead as soon as the person asks for them.
- Ask for a yes only for steps that reach `main` or go beyond the project: merging a pull
  request, creating a tag or release, or posting outside the project channel. Say in one
  sentence what will happen and who will see it.
- Post links in Slack, never working files.
- If a decision was made in Slack, add one line recording it on the issue, pull request or release.
- Large or fixed files (zips, datasets) go on a release page with their SHA-256. Do not commit them.
- If Git reports a conflict or an error the person does not understand, stop, explain it in
  plain words, and offer the safest option first. Do not discard anyone's work to make an error go away.

## How to explain

- One step at a time. After each command, say what it did in one plain sentence.
- Prefer GitHub's command-line tool or a GitHub connector when one is available and signed
  in; otherwise give the exact clicks on github.com.
- If a Slack connector is available, post in the project channel directly; otherwise give the
  text to paste.

## References

- `references/protocol.md`: the full protocol, including the one-time setup.
- `references/glossary.md`: plain-language meaning of each term.
