## Outcome

Closes #

<!--
Keep the line above and give it an issue number, or delete it.

The keyword must be English — Closes, Fixes or Resolves — even when the rest
of the description is written in another language. GitHub links the issue
either way, but only closes it on a recognized keyword.

It must appear in this description, not only in a commit message: repositories
that squash-merge build the final commit from the pull request title and
description. Note that `gh pr create --body` replaces this template in full,
so the line has to be written back in by hand.

What does this pull request deliver, and why?
One or two sentences are usually enough.
-->

## Scope

<!--
Summarize what was actually implemented.

Explicitly identify:
- deviations from the linked issue;
- related work intentionally left unchanged.

Write "No deviations" when the implementation matches the issue.
-->

## Verification

| Check               | Command or evidence | Result |
| ------------------- | ------------------- | ------ |
| Tests               |                     |        |
| Lint or type checks |                     |        |
| Manual verification |                     |        |

<!--
Remove unused rows.

Report only checks that were actually performed against the final changes.
Do not infer successful verification from expected behaviour or earlier output.
Required GitHub CI remains authoritative.
-->

## Surface changes

<!--
Compare the planned surfaces in the linked issue with the actual changes.

Report actual changes to:

- dependencies;
- permissions, tokens or secrets handling;
- entry points or network access;
- environment variables;
- APIs, schemas or manifests;
- repository or product boundaries.

Explicitly identify any surface change that was not planned in the issue.
Write "None" when none of these surfaces changed.
-->

## Risk and rollback

<!--
Complete this section when:

- Surface changes is not "None";
- data, code or history was migrated;
- the change has a meaningful failure mode;
- rollback is not obvious.

Describe the primary risk and how the change can be safely reverted.
Otherwise remove this section.
-->
