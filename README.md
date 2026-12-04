# git-team-workflow

A simple team workflow for GitHub and Slack, packaged as a Claude plugin. It is written for
people who are new to Git: Claude explains each step in plain language. Saving work to `dev`,
commenting on issues and posting in the project's own Slack channel happen as soon as you ask
for them. Claude asks for a yes before anything reaches `main`, creates a tag or release, or
posts outside the project channel.

## The idea

- **GitHub holds the files.** Every change is recorded with who made it.
- **Slack carries the conversation.** GitHub posts pushes, approvals and releases into the project channel.
- **Two flows.** Anyone on the project saves work to the working copy (`dev`). An approved
  version is stamped on `main` through a pull request, a version tag and a release page with
  the file's SHA-256. A stamped version is never edited.

## What you can ask for

| Command | What it does |
|---|---|
| `/setup-project` | One-time setup: repository, `dev` and `main`, protections, Slack channel connection |
| `/start-work` | Claims your task and brings your copy up to date |
| `/share-work` | Saves your changes and sends them to `dev` so the team sees them |
| `/catch-up` | Shows what teammates changed, what is waiting for you, and the latest stamped version |
| `/stamp-version` | Takes `dev` through approval onto `main`, then tags and publishes the release |

You can also ask in your own words, for example "how do I share my work?" or "where is the
latest version?", and the `team-workflow` skill will answer and point to the right step.

## A normal day

1. `/start-work` in the morning.
2. Edit your files.
3. `/share-work` whenever you have something worth saving.
4. `/catch-up` to see what the others did.
5. `/stamp-version` when the team agrees the working copy is ready to become a version.

## Requirements

- Git installed, and a clone of the project repository.
- A GitHub account with access to the repository. The `gh` command-line tool is optional;
  without it Claude gives the clicks on github.com.
- The GitHub app added to your Slack workspace, for the automatic channel posts.

## Install

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add nikhileshnarkhede/team-flow
/plugin install git-team-workflow@git-team-workflow
```

Or from a terminal:

```
claude plugin marketplace add nikhileshnarkhede/team-flow
claude plugin install git-team-workflow@git-team-workflow
```

After installing, the commands are available as `/git-team-workflow:setup-project`,
`/git-team-workflow:start-work` and so on. The short names in the table above also work when no
other plugin uses them.

To try it from a local clone without installing: `claude --plugin-dir path/to/team-flow`.

To update later: `claude plugin update git-team-workflow@git-team-workflow`.

## Contents

- `skills/` : the six skills listed above.
- `skills/team-workflow/references/protocol.md` : the full protocol.
- `skills/team-workflow/references/glossary.md` : plain-language meaning of each term.
- `docs/Team_Working_Protocol_GitHub_Slack.md` : the protocol as a short document to share or print.
- `PRIVACY.md` : what data the plugin reads, writes and sends.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` : the plugin and marketplace manifests.

## Privacy and data

The plugin has no server of its own and collects nothing for its author. It works through
your own Git, GitHub (the `gh` tool or your GitHub connector) and Slack connector, and only on
the repository and channel you choose. `/setup-project` reads the names, GitHub usernames and
Slack emails of the people you list, and writes them to `TEAM.md` in your repository. See
[PRIVACY.md](PRIVACY.md).

## License

MIT. See [LICENSE](LICENSE).
