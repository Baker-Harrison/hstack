---
name: file-pr
description: Open a pull request for the current changes and follow its automated checks and code reviews to completion.
---

# File a pull request

## Open the pull request

In T3 Code, use `pull_request_create` to push the branch and open the pull request in one step.

In other environments, push the branch that contains the changes. Open a pull request from that branch.

## Follow checks and reviews

Read the check results and automated review comments for the latest commit. Watch for new results from code review bots and other automated tools.

In T3 Code, use `watch_pull_request` to receive updates. Check the results when T3 Code sends an update.

Report failed checks and unresolved findings. If a check or an expected automated review is pending, keep watching.

## Stop watching

Confirm that all checks passed or were intentionally skipped. Confirm that all expected automated reviews are complete. Check that there are no unresolved findings.

Stop watching. In T3 Code, use `unwatch_pull_request`. Give the user the pull request link.
