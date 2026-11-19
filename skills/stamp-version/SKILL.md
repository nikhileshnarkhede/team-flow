---
name: stamp-version
description: >
  This skill should be used when the user runs /stamp-version or says "make this the final
  version", "stamp a version", "freeze this", "release this", "get this approved", or
  "publish version X" in a project that follows the team's GitHub and Slack workflow. It
  takes the dev branch through approval onto main, then tags it and publishes a release with
  the zip and its SHA-256.
metadata:
  version: "0.1.0"
---

# Stamp a final version

Argument, if given: the version, for example `v1.2.0`. A stamped version is permanent, so
confirm each step that others will see.

## Part 1: ask for approval

1. **Agree the version number.** Read the latest tag and propose the next one. Refuse a
   number that already exists: a stamped version is never reused or edited.
2. **Check `dev` is ready.** Up to date with GitHub, nothing unshared, tests passing. Report
   anything that is not, and stop until it is resolved.
3. **Summarise what is in this version** from the commits since the last tag, in plain words.
   This becomes the release note.
4. **Open the pull request** from `dev` into `main` after a yes, with the summary as its
   text, and request the named approver. Explain: nothing is final yet; the approver now reads
   the changes.
5. **Give the link** to post in the Slack channel. Stop here until the request is approved.
   Never approve or merge it on the requester's behalf.

## Part 2: after approval

6. **Verify the approval** on the pull request, by someone other than its author. If it is
   missing, stop.
7. **Merge** into `main` after a yes.
8. **Tag** the merged commit with the version and push the tag.
9. **Build the release file** if the project ships one (for example a zip of the tagged
   files), and compute its SHA-256 (`shasum -a 256 FILE` or `sha256sum FILE`).
10. **Publish the GitHub Release** from the tag after a yes: release note, attached file, and
    the SHA-256 written in the text. The hash lives on the release page, since a file cannot
    hold its own hash.
11. **Confirm the stamp.** Give the release link and the hash. Remind the person: the tag
    never moves and the file is never replaced; a fix goes through `dev` and becomes a new version.

If the person is the approver and not the requester, switch roles: show them the diff, explain
what approving means, and let them approve on GitHub themselves.
