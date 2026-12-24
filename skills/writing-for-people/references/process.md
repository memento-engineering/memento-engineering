# The process comment

This comment is about how the change got here. It goes on the pull request, apart
from the description, which is about the change itself.

The first comment covers every round of review before the pull request opened. If
the change comes back later, each new round gets a short comment of its own.

1. Tell the story in a few sentences: what a review found, and what was done.
2. Name what is still open, the most serious first.
3. Write for a person. The data stays in beads, and no agent takes its input
   from this comment.

Before you call something open, check it:

- **The change may already answer it.** The record often keeps a finding open
  after the code or the documentation has settled it. Leave it out, or say that
  the change covers it.
- **A follow-up is not open here.** Say that it was filed, apart from what is
  open.
- **A missing test is not a bug.** Say what isn't tested. Don't say that the
  software does the wrong thing.

Give a number only when you have counted, and leave out points that matter only
to whoever wrote the plan. Call the steps "review of the plan" and "review of the
code", whatever the record calls them.

Take what is open from the findings themselves, not from a line that counts
them. lenny#224's description said "0 MAJOR" while its bead held an open MAJOR
finding.

When nothing was found, one sentence is enough: "The plan and the code each
passed their first review, and nothing is open."

## Example

lenny#224 took two rounds of planning and one of code review.

> Review of the bead found that it overlooked the decision that already governs
> the publish check, so that was added before any work started.
>
> The plan took two rounds. The first review asked it to account for earlier
> decisions about files it changes. Eight smaller points about the plan were
> filed as follow-ups.
>
> The code passed its review with five gaps in the tests still open. The most
> serious is that no test shows the check catching a problem in a README or an
> example.
