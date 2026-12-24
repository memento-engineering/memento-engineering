# Titles and descriptions

The title and description are about the change, not about how it was made. They
become the squash commit's message, so they have to read well in `git log`.

1. Say why first, then what changes. Use two short paragraphs at most.
2. Aim for under 80 words. A small fix gets one sentence.
3. Describe behavior the reader would notice, not files or classes.
4. Use no headings, bold or folded sections.
5. Mention testing only when something wasn't tested.
6. Signal a breaking change with the conventional commit syntax: `!` before the
   colon in the title, and a line that says what the reader has to do. Take
   commands, and their order, from the documentation in the change. When it
   doesn't give the order, name the commands and don't invent one.
7. Put git trailers in one last paragraph, with no blank line inside it. Git
   reads only that paragraph. On a station, code writes them, except the one for
   a breaking change.

Write `BREAKING-CHANGE:` with a hyphen. With a space, git reads none of the
trailers in the paragraph.

The commit types, the scopes and the list of trailers are not settled yet. Until
they are, follow what the repository's recent commits do. The ones below are
examples only.

## A new behavior

Before, the title was "The publish guard refuses a tag whose package text
carries internal references, and CI runs the same scrub", and the description
was a list of review verdicts.

```
feat(tool): refuse to publish packages that mention internal notes

A package's README, changelog, library and examples go to pub.dev as
tagged, and a published version can't be withdrawn. Nothing stopped an
internal decision number or project name from going with them.

Publishing now stops when package text contains one, and names the
file and line. The same check runs on every pull request, so a mistake
is caught before a release.

Bead: lenny-65wrb
```

## A small fix

Before, the title began "Follow-up of lenny-edoeg#F2: The new test finds
'## Manual remainder' and checks it occurs once with a whole-line regex, while".

```
test(leonard_cli): explain why a test matches whole headings

The test ignores prose that mentions the same words. Its sibling tests
don't, so a comment now says the difference is deliberate.

Bead: lenny-ihg19
```

## A title that works

Say what is different once the change is in, in words the reader would search
for. Don't use a finding's text or a bead's title as it stands: both were written
for someone who already knew the problem.
