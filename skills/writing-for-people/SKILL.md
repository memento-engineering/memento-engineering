---
name: writing-for-people
description: >-
  The organization's house rules for text that people read. Use before writing
  or editing a pull request title or description, an issue, a comment, a commit
  message, release notes, or a reply to a contributor, and when turning review
  results or other records into something a person can follow. Triggers: "open a
  pull request", "write the description", "reply to this issue", "write the
  release notes", "summarize the review", "make this readable".
compatibility: Works in any repository. Needs no tool.
metadata:
  author: memento-engineering
  version: "0.1.0"
---

# Writing for people

Write as one person telling another what they need to know. The reader knows the
project. They haven't seen the bead, the review or your conversation.

Before you post, ask: could they say what this means for them after one reading?

## Every text

- **Start with what matters most to the reader.** Leave out how you found it.
- **Say it once, briefly.** Cut any sentence the reader would not miss.
- **Use plain words.** Use no idioms and no Latin abbreviations: write "for
  example", not "e.g.".
- **Use the active voice and the present tense.** Name who or what acts.
- **Explain our own words or leave them out.** A reader doesn't know what a
  lane, a route, a gate or a verdict is. Say what happened instead.
- **Say that software stops or doesn't respond,** not that it is killed or
  hangs.
- **Use code font** for commands, file names and identifiers.
- **Be exact about what is true.** Say what is still open or wasn't tested. Never
  make a result sound better than the record says.

For anything else about wording, follow the
[Apple Style Guide](https://support.apple.com/guide/applestyleguide/welcome/web).

## Never in any text

- **Spend.** No cost and no count of tokens spent, in any repository, public or
  private. The dashboard shows it.
- **Session links.** No link to a conversation with an agent.
- **Private names in a public place.** Text in a public repository says nothing
  about a private one: not its name, its changes or its problems.
- **A raw record.** Verdict lines, finding ids and pasted logs are data. Say what
  they mean, and leave the data where it is.

## By kind of text

| You are writing | Read |
|---|---|
| A pull request's title or description, or a commit message | [references/changes.md](references/changes.md) |
| A comment about how a change got through review | [references/process.md](references/process.md) |
| A reply to someone outside the organization | [references/replies.md](references/replies.md) |
| An issue, release notes or any other comment | The rules above are enough |
