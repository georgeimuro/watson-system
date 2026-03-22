# Watson — Personal Intelligence System

A modular personal productivity and intelligence system built around Claude Code. Give this file to Claude and it'll help you build your own version.

Watson was built by a college student to solve real problems: staying on top of coursework, controlling attention, learning languages, tracking health, and following through on commitments. Everything runs locally on a Mac. Privacy-first.

**This system is modular. You don't need everything. Start with what solves your biggest problem.**

---

## Modules

### 1. Voice Language Tutor
Real-time voice conversations with AI tutors who correct you in real time and generate flashcards.

- **Languages:** Spanish, Japanese, Arabic, Russian, French, Korean, English, Chinese
- Real-time voice via Gemini Live API
- Post-session audio review (Opus recording analyzed by AI)
- Spaced repetition cards (FSRS algorithm) built into the app
- Weakness tracking across sessions
- Per-language level assessment — tutor naturally gauges your level in first session
- Session debrief with pronunciation analysis

**Setup:** Open https://georgeimuro.github.io/watson-tutor/, get a free Gemini API key at https://aistudio.google.com/apikey, paste it in settings, pick a language, start talking.

**Flashcard pipeline (optional, uses Claude Code):** After a session, tell Claude "make my cards" — it reads the review, generates Anki cards with audio pronunciation, etymology, and mnemonics, pushes them to Anki via AnkiConnect.

---

### 2. Morning Dashboard
An HTML page that shows at wake-up with everything you need for the day.

- Today's priorities and action items
- School/work emails that need replies
- Personal messages
- Accountability report (what you committed to vs what you did)
- Literary quotes
- Intelligence Brief (weekly news digest — see below)
- Two-phase flow: briefing first, then study session on button click

**How it works:** Overnight cron job gathers data → generates JSON → morning cron opens dashboard in fullscreen. macOS `pmset` wakes the computer.

---

### 3. Intelligence Brief (Weekly News Digest)
An automated weekly brief that surfaces what the attention economy buries.

- Pulls from 11 RSS sources (AP, BBC, NPR, Al Jazeera, Guardian, Reuters, WHO, ReliefWeb, Nature, Science, Ars Technica)
- Claude CLI analyzes and produces structured brief:
  - **Les Misérables** — high human impact, low media coverage stories
  - **Science & Discovery** — breakthroughs and papers
  - **Political Landscape** — structural shifts (not daily drama), left/right blindspots
  - **Roots** — persistent monitoring of regions you care about
  - **Reading & Listening** — book and podcast episode recommendations tied to current events
- Challenge section: names specific thinkers who argue against your likely position, steelmans their argument
- Embedded directly in morning dashboard behind a button
- Also saved as markdown in Obsidian vault (syncs to phone)

**Cost:** Zero. Uses Claude CLI (Pro plan) and free RSS feeds.

---

### 4. YouTube Attention Control
Replace YouTube's algorithmic homepage with a curated subscription deck.

**Watson YouTube Extension (custom Chrome extension):**
- Replaces homepage with multi-column deck of your subscription groups
- Groups managed via popup (create, edit, add channels by URL)
- RSS-based — no API key, no auth needed
- Shorts automatically filtered out
- Watson dark theme
- Compatible with Unhook extension

**Also recommended:**
- **Unhook** (Chrome extension) — removes recommendations, shorts, trending
- **PocketTube** or **Groupify** — alternative subscription grouping if you prefer existing extensions

---

### 5. Habitica Gamification
Gamified daily routine tracking connected to Watson's data.

- Dailies: morning ritual, study blocks, gym, evening wind-down, sleep targets
- Positive habits: bonus study blocks, running, family calls, reading intelligence brief
- Negative habits: snooze, late-night podcasts, YouTube algorithm, skipped Anki
- Rewards: movie night, new book
- Can be auto-scored by Watson (AnkiConnect verification, screen time data)

**Setup:** Create account at habitica.com, get API credentials from Settings → API. Watson creates all tasks via the Habitica API.

---

### 6. Data Scraping Pipeline (The Irregulars)
Automated scrapers that pull data from school platforms.

