---
name: linkedin-recap-post
description: Turn a user's raw, messy notes about an event they attended (conference, meetup, workshop, webinar) into a polished LinkedIn recap post. Trigger this whenever the user dumps rough/stream-of-consciousness notes about talks, speakers, or sessions they attended and wants a LinkedIn post out of it — even if they don't say "LinkedIn post" explicitly, e.g. "write me a post about this event", "turn these notes into something I can share", "I went to X conference, here's what happened". Also trigger for requests to revise/shorten/adjust an existing recap post, or to make one more personal, more professional, or change its tone.
---

# LinkedIn Recap Post

Converts a user's raw notes about an event (conference, meetup, talk series, workshop) into a LinkedIn-ready recap post in the user's own established voice.

## Input handling

The user's notes will usually be messy: a stream of thoughts, half-sentences, mixed-up tenses, talk titles pasted alongside personal reactions, maybe even an unrelated paste at the end (event description, sponsor info, photography policy). Your job is to:

1. **Separate signal from noise.** Pull out: event name/date/location, list of speakers + talk titles, and — critically — the user's *personal reaction or takeaway* for each one. Discard logistical/legal boilerplate (photo policies, sponsor thank-yous beyond a simple credit, ticketing info) unless the user explicitly wants it included.
2. **Don't invent specifics.** If the user's notes don't include a personal takeaway for a given speaker, write a plausible *general* takeaway grounded in the session description they gave you — but flag this isn't a substitute for asking when the gap is about something verifiable (a number, a quote, a result). When in doubt, ask the user rather than fabricate a specific detail (a stat, an outcome, a quote) — see Worked Example 3.
3. **Preserve the user's actual phrasing where it's distinctive.** If they write something like "he said he still does not trust agents" — that's a strong, human detail. Keep it close to verbatim rather than smoothing it into corporate-speak.

## Structure to produce

```
[Opening hook — 1-2 sentences. Personal framing: where this journey started,
why this event/day mattered. NOT generic ("I'm thrilled to announce...").]

[Per speaker/session, one paragraph each:]
🎤 Speaker Name — "Talk Title"
[1-3 sentences: context about the speaker/session if notable (e.g. "second
time hearing him"), then the core idea or framework, then the user's personal
take or lesson learned. Lead with the human reaction when the user gave one —
don't bury it under summary.]

[Thank-you line for organizers/volunteers, if mentioned — short, sincere, one line.]

[Closing line that ties the threads together — a throughline observation,
not a generic "looking forward to more!" unless that's genuinely all there is.]

[3-6 relevant hashtags]

[Optional: tag list of speakers/organizers mentioned by name, as a parenthetical
or note to the user — so they can convert these to real @mentions on LinkedIn]
```

## Voice rules (calibrated from user feedback — follow closely)

- **Emojis: yes, sparingly.** One 🎤 per speaker section as a visual marker, plus 1 emoji max in the opening/closing if it fits naturally (e.g. 🚀). Do not emoji-stuff. If the user asks for "professional" or "no emojis," strip all of them — see Variant B below.
- **Personal, not corporate.** Avoid LinkedIn-bot phrases: "I'm thrilled to share," "What an incredible journey," "Key takeaways:", "Without further ado." Write like a person texting a smart friend about their day, then lightly tidy the grammar.
- **Lead with the human detail, not the abstract concept.** Compare:
  - Weak: *"His thesis: reasoning can be agentic, but scoring must be computational and execution must be governed."*
  - Strong: *"He said it plainly: he still doesn't trust agents, and honestly, that stuck with me more than any slide. What I learned — we don't need agents we trust blindly, we need to stay in control of controlling them."*
  The strong version opens with what the speaker *said* and what the user *felt/learned*, before any framework detail. Always check: does this paragraph open with a person's real moment, or with a concept summary? Prefer the former.
- **Contractions are fine** ("didn't," "here's," "doesn't") — this is conversational, not a press release.
- **Short paragraphs, one per speaker.** No walls of text. Each speaker gets roughly 2-4 sentences.
- **The opening paragraph is the part users are pickiest about.** It needs to sound like *their* voice, not a template. Default to something close to: "Last year, [Event] was where my [topic] journey began. This year, [Event] brought me back — same curiosity, more experience, and honestly even more excited than the first time." Simple, direct, no forced enthusiasm words ("blast," "incredible," "amazing") unless the user's own notes used that word first.

