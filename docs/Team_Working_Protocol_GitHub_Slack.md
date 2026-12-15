# Team Working Protocol: GitHub and Slack

Version 1, 19 November 2026. Applies to every project with shared files.

GitHub holds every file and every change. Slack is where the team hears about them and talks. There are two flows: a working flow where anyone can push, and a stamped flow where a version is approved and never edited again.

# Where things live

| **What**                           | **Where**                            | **Who can change it**                   |
|------------------------------------|--------------------------------------|-----------------------------------------|
| Work in progress                   | dev branch of the project repository | Any project member, by pushing directly |
| Approved version                   | main branch, tagged with the version | Only through an approved pull request   |
| Release zip, note and SHA-256      | GitHub Release for that version tag  | Nobody, once published                  |
| Tasks and who owns them            | GitHub issues, one assignee each     | Any project member                      |
| Questions, review requests, status | The project's Slack channel          | Any project member                      |

# Setup, once per project

1.  **Repository and channel.** One GitHub repository and one Slack channel per project, with matching names (project-a and \#project-a).

2.  **Connect them.** In the channel, add the GitHub app and subscribe the channel to the repository's commits on every branch, issues, pull requests, reviews and releases. Pushes, pull requests, approvals and releases then post automatically.

3.  **Protect** main**.** Require a pull request with one approval, and block direct pushes.

4.  **Leave** dev **open.** No approval needed. Block force-pushes so nobody can erase another person's commits.

5.  **Protect version tags.** Add a tag rule for v\* so only the approver can create or move them.

# Flow 1: working, anyone can push

1.  **Claim the task.** Open or pick a GitHub issue and assign yourself, so the others know who is on what.

2.  **Pull first.** Pull dev at the start of every work session.

3.  **Commit and push to** dev**.** No approval is needed. Write a commit message that says what changed, because the channel will show it.

4.  **The others see it at once.** Slack posts the push. Anyone can pull dev and carry on from there.

5.  **Hand over in the issue.** If someone else continues the work, reassign the issue and add one line on what is done and what is next.

For anything large or risky, work on a short side branch and merge it into dev yourself when it works. Do not push something that breaks the tests; if you do, fix it or revert it straight away.

# Flow 2: final stamped version

1.  **Open the pull request.** When dev is ready to become a version, open a pull request from dev into main and post the link in the channel.

2.  **Approve.** The approver reviews the diff and approves on the pull request. Nobody approves their own request.

3.  **Merge and tag.** After the merge, tag main with the version, for example v1.2.0.

4.  **Publish the release.** Create a GitHub Release from the tag. Attach the zip and the release note, and write the zip's SHA-256 in the release text.

5.  **That is the stamp.** Slack posts the release. The tag never moves and the zip is never replaced. A fix goes back through dev and comes out as a new version.

# Rules

- Post links in Slack, never working files. There is then only one current copy.

- A decision made in Slack is also written on the issue, pull request or release it concerns.

- Keep changes small and review a pull request within one working day.

- Large or fixed files (zips, datasets) go in a Release with their SHA-256. They are not committed.

- End each working day with one line in the channel: done, next, blocked.

# Roles for this project

| **Role**                | **Name** |
|-------------------------|----------|
| Repository and channel  |          |
| Approver for main       |          |
| Backup approver         |          |
| Members who push to dev |          |