- LMS platforms (Canvas, Moodle, Blackboard) — scores, due dates, materials
- Lecture recording platforms (Panopto) — transcripts, AI summaries
- Homework platforms (Mastering Chemistry, etc.) — scores, wrong answers
- Email (Outlook, Gmail) — announcements, deadlines
- Uses Playwright (headless browser automation)
- Key lesson: always check for APIs before scraping HTML

---

### 7. Accountability System (Moriarty)
Compares what you said you'd do vs what you actually did.

- Reads calendar, stated intentions, screen capture data
- Generates gap report: "You planned biology 2-5pm. You studied 2-3:15, then spent 1:45 in Terminal."
- No judgment. Just facts. Self-awareness is the goal.

---

### 8. Screen + Audio Capture (Sam)
Continuous capture of screen content and audio using Screenpipe (open source).

- OCR of screen content, audio transcription via Whisper
- Searchable database of everything you see and hear
- Feeds Moriarty with activity data
- API at localhost:3030

---

### 9. Voice Inbox (Apple Watch)
Record voice memos on Apple Watch → Watson transcribes and categorizes.

- Record a memo on your wrist about anything
- Syncs to Mac via iCloud
- Watson script finds new memos, transcribes them, categorizes:
  - **Action** — things to do (email professor, submit assignment)
  - **Research** — things to look up (how does AlphaFold work)
  - **Content** — things to consume (book recommendation, podcast)
  - **Note** — things to remember
- Also works with Apple Reminders as fallback ("Hey Siri, add to Watson Inbox...")

---

### 10. Semantic Memory (Vik / OpenViking)
Context database that indexes all your data for semantic search.

- Ingests text, JSON, PDFs, transcripts
- Vector embeddings for meaning-based search
- Cross-domain queries: "How does my sleep affect study performance?"
- Keeps token usage low with tiered loading

---

### 11. Study Engine
Adaptive study system using all the data above.

- Gap analysis from assignment scores and review performance
- Anki card generation with etymology, mnemonics, audio
- Cross-course pattern recognition
- Pre-generated teaching content

---

## Daily Routine (Example — Customize to Your Life)

### Morning
```
5:30  Wake → water → cold shower (2-3 min, Huberman protocol)
5:40  Skincare + SPF + vitamins
5:50  Study Block 1 (90 min, hardest material, no caffeine yet)
7:00  Caffeine OK (90 min delay)
7:20  NSDR or break (10 min, non-sleep deep rest)
7:30  Walk to class/work (outdoor light = circadian protocol)
```

### Evening
```
8:00  Wind-down. Phone on DND. No new content.
8:30  Sauna / exercise / shower
9:00  Night routine (skincare, floss)
9:15  Read physical book (20-25 min)
9:45  Lights out
```

These are based on Huberman Lab protocols. Adjust times to your schedule.

---

## How to Start

### First Conversation with Claude
1. Tell Claude what problems you're trying to solve
2. Pick ONE module to start with (Watson Tutor is easiest)
3. Ask about privacy comfort level:
   - **Minimal:** Voice tutor + flashcards only
   - **Standard:** Add scrapers, dashboard, Anki pipeline
   - **Full:** Everything including Screenpipe, Moriarty, Habitica
4. Get it working before adding more

### Requirements
- Mac (scripts assume macOS — can adapt for Linux)
- Claude Code (Pro plan recommended)
- Python 3
- Anki + AnkiConnect (if using flashcard pipeline)
- Free Gemini API key (for voice tutor)

### Principles
- **Privacy first.** Everything local unless you opt into cloud.
- **Build incrementally.** One module at a time.
- **Finish before starting.** Get each piece working before the next.
- **Research before building.** Search for existing tools first.
- **Your data is yours.** Never sent externally without permission.

---

## The Long Game

This system compounds. Start now as a student — by the time you're studying for the MCAT/LSAT/boards, Watson has years of data on YOUR patterns, YOUR weak points, YOUR optimal study times. That's not generic test prep. That's personalized intelligence built from your own history.

Every module you add makes every other module smarter. The scraper feeds the study engine. The study engine feeds the flashcards. The flashcards feed Moriarty's accountability data. Moriarty feeds the morning dashboard. The dashboard feeds your decisions. Your decisions generate more data.

Start simple. Let it grow.

---

*Built with Claude Code. Open source. Shared with friends.*
