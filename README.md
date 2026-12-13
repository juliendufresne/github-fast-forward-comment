# juliendufresne/github-fast-forward-comment: option 1, the /fast-forward (or /merge) comment

Demo of merging release branches into `master` **by fast-forward**: the history of
`master` stays linear, and the commits of a release reach it unchanged (same SHAs,
same signatures, and the tag is the commit tested on staging). GitHub's merge buttons cannot do
this (merge, squash and rebase all create or rewrite commits), so they stay greyed out on
`master`, and a GitHub App moves the branch instead. GitHub then marks the pull request
as **Merged** by itself, because its head is now in `master`.

This repository was created by [`ff-comment.sh`](ff-comment.sh), its first commit.

## How to merge a release

On the pull request `release/X.Y.Z` -> `master`, a person with write access comments:

```
/fast-forward
```

(or `/merge`, an alias), alone on the first line of a **new** comment. `/fast-forward <sha>` also
checks that the head of the release is still that commit (7 to 40 characters).

The *Fast-forward* workflow (`issue_comment` created) reacts 👀, checks everything, moves
`master` to the head of the release, reacts 🚀 and replies; or reacts 😕 and replies
with every reason. A command in a sentence, a quote, or an edited comment is ignored: typing a
command on purpose is hard to do by accident, unlike a click.

## How it works

- Ruleset `default-branch-fast-forward-only`: "Restrict updates" on `master`, with the
  App as the only bypass actor, and the pull request rules (approvals, conversations). GitHub
  still shows "Ready to merge" when they are met, but the merge buttons stay greyed out.
- Ruleset `default-branch-protect`: no deletion, no force push of `master`.
- Ruleset `release-branches`: pull requests required on `release/*` (admins and the App bypass it).
- `.github/workflows/fast-forward-check.yaml`: the `Fast-forward` check run of every pull request
  to `master`: grey (how to merge) for `release/*`, red for anything else.
- `.github/workflows/fast-forward.yaml` and `.github/scripts/ff-lib.sh`: the checks (permission,
  draft, approvals, change requests, conversations, CI, `master` ancestor of the
  release), then the move of `master` (`PATCH git/refs` with `force=false`: GitHub
  refuses anything but a fast-forward). A refusal lists every reason at once.
- `.github/workflows/workflow-tag-release.yaml`: tags and releases `X.Y.Z`, and closes the
  milestone `X.Y.Z`, when the pull request `release/X.Y.Z` is merged.
- Variables: `FF_APP_ID`, `FF_APP_CLIENT_ID`, `FF_REQUIRED_APPROVALS`
  (`./ff-comment.sh set-approvals N`), and optionally `FF_MERGERS` (comma-separated logins allowed
  to merge). Environment `fast-forward`: the App key, usable from `master` only.

## Demo scenarios

Every scenario is an open pull request (or an issue) labelled `demo-scenario`. Its description
says what it covers, what to do and what should happen.

| Scenario | Label | What it shows |
|---|---|---|
| S01 | `scenario:s01-ready` | Ready: fast-forward release X.Y.Z into master |
| S02 | `scenario:s02-not-approved` | Refused, missing approval: release X.Y.Z |
| S03 | `scenario:s03-ci-failing` | Refused, CI failing: release X.Y.Z |
| S04 | `scenario:s04-ci-running` | Refused, CI still running: release X.Y.Z |
| S05 | `scenario:s05-behind-default-branch` | Refused, behind master: release X.Y.Z |
| S06 | `scenario:s06-draft` | Refused, draft: release X.Y.Z |
| S07 | `scenario:s07-unresolved-conversation` | Refused, unresolved conversation: release X.Y.Z |
| S08 | `scenario:s08-feature-to-default-branch` | Refused, feature branch targeting master directly |
| S09 | `scenario:s09-feature-into-release` | Normal merge: feature into release X.Y.Z, with GitHub's button |
| S10 | `scenario:s10-hotfix` | Ready: hotfix X.Y.Z from the latest tag |
| S11 | `scenario:s11-stale-head` | Refused, the head moved since the request: release X.Y.Z |
| S12 | `scenario:s12-merge-alias` | Ready, with the /merge alias: release X.Y.Z |
| S13 | `scenario:s13-command-in-text` | Ignored, command not on the first line: release X.Y.Z |
| S14 | `scenario:s14-command-edited` | Ignored, command added by editing a comment: release X.Y.Z |

S02 only exists when approvals are required (`./ff-comment.sh set-approvals N`, N > 0).

- `./ff-comment.sh status`: which scenarios are ok, missing or used.
- `./ff-comment.sh scenarios`: recreates the missing or used ones, and rebases the ones that must be
  up to date with `master` (it runs the *Demo scenarios* workflow and waits for it).
- The *Demo scenarios* workflow (`.github/workflows/demo-scenarios.yaml`) also runs by itself
  when a demo pull request is merged or closed. **It is demo tooling, not part of the release
  flow**: a real repository only needs the other workflows.

### Scenarios that need a second person, or a setting

- **Changes requested**: a second person with write access requests changes on S01, then you
  comment `/fast-forward`: refused, "1 reviewer(s) requested changes".
- **Person without the right to merge**: someone with read or triage access comments
  `/fast-forward`: refused, "may not merge". Alone, set the variable `FF_MERGERS` to another login
  (Settings > Secrets and variables > Actions > Variables), then comment: refused, "not listed in
  FF_MERGERS". Delete the variable afterwards.
- **Fork**: a pull request from a fork to `master` gets a failing `Fast-forward` check,
  and `/fast-forward` is refused ("Fork pull requests cannot be fast-forwarded").
- **Review comment**: `/fast-forward` written as a comment on a line of the diff (a review
  comment) is ignored: only the comments of the Conversation tab are commands.
