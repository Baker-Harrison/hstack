---
name: file-pr
description: Open a pull request, fix failed checks and automated review findings, and follow the new results to completion.
---

# File a pull request

## Open the pull request

In T3 Code, use `pull_request_create` to push the branch and open the pull request in one step.

In other environments, push the branch that contains the changes. Open a pull request from that branch.

## Follow checks and reviews

Read the check results and automated review comments for the latest commit. Watch for new results from code review bots and other automated tools.

In T3 Code, use `watch_pull_request` to receive updates. Check the results when T3 Code sends an update.

For each failed check, read the logs. In T3 Code, use `ci_logs`. Find the cause. If the cause is in scope, fix it.

Check each review finding against the code. Fix valid findings that are in scope. If a finding is incorrect or does not apply, record why. If you cannot fix an issue, report what blocks the fix.

Run the applicable local checks for each fix. Commit the fixes. Push them to the same branch. Wait for checks and reviews on the new commit. Repeat this procedure for new failures or findings.

Keep watching while a check or an expected automated review is pending.

## Stop watching

Confirm that all checks passed or were intentionally skipped. Confirm that all expected automated reviews are complete. Confirm that each finding has a verified fix or a recorded reason it is invalid or does not apply.

Stop watching. In T3 Code, use `unwatch_pull_request`. Give the user the pull request link.
