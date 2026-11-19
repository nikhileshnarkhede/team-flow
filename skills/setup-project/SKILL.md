---
name: setup-project
description: >
  This skill should be used when the user runs /setup-project or asks to "set up a new project",
  "create the repo and channel", "connect GitHub to Slack", or "protect main" for the team's
  GitHub and Slack workflow. It walks through the one-time setup of a project.
metadata:
  version: "0.1.0"
---

# Set up a project (once)

Walk the person through the one-time setup. Argument, if given: the project name.

1. **Ask for the essentials** if not already known: GitHub organization, project name, who
   approves stamped versions, and a backup approver. Use the same name for the repository and
   the Slack channel (`project-a`, `#project-a`).
2. **Check what exists.** If `gh` is installed and signed in, check whether the repository
   exists (`gh repo view ORG/NAME`). Do not create or change anything yet.
3. **State the plan** as a short list and ask for a yes before each change below.
4. **Repository.** Create it as private if it does not exist. Make sure it has a `main` branch
   with at least one commit, then create `dev` from `main` and push it.
5. **Protect `main`.** Require a pull request with one approval and block direct pushes.
   Give the clicks: Settings > Branches (or Rules > Rulesets) > add a rule for `main`.
6. **Keep `dev` open.** Add a rule for `dev` that only blocks force-pushes and deletion.
7. **Protect version tags.** Add a tag rule for `v*` limited to the approvers.
8. **Slack.** Have the person create the channel, add the GitHub app, and run
   `/github subscribe ORG/NAME commits:* issues pulls reviews releases` in it. Explain that
   pushes, pull requests, approvals and releases will now post there automatically.
9. **Record the roles.** Add a `TEAM.md` to the repository naming the approver, backup
   approver and members, commit it to `dev`, and suggest pinning the protocol link in the channel.
10. **Confirm.** List what was set up and what the person still has to do by hand.

Branch protection and Slack app installation may need admin rights or a paid plan. If a step
is refused, say which permission is missing and who can grant it; do not look for a way around it.
