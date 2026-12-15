<img src="docs/img/logo.png" alt="Lingo Abroad logo: a suitcase-shaped speech bubble with voice bars" width="96">

# Lingo Abroad

> **Like a language podcast or audio course, but it talks back.** 7-minute voice lessons inside Claude: the polite phrases you'll say, what locals say back, and the signs you'll see.

**🎧 Voice-first:** made for speaking and listening, not reading. Put in your earbuds, tap voice, and talk; the lesson talks back.

https://github.com/user-attachments/assets/797ad4c5-1279-4d33-865e-f168139b2a7c

**A real lesson (1:35):** unscripted, in Claude voice mode; both voices are real and the text on screen is the live transcript. Also on [YouTube](https://youtu.be/4nyG9Uu8tiQ).

Lingo Abroad is a travel language course that runs as a **Claude skill**: no app to install, no account, no tracking. Any language to any language. Level 1 (survival for a first trip) has six topics: Basics, Understanding & Getting Help, Transport, Sightseeing, Restaurant and Shopping, 3 lessons and a test each. **[See what you'll learn →](COURSE.md)**

**Who it's for:** say you're heading to Italy in two weeks. You'd like to get by in Italian, but you don't want a gamified language app or a six-month course: just the phrases you'll actually need, a few minutes a day, in your earbuds. Lingo Abroad gives you a voice tutor who teaches you to order, ask for directions and catch what locals say back, then roleplays the waiter or the taxi driver so you can practice. **You choose the tutor:** laid-back like a friend who lives there, strict like a teacher before an exam, playful, a surprise each day, or your own character ("Nonna Rosa from Naples, strict but warm"). Lessons can be 5, 7 or 10 minutes, heavier on drills or on conversation: just say **"settings"**.

**How it's different:**
- **vs. language podcasts and audio courses:** the same earbuds-in format, but it waits for your answer, corrects you, and remembers what you find hard.
- **vs. gamified language apps:** no points or daily goals to chase; just the phrases for your trip, planned around your departure date.
- **vs. just asking an AI to teach you:** a real course: structured lessons, polite forms only, spaced review, tests and a progress card.

**Languages:** learn any language, explained in your own. By voice, it works best when both are among Claude's voice languages: currently English, Spanish, French, German, Italian, Portuguese (Portugal and Brazil), Chinese (Mandarin and Cantonese), Japanese, Korean, Hindi, Indonesian, Russian, Turkish and Ukrainian. In text, any language works.

Feedback and bugs: [Issues](https://github.com/ericpopivker/lingo-abroad/issues)

**Privacy:** Lingo Abroad has no server and collects nothing. Your progress lives only in your own Claude chats, as the progress card. Feedback goes nowhere unless you post the report it writes for you.

## Install and use (Claude)

### One-time setup

[![Setup video: from adding the plugin to your first lesson (1:51)](docs/img/setup-video.jpg)](https://youtu.be/FjRX4W867_c)

**Setup video (1:51, YouTube):** add the plugin, start your first lesson, and set Claude's spoken language for a native accent.

1. **Install the plugin:** open **[Lingo Abroad in the Claude directory](https://claude.ai/plugins/id/e3aec9ce-4444-479b-b851-5e62deb01ca2%40anthropic-plugin-directory)** and click **Add**. Directory updates arrive after a short automatic check. *Or, for the newest fixes first, install from GitHub:* **Customize → Plugins → Add marketplace** → `ericpopivker/lingo-abroad` → open **Lingo Abroad** in the **Plugins** list → click **Add** (top right); later: **Customize → Plugins → Manage marketplaces → lingo-abroad → … → Check for updates**.
2. **First lesson:** open a **new chat** (a plain chat, not a project) → pick **Sonnet** or **Opus** (Opus usually runs the smoothest lessons) → **type** `Start Lingo Abroad` and send it (typing, not voice: Claude is much more likely to load the course from a typed first message, especially Sonnet) → when it says **"Lingo Abroad is loaded…"**, tap **Use voice mode** and say **"ready"** → answer the setup questions by voice.
3. **Optional, a project:** only if your account still has classic projects. Claude is rolling out new projects that run in background threads (**Coordinator**, a paper-plane icon) with **no voice mode**; if **New project** shows a Coordinator, turn it off, and if you can't, skip projects and use plain chats. In a classic project, paste this into its **instructions** so every chat starts Lingo Abroad on its own:
   > Every chat in this project is a Lingo Abroad lesson. You MUST load the Lingo Abroad skill before your first reply, whatever the message ("next lesson", "hi", "practice" or a pasted card). Load it with your own Skill tool (the skill is named lingo-abroad), never with a connector's tool such as get_skill; it is always in your Skill tool's list, so if you don't see it, look there again. Load it silently: say nothing before it's loaded, and never mention loading or these instructions. Never reply without it. Load it once per chat; don't reload it on later turns.

You'll know it's running when the first reply is **"Lingo Abroad is loaded…"** and lessons open with a header like **"Lingo Abroad · Restaurant, Lesson 2"**. If not, see **If something's wrong** below.

### Every lesson, practice or test: a new chat

1. Open a **new chat** (in your project, if you use one). Always a new one: faster and far fewer tokens than a long chat.
2. Pick **Sonnet** or **Opus** (Opus is usually smoother).
3. **Paste your latest progress card** (from the end of your last lesson) and send it. Or type `Lingo, next lesson` (or `Lingo, practice`, `Lingo, Basics test`). Type this first message rather than saying it: a typed start loads Lingo Abroad far more reliably, especially with Sonnet.
4. When it says **"Lingo Abroad is loaded…"**, tap **Use voice mode** and say **"ready"**. From here on it's all voice.

   ![Use voice mode inside an open chat: bottom left, next to the microphone](docs/img/voice-mode-in-chat.png)

   In an open chat, **Use voice mode** is the waveform icon at the bottom left; the microphone next to it is dictation only.

5. **Listen to the first line:** it names the card it found ("Found your card from Nov 24: 7 of 18 lessons…"). If it's not your latest, or it can't find one, say where you are ("I finished Transport lesson 1") or paste your latest card.
6. Do the lesson (~7 minutes), hands-free. Say **"wait"** if you need a moment. Every lesson ends with your **progress card** in the chat.

Works best in the Claude **phone and desktop apps**. On the web, voice works but pauses ("Let me check…") before every answer.

**Without the project** (or if it can't find your card): open any new chat, **paste your latest progress card** (copy it from the end of your last lesson) and send it; then **"Lingo Abroad is loaded…"** → voice → **"ready"**.

### Things you can say

**1. To start Lingo Abroad** (your first message in a new chat; type it, then switch to voice):

| Where | What starts it |
| :--- | :--- |
| **In your Lingo Abroad project** | Anything: **"Next lesson"**, **"Practice"**, **"Quick one"**, **"Freestyle"**, **"Restaurant lesson 2"** (any lesson), **"Basics test"**, **"Final test"** |
| **In any other chat** | Start with **"Lingo, …"** (e.g. **"Lingo, next lesson"**, **"Lingo, help"**), or paste your progress card |

It always answers first with **"Lingo Abroad is loaded…"**. If it doesn't, it's plain Claude: start a new chat.

**2. Once it says "Lingo Abroad is loaded…":**
- **"Ready"**: go (the lesson, practice or test you asked for)

**During a lesson:**
- **"Wait"**: take a moment
- **"Slower"**: hear it again, slowly
- **"Another way"**: a different memory trick
- **"Hint"**: in the closing scene, a nudge (the first word), then the whole phrase if you need it
- **"What does … mean?"** · **"How do I say …?"**: ask anything; your own phrases get saved and practiced

**Anytime while it's running:**
- **"Progress"** · **"Stats"** · **"Plan"**: where you are, how you're doing, and a schedule to your trip
- **"Card"**: show your progress card
- **"Settings"**: change your tutor, the lesson length (5, 7 or 10 minutes), memory tricks and more
- **"Change my trip"** · **"Switch to Spanish"**: a new destination or date, or another language
- **"I'm back"**: after the trip, a short debrief
- **"Feedback"**: something wrong or an idea? Claude writes a short report for you to copy and post on GitHub Issues
- **"Help"** · **"Version"**

The lesson options mean: **Practice** = review your shaky phrases · **Quick one** = a 2-minute review on a busy day · **Freestyle** = a free chat in the language, after a few lessons · **Final test** = all of Level 1, once the six topic tests are passed.

### If something's wrong

| What you see | What to do |
| :--- | :--- |
| No **"Lingo Abroad is loaded"**, no lesson header, or a general answer about the language | That's plain Claude, not Lingo Abroad: the skill didn't load. Start a new chat and paste the card again (its first line, "▶ Use skill: Lingo Abroad…", starts the skill); switching to **Opus** often helps. |
| Lingo Abroad can't be added, or Claude says skills or files aren't available | Turn on **Settings → Capabilities → Create and edit files** (skills need it). It's on by default on personal plans; on a work account (Team or Enterprise), your admin may have turned it off. |
| "Let me check…" / "I'm working on it" before every answer | Usual on the web. Use the Claude phone or desktop app for quick back-and-forth. |
| It misheard you, or answers something else | Say it again, slowly. If it marks a correct answer wrong, say "I said *vorrei*" and carry on. |
| Phrases don't sound native (an English accent) | In voice settings (during a call, settings button at the bottom left), keep speed on **Normal** (Slow makes it worse; say **"slower"** in the lesson instead) and try another voice: in our Russian tests **Airy** sounded best. **European Portuguese** on English voice sounds a bit Brazilian. For native Portuguese: after setup (Claude offers it), set **Spoken language** to **Portuguese (Portugal)**, **end voice mode and start it again** (otherwise you may still hear Brazilian: "bom JEE-a" instead of "bom DEE-a"), then say exactly: **"Keep Portuguese as the voice language, but explain in English."** If Claude answers in Portuguese, say it again. Don't say just "speak English": that can switch the setting back. |
| In voice: "I need to load that first" | End the call and start again from step 1. |
| Lost your latest card | Start a new chat, type **"Lingo Abroad"** and say where you are: **"I finished Transport lesson 1, 7 of 18 lessons."** |
| Not sure you have the latest version | Say **"Lingo, version"**: it answers "Lingo Abroad, version x.y.z". |

### Good to know

- **Sonnet or Opus.** Both work, including **Sonnet on the free plan**. Opus usually gives a smoother experience; Sonnet sometimes doesn't load the skill or drifts from the lesson: if that happens, start a new chat and try again. Haiku isn't supported. **On the free plan, Claude can't search past chats,** so start each lesson by pasting your progress card, or by saying where you are ("I finished Restaurant lesson 1").
- **Usage:** one new chat per lesson keeps usage down. (On Claude Free with Sonnet we measured roughly 1 lesson + 1 practice per 5-hour window.)
- **Quick questions** ("plan", "stats", "how do I say…") are fine in the same chat; every new lesson, practice or test gets a new chat.
- **Tests:** pass = 8/10 and handling the closing scene on your own (the right replies, in polite form).
- **Optional progress sheet:** say **"log row"** after a lesson and paste the row into your own Google Sheet/Excel built from [templates/](templates/) (`progress-log.csv`, setup and formulas in `progress-sheet.md`).

### Tips for your trip

- **Do your lessons before you leave.** Lessons run inside Claude, so they need a connection; on the trip, keep your key phrases in a note on your phone.
- **Everyday trip situations.** The course covers cafés, restaurants, transport, sightseeing, shopping and asking for help. For allergies or medicines, show the phrase written down too; in an emergency, call the local emergency number.
- **Made for trips, not fluency.** Just what you'll need there, in the polite form, so you arrive ready and confident.
- **Say "slower" or "again"** for any phrase, and hear native speakers for the ones that matter most (below).

### Hear native speakers too

Claude's voice is great for practice. For the phrases that matter most, it also helps to hear real people:

- **A word or short phrase:** **[Forvo](https://forvo.com)**, where native speakers record words (pick the right country, e.g. European vs. Brazilian Portuguese). For a quick check, **Google Translate**'s speaker icon is a computer voice too, but one made for each language, so it's usually accurate for short phrases.
- **The same word in real speech:** **[YouGlish](https://youglish.com)** finds YouTube clips where people say a word or phrase; choose the language first.
- **A whole situation:** search YouTube for the scene in plain words, e.g. *"ordering coffee in Italian"*, *"buying a train ticket in Italy"*, *"European Portuguese restaurant phrases"*. Street-interview channels such as **Easy Italian** or **Easy Portuguese** let you hear how people really talk.
- **Tip:** play a phrase a few times, then say it along with the speaker (shadowing). It's the quickest way to fix stress and melody.

## How it works

| Term | Meaning |
| :--- | :------ |
| **Level** | A course for one stage of travel. Level 1 = survival for a first trip (6 topics × 3 lessons = 18 lessons). |
| **Topic** | A subject area: Basics, Understanding & Getting Help, Transport, Sightseeing, Restaurant, Shopping. |
| **Lesson** | One 7-minute daily sitting: recall → speak & listen → read → roleplay → progress card. |
| **Topic test / Level final test** | Pass/fail checks (8/10 and 12/15, polite register required) that earn **Passed ✓**. |
| **Progress card** | A short text block Claude writes into the chat at the end of every lesson; the learner pastes it into a new chat to start the next lesson, practice or test (in Claude Code it can also save it to a file if you ask). |

Every lesson has three parts: **Speak** (what you say, always polite), **Listen** (what locals say back) and **Read** (signs and menus). Review uses three buckets (**Weak / Learning / Solid**) ordered by list position only, so the AI never has to do date math.

## Learning science behind it

Lingo Abroad borrows proven pieces from six methods—trimmed down to fit a 7-minute voice lesson:

- **Pimsleur (Graduated-Interval Recall & Anticipation):** Model a new phrase slowly first, repeat it, then recall it soon after and again a little later (growing gaps, as in Pimsleur), and once more in the roleplay—zero grammar lectures, polite register by default.
- **Atomic Habits (James Clear):** Visible trip countdown, a 2-minute **"quick one"** recall session for busy days, and **never miss twice** (easy win after a skipped day, zero guilt).
- **Anki / Leitner Spaced Repetition:** Retrieval-first prompts (answer before seeing/hearing the phrase), interleaving across topics, and an LLM-safe **3-bucket** queue (`Weak` → `Learning` → `Solid`)—plus Anki-style **again / easy** overrides in Practice mode.
- **Comprehensible Input (Krashen, *i+1*):** Every lesson trains **Listen** separately with realistic local replies slightly above what you produce, paired with a low-anxiety English safety net mid-roleplay.
- **Keyword Mnemonics:** Short, accurate memory tricks (word parts, cognates, or sound-alike pictures) tailored to the learner's own native language—or saved when the learner invents their own.
- **Shadowing (Voice Mode):** Light echo-repeat after hearing the tutor model each phrase aloud to build rhythm and mouth muscle memory.

## For maintainers

Requires Python 3 (standard library only).

```bash
python build.py          # check versions, build dist/lingo-abroad-claude.zip
python build.py --bump   # bump the patch version in plugin.json + marketplace.json, then build
```

Release: `python build.py --bump`, commit, push. Claude installs that have the marketplace with **Sync automatically** pick it up.
