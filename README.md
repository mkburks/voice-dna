# Voice DNA

**A Claude skill that interviews you, learns how you actually talk, and then writes like you. Not like a press release.**

![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757) ![License: MIT](https://img.shields.io/badge/License-MIT-green)

AI drafts usually sound like nobody. Voice DNA fixes that by building a written profile of your voice from real samples, then checking every draft against it.

## What it does

| Mode | Trigger | Result |
|---|---|---|
| **Build** | "Interview me" / "Learn my voice" | A 5-round interview, then a saved Voice DNA Profile |
| **Write** | "Write a LinkedIn post about X in my voice" | A draft that passes your personal checklist |
| **Tune** | "That doesn't sound like me" | Your edits turned into new rules in the profile |

## How the interview works

1. **Samples:** your best writing, your casual messages, and one "bad day" sample to avoid.
2. **Context:** your reader, your platforms, the reaction you want.
3. **Story prompts:** "Tell me about a plan that blew up." Spoken answers show your real rhythm.
4. **Preferences:** signature phrases, banned words, humor type, emoji rules.
5. **Contrast test:** three versions of one paragraph. Your critique gives the sharpest data.

The skill then measures 11 dimensions, from average sentence length to punctuation habits, and writes a profile with:

- your voice in one line
- core traits backed by real quotes
- rhythm rules with numbers
- a banned list
- per-channel adjustments
- a yes/no checklist that runs on every draft

See [`examples/sample-profile.md`](examples/sample-profile.md) for a finished profile.

## Install

**Claude.ai / Claude app**
1. Download this repo as a zip, or zip the `skills/voice-dna` folder.
2. Upload it in your Claude skills settings.
3. Say: *"Interview me and learn my voice."*

**Claude Code**
```bash
git clone https://github.com/myblackguard/voice-dna.git
cp -r voice-dna/skills/voice-dna ~/.claude/skills/
```
Claude Code saves your profile as `VOICE_DNA.md` in the project root.

## Repo layout
```
skills/voice-dna/
  SKILL.md                      # the protocol Claude follows
  references/profile-template.md
examples/
  sample-profile.md             # a fictional, finished profile
```

## Design choices

- **One question at a time.** Long forms get skipped answers. Chats get real ones.
- **Raw input only.** The skill never fixes your grammar mid-interview. Your quirks are the data.
- **Profiles are portable.** They save as a doc, a file, or a pasted block, so they work in any Claude setup.
- **The checklist is the enforcement.** Every draft gets checked before you see it.

## Built by

**Michael Burks Jr.** I build AI agents, Claude skills, and operator dashboards for small businesses.
More work: [github.com/myblackguard](https://github.com/myblackguard)

What would you write more of if every draft already sounded like you?
