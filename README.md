<p align="center">
  <img src="assets/banner.png" alt="sound-like-me: posts and emails in your own voice, without the AI tone" width="100%">
</p>

<h1 align="center">✍️ sound-like-me</h1>

<p align="center">
  <b>Posts, emails and captions that sound like you wrote them, because it learns how you write.</b><br>
  Free, open source, one line to install. Works with Claude, Codex, Cursor, OpenCode, Antigravity and more.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use-cases">Use cases</a> ·
  <a href="#modes">Modes</a> ·
  <a href="examples/linkedin-post.md">Full example</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Why this exists

AI writing has a sound. "Thrilled to announce." "In today's fast-paced world." Three hype words per sentence and a rocket emoji. People now spot it in a second, and when they do, they stop reading and start doubting the person who sent it.

Most "humanizer" prompts swap a few words and leave you sounding like everyone else who used the same prompt. This skill does two things instead: it learns how **you** write from a few samples, and it checks every draft against a list of AI tells before you see it. It never adds facts you didn't give it.

## See it work

<p align="center"><img src="assets/demo.png" alt="Example: a generic AI LinkedIn post rewritten in the founder's own voice" width="100%"></p>

**Before (generic AI):**

> 🚀 I'm thrilled to announce that after months of hard work, we've officially launched our new booking tool! In today's fast-paced world, small businesses need seamless solutions to navigate the ever-evolving landscape of customer expectations.

