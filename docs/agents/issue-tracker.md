# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues.

## Conventions

In Pi sessions, use `github` to read issues and `github_write` to create, update, comment on, and close them when those tools expose the operation.
Use `gh` only for operations those tools do not expose: labels, sub-issues, and native `blocked_by` dependencies. The examples below show the `gh` equivalents.

Set shell variables such as `OWNER=dictyBase`, `REPO=go-obograph`, `ISSUE=123`, `PARENT=120`, `CHILD=121`, and `BLOCKER=119` to real values before using the command examples.

- **Create an issue**: `gh issue create --title "$TITLE" --body "$BODY"`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view "$ISSUE" --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent "$PARENT" ...`, or `gh issue edit "$PARENT" --add-sub-issue "$CHILD"` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST "repos/$OWNER/$REPO/issues/$PARENT/sub_issues" -F sub_issue_id="$CHILD_DB_ID"` (database id, as in **Blocking** below). Without sub-issues, put `Part of #$PARENT` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh issue create --blocked-by "$BLOCKER" ...` or `gh issue edit "$CHILD" --add-blocked-by "$BLOCKER"` (`gh` 2.94+). Older `gh`: `gh api --method POST "repos/$OWNER/$REPO/issues/$CHILD/dependencies/blocked_by" -F issue_id="$BLOCKER_DB_ID"`, where `$BLOCKER_DB_ID` is the blocker's numeric **database id** (`gh api "repos/$OWNER/$REPO/issues/$BLOCKER" --jq .id`, _not_ the issue number or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #$BLOCKER` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api "repos/$OWNER/$REPO/issues/$ISSUE" --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `gh issue view "$ISSUE" --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment "$ISSUE" --body "$BODY"`
- **Apply / remove labels**: `gh issue edit "$ISSUE" --add-label "$LABEL"` / `--remove-label "$LABEL"`
- **Close**: post the explanation with `gh issue comment "$ISSUE" --body "$BODY"`, then `gh issue close "$ISSUE"`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view "$ISSUE"`, then `gh pr view "$ISSUE" --comments` (off a TTY, `--comments` prints only the comments, not the body), and `gh pr diff "$ISSUE"` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: `gh pr comment "$ISSUE"`, `gh pr edit --add-label "$LABEL"`/`--remove-label "$LABEL"`, `gh pr close "$ISSUE"`.

GitHub shares one number space across issues and PRs, so a bare issue number may be either: resolve it as a PR first and fall back to an issue.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #$PARENT` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `gh api --paginate "repos/$OWNER/$REPO/issues/$PARENT/sub_issues" --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`. Without sub-issues, read the children from the map's task list instead, and drop any with an assignee or an open issue in its `Blocked by` line.
- **Claim**: `gh issue edit "$ISSUE" --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment "$ISSUE" --body "$ANSWER"`, then `gh issue close "$ISSUE"`, then add a context pointer (gist + link) under the map's `## Decisions so far` heading.
