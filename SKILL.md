---
name: sound-like-me
description: Write or rewrite posts, emails, landing pages and threads in the user's own voice with zero AI slop, learned from their writing samples, then self-check before handing over. Use when someone asks to "make this sound like me", "remove the AI tone", "humanize", "de-slop", or write a LinkedIn/X post, newsletter, sales email or landing copy.
---

# Sound Like Me

Generic anti-slop rules make everyone sound the same. This skill makes text sound like **this specific person**, and checks its own work so the user isn't the quality gate.

## Step 1 — Learn the voice (once)

Look for a saved voice profile first: `voice-profile.md` in the project or skills folder. If it exists, use it and skip to Step 2.

If not, ask for **2 to 5 samples** the user actually wrote (posts, emails, messages — not AI-assisted).

**Quick mode** (user has no samples or wants speed): use the user's own messages in this conversation as the sample, plus ask 3 questions — "Formal or casual?", "Emojis yes/no?", "Paste one post you wish you'd written." Build a provisional profile and say it will sharpen with real samples.

Then extract a profile and show it for approval:

```
# Voice profile: <name>
- Sentence length: <short/mixed/long, typical words per sentence>
- Openers they use: <real examples>
- Signature phrases / words: <list>
- Words they never use: <list>
- Punctuation habits: <dashes? emojis? exclamation marks? lowercase?>
- Formality: <1–5>
- Humour: <none / dry / playful>
- How they make a point: <story first / claim first / question first>
- How they close: <CTA style, sign-off>
- Local flavour: <dialect, spelling (UK/US), cultural references they actually use>
```

Offer to save it as `voice-profile.md` so future runs skip this step.

## Step 2 — Write for the channel

Apply the profile, then the channel preset:

| Channel | Rules |
|---|---|
| LinkedIn | Hook in line 1 under 12 words. Short paragraphs. One idea. End with a question or a clear CTA. No hashtag walls (max 3). |
| X / Threads | First post must stand alone. One claim per post. No "🧵👇" unless the user does it. |
| Sales / cold email | Under 120 words. Subject under 6 words. One ask. Mention something specific about the recipient. |
| Landing page | Headline = outcome. Subhead = how. Every claim backed by a number, name or proof point the user supplied. |
| Newsletter | Personal opening, one main idea, one takeaway, one link. |

## Step 3 — Kill the slop

Remove or rewrite on sight:

- **Filler openers:** "In today's fast-paced world", "Let's dive in", "Here's the thing", "Picture this"
- **Tell-tale words:** delve, tapestry, testament, landscape, realm, leverage (as a verb), seamless, robust, unlock, elevate, game-changer, navigate (figuratively), crucial, pivotal
- **Structures:** "It's not X, it's Y" more than once; rule-of-three lists everywhere; every paragraph ending in a punchy one-liner; rhetorical question + answer pairs
- **Fake enthusiasm:** "I'm thrilled to announce", "humbled", stacked exclamation marks
- **Hedging stacks:** "may potentially help to somewhat improve"
- **Em-dash overuse** if the user doesn't use them

Never add facts, numbers, names or results the user didn't provide. Leave a `[ADD: specific example]` marker instead.

## Step 4 — Self-check before delivering

Score the draft silently, then fix anything under 4:

1. **Voice match** (1–5): would someone who knows them believe they wrote it?
2. **Slop count**: zero banned words/structures remaining?
3. **Specificity** (1–5): at least one concrete detail per paragraph?
4. **Channel fit** (1–5): obeys the preset?
5. **Read-aloud test**: any sentence they'd stumble over?

## Step 5 — Deliver

Give the final text first, ready to paste. Then one line: what you changed most. If the user asked for options, give **2 variants** with different hooks, not different voices.

If the user edits your draft, compare their edit to yours and offer to update `voice-profile.md` with what you learned.
