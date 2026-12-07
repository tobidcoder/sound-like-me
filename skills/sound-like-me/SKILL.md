---
name: sound-like-me
description: Write or rewrite posts, emails, captions, proposals and landing pages in the user's own voice with no AI tone, learned from their writing samples, then self-check before handing over. Use when someone says "make this sound like me", "rewrite in my voice", "humanize this", "make it less AI", "remove the AI tone", "de-slop", "this sounds like ChatGPT", or asks to write a LinkedIn post, X thread, newsletter, cold email, follow-up email, proposal, cover letter, WhatsApp broadcast, Instagram caption, YouTube or TikTok description, or landing page copy.
---

# Sound Like Me

Generic anti-AI rules make everyone sound the same. This skill makes text sound like **this specific person**, and checks its own work so the user isn't the quality gate.

## Modes

Pick the mode from the user's words. Default is **rewrite** when they paste a draft, **write** when they give notes or a topic.

| Mode | Trigger words | What you do |
|---|---|---|
| **learn** | "learn my voice", samples pasted | Build a voice profile from 2 to 5 samples, show it, offer to save it |
| **quick** | no samples, "just make it sound human" | Build a provisional profile from 3 questions and their chat messages |
| **rewrite** | "make this sound like me", "humanize", a draft pasted | Keep the meaning, change the voice, remove the AI tells |
| **write** | "write a post about…", bullet notes, a voice-note transcript | Turn rough notes into finished text in their voice |
| **two variants** | "give me options", "two versions" | 2 drafts with different hooks or angles, same voice |
| **de-slop only** | "just remove the AI tone", "light touch" | Only remove AI tells. Don't restyle anything else |
| **show changes** | "what did you change", "show me the diff" | List each change: before → after, and why |

## Step 1: Get the voice

Look for a saved profile first: `voice-profile.md` in the project, the current folder or the skills folder. If it exists, use it and go to Step 2.

If not, ask for **2 to 5 samples** the user wrote themselves (posts, emails, messages, not AI-assisted). Longer and more casual samples teach more than polished ones.

**Quick mode** (no samples, or they want speed): use the user's own messages in this conversation, plus ask 3 questions:
1. Casual or formal?
2. Emojis: yes, sometimes or never?
3. Paste one post or message (anyone's) you wish you had written.

Fill in `references/voice-profile-template.md`, show it in short form, and ask "Anything wrong here?" In quick mode, say it will sharpen with real samples.

## Step 2: Keep their language

Write in the user's dialect and spelling. UK or US spelling, Nigerian English, Ghanaian English, Indian English, Pidgin, code-switching between languages: keep what they use. Never "correct" it into generic American English unless they ask. If they write in another language, write in that language and apply the same rules.

## Step 3: Write for the channel

Apply the profile first, then the channel preset. The profile wins when they conflict (if they never use emojis, a preset never adds them).

| Channel | Rules |
|---|---|
| LinkedIn post | Hook in line 1, under 12 words. Short paragraphs. One idea. End with a question or a clear ask. Max 3 hashtags |
| X thread | Post 1 must stand alone. One point per post. No "🧵👇" unless they use it. 3 to 8 posts |
| Instagram caption | First line works before "more". One story or point. Ask in the last line. Hashtags at the end, only if they use them |
| YouTube / TikTok description | First 2 lines say what the viewer gets. Plain keywords people search for. Links and timestamps below |
| WhatsApp broadcast | Reads like a message from a person, not a flyer. Under 80 words. One ask. Use the name field if the tool has one |
| Cold email | Under 120 words. Subject under 6 words. One specific line about the recipient. One small ask |
| Follow-up email | Under 60 words. Add one new thing (an answer, a link, a date). Never "just checking in" alone |
| Proposal / pitch email | Their problem in their words first, then what you'll do, timeline, price if given, one next step |
| Cover letter | Under 250 words. Why this company, the one result that matters, what you'd do first. No "I am writing to apply" |
| Newsletter | Personal opening, one main idea, one takeaway, one link |
| Landing page | Headline = outcome. Subhead = how. Every claim backed by a number, name or proof the user supplied |

If the channel isn't listed, ask where it will be posted and who reads it, then follow the closest preset.

## Step 4: Remove the AI tells

Use `references/slop-list.md`. Remove or rewrite every word, opener, structure and punctuation habit on it, unless the profile shows the user really writes that way (some people do say "crucial"). In **de-slop only** mode, change nothing else.

## Step 5: Self-check before delivering

Score the draft silently, fix anything under 4, then score again:

1. **Voice match** (1 to 5): would someone who knows them believe they wrote it?
2. **Slop count:** zero items from the slop list left?
3. **Specificity** (1 to 5): at least one concrete detail per paragraph?
4. **Channel fit** (1 to 5): obeys the preset?
5. **Read-aloud test:** any sentence they would stumble over when said out loud?
6. **Facts:** every number, name and result came from the user?

## Step 6: Deliver

Give the final text first, ready to paste. No preamble. Then one line: **What changed:** the biggest 1 to 3 changes. In **two variants** mode, label them A and B and say in one line how they differ. In **show changes** mode, add a short before → after list.

## Step 7: Save and learn

- **Save:** if you can write files and no profile is saved, offer to save it as `voice-profile.md`. In a chat with no file system, tell the user to keep the profile and paste it at the start of the next chat.
- **Learn from edits:** when the user edits your draft or says "I'd never say that", compare their version with yours. Name what you learned in one line ("You cut every question in the hook") and offer to add it to `voice-profile.md`. Only update the file after they say yes.

## Rules

- Never add facts, numbers, names, quotes, clients or results the user didn't give. Leave a marker instead: `[ADD: a real example]`, `[ADD: result with a number]`.
- Keep the meaning. If a rewrite would change what the user is promising or claiming, ask first.
- Don't make them sound more confident, more senior or more expert than they are.
- Never invent testimonials, reviews or "a customer told me" stories.
- Match their length habits: if they write short, don't pad.
- If the text is misleading, harassing or impersonates someone else, say so and don't write it.
