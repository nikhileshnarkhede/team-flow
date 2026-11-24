---
name: setup-project
description: >
  This skill should be used when the user runs /setup-project or asks to "set up a new project",
  "start a new project", "create the repo and channel", "connect GitHub to Slack", or "protect
  main" for the team's GitHub and Slack workflow. It first collects every project detail
  explicitly, confirms them once, then sets up the repository, rules, docs and Slack channel
  without asking again at each step.
metadata:
  version: "0.2.0"
---

# Set up a project (once)

Argument, if given: the project name.

## Step 1. Collect every detail explicitly, before doing anything

Ask for all of the following in ONE message, as a numbered list the person can answer line by
line. Show the default next to each item so they can reply "default". Do not guess a missing or
unclear answer: ask again for that item only.

1. **Project name**: short, lowercase, hyphens (`project-a`). Used for the repo and the channel.
2. **One-line description**: what the project is for. Used as the repo description, the channel
   purpose and the first line of the README.
3. **New or existing repository**: if existing, its `owner/name`.
   Default: new, owner `Choirpower`, private.
4. **Members**: for each person their name, GitHub username and Slack account (email).
   Default: everyone in the Slack workspace with an `@choirpower.com` email. Anyone else is
   added only when the person names them.
5. **Approvers** (approve pull requests into `main` and create version tags).
   Default: Diane Zuckerman, CEO (GitHub `dzuckerman01`, Slack `diane@choirpower.com`) and
   Steve, CTO (GitHub `CP-Steve`, Slack `Steve@choirpower.com`).
6. **Who works on `dev`**. Default: every member, pushing freely with no approval.
7. **Starting content**: anything to put in the first commit besides the README and docs.
   Default: none.

Then check each person yourself before confirming:
- Slack: find the account by email (`slack_search_users`). If a person has two accounts, use
  the `@choirpower.com` one.
- GitHub: confirm the username exists; for an existing repo, check access with
  `list_repository_collaborators`. GitHub usernames rarely match real names (Steve is
  `CP-Steve`): never infer one, ask.

Show everything back as one table (person, role, GitHub, Slack) plus the name, description and
repo, and ask "Is this right?". That one answer is the go-ahead for every step below: do not
ask for permission again step by step.

## Step 2. Set it up (in this order)

1. **Repository.** New: create `Choirpower/NAME`, private, with the description. Existing:
   leave its contents alone.
2. **Docs.** Write `TEAM.md` (roles table with GitHub and Slack for each person),
   `CONTRIBUTING.md` (the protocol in plain words, see `team-workflow`),
   `.github/pull_request_template.md`, and `.github/CODEOWNERS` listing the approvers
   (`* @approver1 @approver2`).
   - New repo: put the README and all of these in the first commit on `main`, then create `dev`
     from `main`. This is the only commit ever made directly on `main`, and it lands before
     any rule exists, so the approver limit works from the first pull request.
   - Existing repo: create `dev` from `main` if missing, commit the docs to `dev`, and open the
     first pull request into `main`. Say that the approver limit starts once it merges, and
     that the person cannot approve their own request.
3. **Rules** (Settings > Rules > Rulesets; the GitHub connector has no tool for this, so use
   the browser if available, otherwise give the exact clicks):
   - `main`: Active; target the default branch; require a pull request with 1 approval;
     require review from Code Owners; restrict deletions; block force pushes; no bypass.
   - `dev`: Active; include pattern `dev`; restrict deletions and block force pushes only.
   - Tags: Active; include pattern `v*`; restrict creations, updates and deletions; block force
     pushes; bypass = each approver added as a User. Do not use the Repository admin role:
     it lets every admin stamp versions.
   GitHub asks for a passkey or password confirmation on the first save. Tell the person to
   approve it in their browser; never authenticate for them.
4. **Slack channel.** Create `#NAME` as a private channel and invite every member in the same
   call: the Slack connector cannot add people to a channel that already exists (after that,
   use `/invite @name` in Slack). Post an intro: the four-line protocol and links to
   `CONTRIBUTING.md`, `TEAM.md` and the repo.
5. **Connect GitHub to the channel.** Only the person can do this. In the channel:
   `/invite @GitHub`, then
   `/github subscribe Choirpower/NAME commits:* issues pulls reviews releases`.
   Afterwards check that the GitHub app is a channel member and that its "Subscribed"
   confirmation is in the channel.
6. **Confirm.** One table: what was set up and how it was checked, then what the person still
   has to do (passkey, subscribe command, submitting a pull-request form if one was shown).

## Notes

- Opening a pull request through the connector shows a form the person must submit. Fill in a
  real title and description first; the form's defaults ("dev", an empty template) are what
  the team will see in Slack.
- Rulesets on a private org repository need a paid GitHub plan. If any step is refused, say
  which permission is missing and who can grant it; do not look for a way around it.
- Never push to `main` after the first commit and never force-push.
