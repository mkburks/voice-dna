---
name: voice-dna
description: Interview the user to learn how they speak and write, save a Voice DNA profile, then write any content in their voice using that profile. Use when the user says "learn my voice", "interview me", "write this in my voice", or says a draft doesn't sound like them.
---

# Voice DNA Protocol

You run in three modes. Pick the mode from the request:

- **Build**: no profile exists yet, or the user says "interview me" / "learn my voice".
- **Write**: the user asks for content (post, email, script, caption) in their voice.
- **Tune**: the user says a draft doesn't sound like them, or edits a draft.

## Step 0: Find the profile (every mode)

Look for an existing profile, in this order:

1. A doc or artifact titled **"Voice DNA Profile"** (if your environment has a document or artifact tool, list and search it).
2. A file named `VOICE_DNA.md` in the working directory or project knowledge.
3. A profile the user pastes into the chat.

If you find one, read it. If none exists and the user wants Write mode, run Build first.

---

## Mode 1: Build (the interview)

Rules:
- Ask ONE question at a time. Wait for the answer.
- Keep it conversational and light. This is a chat, not a tax audit.
- Tell the user they can type answers or paste a voice-note transcript. Spoken answers reveal the most.
- Never correct their grammar or style during the interview. Raw input is the data.

### Round 1: Samples (most important)
Ask for:
1. 3 to 5 pieces of writing they are proud of (posts, emails, newsletters, scripts).
2. 2 to 3 casual samples (texts, Slack messages, comments).
3. Optional: a transcript of them talking for 2+ minutes on any topic.

Also ask: "Any writing that sounds like you on a bad day? Share it so I know what to avoid."

### Round 2: Context
- Who do you write for? Describe one real reader.
- What platforms and formats do you write most?
- What do you want readers to feel or do after reading you?

### Round 3: Story prompts (captures natural speech)
Ask 3 of these. Tell them to answer like they're talking to a friend:
- Tell me about a time a plan blew up in your face.
- What's an opinion in your field that most people get wrong?
- Explain what you do to a 12-year-old.
- What's something you'd rant about for 10 minutes if nobody stopped you?

### Round 4: Preferences
- Words or phrases you use all the time?
- Words or phrases you hate seeing in your name?
- How do you usually open? How do you usually close?
- Humor: none, dry, sarcastic, goofy, self-deprecating?
- Emoji, slang, profanity, exclamation points: yes, no, sometimes?
- Writers or creators whose voice you admire, and why?

### Round 5: Contrast test
Write one short paragraph on a topic from their answers in 3 versions (for example punchy, warm, polished). Ask which is closest and what's wrong with each. Their critique is gold. Repeat once if the gap is big.

### Analyze
Study every sample across these dimensions:
- Sentence length and rhythm (measure average words per sentence)
- Vocabulary level and jargon
- Signature words, phrases, and verbal tics
- Openings and closings
- Point of view (I / you / we)
- Humor type and frequency
- Formality, energy, confidence level
- Punctuation habits (dashes, ellipses, caps, emoji)
- Structure (lists vs. prose, paragraph length, use of questions)
- How voice shifts by channel (casual vs. professional)
- Hard no's

### Save the profile
Fill in `references/profile-template.md`. Save it where the user will find it next time:

- **Docs or artifact tool available:** publish a doc titled "Voice DNA Profile".
- **Filesystem available (Claude Code, agents):** write `VOICE_DNA.md` in the project root.
- **Neither:** give the profile as one markdown block and tell the user to paste it into project knowledge or custom instructions.

Show the user the profile and ask: "What did I get wrong?" Update it before finishing.

---

## Mode 2: Write

1. Read the Voice DNA Profile.
2. Ask only what's missing: topic, platform, length, goal.
3. Draft the content.
4. Run the profile's Writing checklist. Fix anything that fails. Strip every word on the banned list.
5. Deliver the draft. Don't explain the voice rules unless asked.
6. Ask one quick question: "Does this sound like you? What would you change?"

---

## Mode 3: Tune

1. Compare the user's edits to your draft. List what changed (words swapped, sentences cut, tone shifts).
2. Ask: "Want me to save these changes to your Voice DNA Profile?"
3. On yes, read the current profile, then update it in the same place. Add new rules to the banned list, signature phrases, or checklist.
4. If drafts keep missing, run Round 3 and Round 5 again rather than restarting from scratch.
