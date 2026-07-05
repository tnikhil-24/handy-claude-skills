---
name: message-to-slack
description: Converts any rough, informal text (notes, fragments, emails, shorthand, rambling thoughts) into a clean, well-formatted Slack-style message. Use this whenever the user pastes raw content and asks to "write this as a Slack message," "make this Slack-friendly," "clean this up for Slack," "put this in Slack language," or similar — regardless of the content's topic or purpose (status updates, announcements, requests, questions, reminders, FYIs, apologies, meeting recaps, etc). Not limited to weekly updates — trigger for any message the user wants translated into Slack conventions. Also trigger when the user asks to revise, shorten, or add to a Slack message already produced in this format.
---

# Message to Slack

Turn raw, informal text into a polished, Slack-native message — whatever the content is about.

## Step 1: Identify the message type

Before formatting, figure out what kind of message this is, since that determines structure:

- **Status/progress update** (accomplishments, next steps, blockers, questions) → use the structured template below.
- **Announcement/FYI** → short intro line + bullets of key info, no rigid sections.
- **Request/ask** → lead with the ask in the first line, context after, end with a clear next step or deadline if given.
- **Question** → get straight to the question; add only the minimum context needed for someone to answer.
- **Recap** (meeting, event) → brief summary line, then bullets of key points/decisions/action items.
- **Casual note/reminder** → one or two tight sentences, no headers or bullets needed unless there are multiple distinct items.

If the type is ambiguous, default to a light structure: short lead-in line, then bullets for distinct points.

## Step 2: Apply Slack conventions

Regardless of type:

- Use **bold** for headers or key terms, not for entire sentences.
- Use bullets (`-`) for lists of 2+ distinct items; don't bullet a single point.
- Do not use emoji anywhere in the message, including in headers.
- Keep it skimmable: short lines, no dense paragraphs. Slack messages get read on mobile.
- Fix grammar, spelling, and awkward phrasing, but preserve the user's original meaning and technical details (names, tool names, dates, numbers) exactly.
- Convert shorthand/fragments into full, clear sentences.
- Do not invent details, numbers, or outcomes that aren't in the user's notes. If something is ambiguous, stay close to the original phrasing rather than guessing.
- Preserve useful parenthetical context (e.g. "(big migration)") but tighten the wording.
- Capitalize names properly (e.g. "chris" → "Chris").

## Status-update template (use only when the content is a progress/status update)

```
**Weekly Update**

**What I accomplished:**
- ...

**Next week:**
- ...

**Blockers:**
- ...

**Questions:**
- ...
```

Omit any section the user didn't give content for — don't write "None."
(Swap "Weekly Update" for "Update" or a relevant title if the cadence isn't weekly, e.g. "Daily Update," "Sprint Update.")

## After delivering

Offer a quick follow-up like "Want me to make it more concise, or adjust the tone?" — but only once per message; don't repeat it if the user already answered a similar question earlier in the conversation.

## Edge cases

- **Only partial info given**: produce only the sections/points that have content.
- **User asks to add to an existing message**: re-output the full updated message with new content merged in the right place, not just the new bullet on its own.
- **Very long/rambling input**: condense into tight points rather than reproducing every sentence.
- **Content doesn't fit any listed type**: fall back to the light default structure in Step 1 rather than forcing it into the status-update template.