**After (in the founder's voice, LinkedIn preset):**

> We launched our booking tool this week.
>
> Small businesses don't need "seamless solutions". They need customers to book without waiting for someone to pick up the phone.
>
> Now they can book from a link. [ADD: one real result from the first week]

```
What changed: cut every hype word and all 7 hashtags, kept short lines and a plain
opening, left a marker where a real result should go instead of inventing one.
```

👉 Read the [full LinkedIn example](examples/linkedin-post.md) and the [cold email example](examples/cold-email.md).

## Install

**One line (Mac, Linux, WSL).** Installs into every AI tool it finds on your computer:

```bash
curl -fsSL https://raw.githubusercontent.com/tobidcoder/sound-like-me/main/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/tobidcoder/sound-like-me/main/install.ps1 | iex
```

**With the skills CLI** (works with 40+ AI coding tools):

```bash
npx skills add tobidcoder/sound-like-me
```

Restart your AI tool after installing.

<details>
<summary><b>Install by hand, tool by tool</b></summary>

Download the skill folder once:

```bash
git clone https://github.com/tobidcoder/sound-like-me /tmp/sound-like-me
```

Then copy `skills/sound-like-me` into your tool's skills folder:

| Tool | For all your projects | For one project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.codex/skills/` or `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` or `.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.agents/skills/` |
| Windsurf | `~/.codeium/windsurf/skills/` | `.windsurf/skills/` |

Example for Claude Code:

```bash
mkdir -p ~/.claude/skills && cp -R /tmp/sound-like-me/skills/sound-like-me ~/.claude/skills/
```

**Claude.ai (web and desktop):** download [sound-like-me.zip](https://github.com/tobidcoder/sound-like-me/releases/latest/download/sound-like-me.zip) and upload it under **Settings → Capabilities → Skills**.

**ChatGPT, Gemini or any other chat AI:** open [`skills/sound-like-me/SKILL.md`](skills/sound-like-me/SKILL.md), copy all of it, and paste it into a Project's instructions (or the start of a chat). Then say "Make this sound like me: …".

</details>

## How to use it

You don't need a command. Just ask:

```
Learn my voice from these: <paste 2 to 5 things you wrote>
Make this sound like me: <draft>
Write a LinkedIn post about <topic>
```

| Tool | You can also type |
|---|---|
| Claude Code | `/sound-like-me` |
| Codex | `$sound-like-me` |
| Cursor, OpenCode, Antigravity, Gemini CLI | "use sound-like-me" |

Teach it your voice once. If your tool can write files, it saves `voice-profile.md` so you skip that step next time.

## Use cases

- 🚀 **Founders:** turn launch notes into a LinkedIn post that sounds like you, not a press release.
- 🧑‍💻 **Freelancers:** write proposals and pitch emails that start with the client's problem, not your bio.
- 💼 **Job seekers:** a cover letter that doesn't open with "I am writing to apply".
- 📣 **Marketers:** landing page and newsletter copy with every hype word removed and every claim backed by something you supplied.
- 📧 **Sales:** cold emails under 120 words with one specific line about the recipient and one small ask.
- 🔁 **Follow-ups:** a follow-up that adds something new instead of "just checking in".
- 💬 **Small businesses:** WhatsApp broadcasts that read like a message from a person, not a flyer.
- 🎧 **Support teams:** replies that sound like your team on a good day, not a template.
- 🎥 **Creators:** Instagram captions, X threads and YouTube or TikTok descriptions in the same voice as your videos.
- 🌍 **Non-native English writers:** clear English that keeps your spelling, dialect and expressions instead of flattening them into American English.
- 🧹 **Already have a draft:** "just remove the AI tone" changes only the AI tells and nothing else.
- 🎙️ **Voice notes:** paste a messy transcript and get a finished post in your own words.

## Modes

| Say | You get |
|---|---|
| "Learn my voice from these: …" | A voice profile from 2 to 5 samples, shown for you to correct, then saved |
| "Make it sound human" (no samples) | Quick mode: 3 questions, a provisional profile, then the rewrite |
| "Make this sound like me: …" | Same meaning, your voice, no AI tells |
| "Write a post from these notes: …" | Rough notes or a voice-note transcript turned into finished text |
| "Give me two versions" | Two drafts with different hooks, same voice |
| "Just remove the AI tone" | Only the AI tells removed. Nothing else changes |
| "Show me what you changed" | A before → after list of each change and why |

## What you get

- **Final text first**, ready to paste, with no preamble
- A one-line **What changed** so you know what it did
- **Channel presets** for LinkedIn, X threads, Instagram, YouTube and TikTok descriptions, WhatsApp broadcasts, cold and follow-up emails, proposals, cover letters, newsletters and landing pages
- A **self-check** on voice match, AI tells, specificity, channel fit, read-aloud and facts before you see the draft
- `[ADD: …]` **markers** wherever a real number, name or result should go, instead of made-up ones
- A **voice profile** you can save, edit and reuse, which learns from your edits when you say yes

## FAQ

**Is it free?** Yes. MIT licensed. No account, no API key, no tracking.

**Does it send my writing anywhere?** No. The skill is a text file of instructions. Your samples and drafts stay in your normal AI chat, and the voice profile is saved only on your computer if you choose to save it.

**Does it work in ChatGPT?** Yes. Paste `SKILL.md` into a Project's instructions or the start of a chat (see the install section). Paste the slop list from `references/slop-list.md` too if you want the full check.

**Will it make things up?** It's told never to add facts, numbers, names, quotes or results you didn't give it. Where a real detail would help, it leaves an `[ADD: …]` marker for you to fill.

**Does it work in other languages?** Yes. It writes in the language and spelling you use, including UK or US English, Nigerian English, Pidgin and mixes of languages. It won't "correct" your English into American English unless you ask.

**Will it make everyone sound the same?** No. That's the problem it's built to avoid. It copies your habits from your samples, and if you really do say "crucial", it keeps it.

## More free founder skills

- 🔥 [grill-my-idea](https://github.com/tobidcoder/grill-my-idea): an investor, a customer and a CTO question your idea, then score it.
- 📡 [market-pulse](https://github.com/tobidcoder/market-pulse): what people said about any topic in the last 30 days. No API keys.
- 🔁 [handoff-pro](https://github.com/tobidcoder/handoff-pro): never lose a long AI session again.
- ✂️ [lean-mode](https://github.com/tobidcoder/lean-mode): shorter answers that never cut code, numbers or warnings.

## Help it reach more founders

If it saved you from posting something that sounded like a robot, a ⭐ helps other founders find it. Sharing it with one friend who writes a lot helps even more.

Found a bug or want a new channel preset? [Open an issue](https://github.com/tobidcoder/sound-like-me/issues).

## License

[MIT](LICENSE) · Made by [Tobiloba Odejinmi](https://tobilobaodejinmi.com)
