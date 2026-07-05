# my-skills

Five Claude skills for everyday dev and writing workflows.

## Skills

### `clarify-first`
Asks 3–6 targeted clarifying questions before starting an ambiguous task, instead of guessing at what you meant.
**Triggers on:** "ask me questions first", "clarify before you start", "don't start yet" — or any request that's genuinely too ambiguous to act on safely.

### `manual-test-runner`
Keeps test execution in your hands. Instead of running `pytest`, `npm test`, etc. itself, Claude gives you the exact command and waits for you to paste back the output — saves tokens on long agentic sessions.
**Triggers on:** "run the tests", "check if this passes", "verify this works", or any point after a code change where tests would normally confirm correctness.

### `leetcode-mentor`
Guides you toward solving a coding/algorithm problem yourself, via a prerequisite chain of concepts and practice problems, rather than handing you the direct solution.
**Triggers on:** sharing a problem with "don't give me the solution", or pasting a partial attempt and asking what's needed to get to a more optimal approach.

### `linkedin-recap-post`
Turns raw, messy notes from a conference, meetup, or workshop into a polished, personal-voice LinkedIn recap post.
**Triggers on:** dumping rough notes about talks/speakers you attended and wanting a shareable post out of it.

### `message-to-slack`
Converts rough notes, fragments, or rambling text into a clean, Slack-formatted message (status updates, announcements, requests, recaps, etc).
**Triggers on:** "write this as a Slack message", "make this Slack-friendly", "clean this up for Slack".

## Install

```
/plugin marketplace add tnikhil-24/handy-claude-skills
/plugin install my-skills@handy-claude-skills
```