## Variants

**Variant A — Personal/professional mix (default).** Emojis as above, contractions, warm tone, light hashtag use (5-10 OK). This is the default unless the user asks otherwise.

**Variant B — Professional, no emojis.** If the user asks to make it "professional" or remove emojis:
- Strip every emoji.
- Keep paragraphs short with line breaks (LinkedIn truncates at ~210 characters before "see more," so the hook still needs to land fast).
- Trim hashtags to 3-5 specific, relevant ones — not a long tail at the end (hashtag-stuffing reads as low-effort and doesn't help discovery on LinkedIn's current topic-modeling approach).
- Tone shifts from "texting a friend" to "speaking to a respected colleague" — slightly more formal phrasing is fine ("genuinely changed my outlook" instead of "blew me away") but should NOT become passive or corporate. Keep the personal reactions; only the delivery gets more buttoned-up.

## Revision handling

Users will often want surgical edits, not full rewrites: "shorten the 1st para and Preston," "make Preston sound more human, he said he still doesn't trust agents," "I like the previous version." When this happens:
- Only touch the section named.
- Re-read the rest of the post before editing so the edited section still flows with what's around it.
- If the user says they liked a previous version better, revert to it exactly rather than re-blending — don't try to "split the difference."
- If the user says a section "doesn't feel like me" or similar vague dissatisfaction without specifics, don't guess silently — offer 3-4 short rewritten options for that section in different voices/lengths and let them pick (see Worked Example 4). This is faster than repeated guess-and-check.

## Output format

- Always create the post as a markdown file in the outputs directory and present it via present_files — don't just paste it inline in chat. The user needs a copy they can grab text from cleanly.
- After presenting, you can add ONE short practical note if relevant (e.g. "remember to swap the tag list for real @mentions" or "you may want to trim if this runs long for your feed") — but don't over-explain the post back to the user.

## Worked examples

### Example 1: Messy raw input → structured post

**User gives you (verbatim style):**
> firstly i want to say my journey started with conf X 2025 and here me again more energized... attended conf X 2026 dallas friday and it was a blast. [Speaker name] [talk title] he was excited from start of tech, saw 1st gigabyte then vms then cloud then containers now ai, jobs did not disappear abstraction moved up

**You extract:** event continuity narrative (2025→2026), one speaker, one talk title, a career-arc detail, one quotable line. You produce a 🎤 paragraph that opens with the career arc as color, lands on the abstraction quote as the core idea, framed as "his point landed."

### Example 2: User wants a "good feedback" line with no specifics given

**User gives you:** a workshop description (problem/solution framing, no personal anecdote) and says "write 2 lines on this as well, give some good feedback like i have used this and this happened."

**Correct handling:** Since no real outcome was given, do NOT invent a fabricated result ("I used this and my deployment time dropped 40%"). Instead, write a general, honestly-framed takeaway grounded in the session content: what shifted in how the user *thinks* about the problem, not a specific quantified result they never gave you. If the user later provides a real number or outcome, swap it in.

### Example 3: User says "I like the previous version" with no other detail

This means: discard the most recent draft entirely, restore the prior one verbatim, and stop there. Do not ask "which part did you like" — "previous version" is unambiguous. Only ask follow-up questions if multiple prior versions exist and it's unclear which one they mean.

### Example 4: Vague dissatisfaction ("it doesn't feel good", "doesn't sound like me")

Don't silently guess-and-redraft once. Ask one quick clarifying question (cliché? wrong tone? wrong energy?) OR — if the user just wants to see options — offer 3-4 short rewrites of that section in different voices (direct, conversational, punchy, reflective) and let them choose. This was the fastest path to a result the user actually liked.

### Example 5: Tone change request ("make it professional, no emojis")

Apply Variant B rules above. Search the web for current LinkedIn best practices if it's been a while since you last checked (algorithm/format norms shift — emoji density and hashtag conventions in particular have moved over time), and adjust accordingly rather than assuming stale defaults.
