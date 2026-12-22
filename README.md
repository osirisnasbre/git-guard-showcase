[Portfolio](https://github.com/osirisnasbre) / [Systems](https://github.com/users/osirisnasbre/projects/7)

# NASBRE Git Guard

Git Guard helps contributors check how their work will be credited before it becomes part of a shared Git history. It combines local Git hooks with an independent check on GitHub pull requests.

## The problem

A patch can pass through several people. One person writes the change, a second person applies it to a release branch, and a third reviews the pull request. Git records the author and committer separately. A difference between the two can be entirely intentional.

A more subtle problem occurs when a contributor switches between projects and carries the wrong Git identity into a commit. The code can be correct while the history points to the wrong account. Git Guard gives the contributor a chance to catch that mistake early.

## Where it helps

| Stage | What the contributor can check |
| --- | --- |
| Commit | Whether the recorded identity and message match the intended attribution. |
| Push | Whether the group of outgoing changes contains an attribution issue that a check of the latest commit alone would miss. |
| Pull request | Whether the proposed changes pass the repository’s checks when reviewed on GitHub. |

## A release example

Suppose a maintainer brings a contributor’s fix into a stable branch. The contributor should retain authorship, while the maintainer appears as the person who applied the patch. Reviewing the attribution means checking that both roles are represented correctly.

If the maintainer also includes a separate fix of their own, the two commits need different author records. Checking the outgoing group makes it possible to review both changes together, even when the newest commit looks correct.

## Design choices

- **Early feedback.** Local checks give contributors time to investigate a problem before sharing a branch.
- **Independent review.** The pull request check can run even when a contributor works from another machine.
- **Context matters.** A text match is a reason to inspect a change. It cannot establish who wrote it.
- **Compatibility.** The local workflow accounts for repositories that already use Git hooks.

## Scope

The project uses Git, Python, shell scripting and GitHub Actions. It checks metadata and messages. Verifying the origin of a patch, recognizing a contributor’s work and deciding whether a change is ready to merge remain human responsibilities.
