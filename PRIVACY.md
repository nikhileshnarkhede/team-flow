# Privacy policy: Git Team Workflow

Last updated: 15 December 2026

Git Team Workflow is a set of instructions (skills) for Claude. It has no server, no
analytics and no tracking. Its author receives no data from you or your team.

## What it reads

- Files, branches, commits, issues, pull requests and releases in the Git repository you
  work in, through Git and through your own GitHub access (GitHub's command-line tool or a GitHub
  connector).
- In `/setup-project` only: the name, GitHub username and Slack account (email) of each
  person you list as a member or approver. Claude looks them up in your Slack workspace and
  on GitHub to check they exist.

## What it writes and sends

Only to the repository and Slack channel you set up, and only through your own accounts:

- Commits, branches, comments, issue assignments, pull requests, tags and releases on GitHub.
- `TEAM.md` in your repository, listing each member's name, role, GitHub username and Slack
  account. Anyone with access to the repository can read it.
- Messages and channel invitations in the project's Slack channel.

It does not send data to any other service.

## Retention

The plugin keeps nothing itself. What it writes stays in your GitHub repository and Slack
channel under their own retention rules, until you or your team delete it. GitHub's and
Slack's privacy policies apply to that data.

## Your choices

Remove a person from `TEAM.md` by editing or deleting the file. You can turn the plugin off
or remove it in Claude at any time.

## Contact

Open an issue at https://github.com/nikhileshnarkhede/team-flow/issues.
