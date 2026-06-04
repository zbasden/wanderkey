# Wanderkey — AI Music Theory Assistant
## Project Summary & Build Specification

---

## What Is Wanderkey?

Wanderkey is a personal AI-powered music theory assistant designed to help piano learners explore, compose, and learn songs by ear. Rather than relying on sheet music or rigid instruction, Aurelia listens to what you play, understands the musical context, and provides real-time theory-informed suggestions — chords, progressions, harmonic insights, and practical next steps — in a conversational way.

The name "Aurelia" is intentional: the assistant should feel like having a knowledgeable musical collaborator at your side, not a textbook.

### The Core Problem It Solves

When learning a song by ear, a player can often find the right melody notes but struggles to add depth — chords, harmonies, left-hand patterns, and structure that transform a simple melody into a full, beautiful rendition. Aurelia bridges that gap by applying music theory knowledge in real time, tailored to whatever the player is working on.

### Primary Use Case

The initial target user is an adult beginner-to-intermediate piano player who:

- Learns songs by ear rather than reading sheet music
- Has a musical idea in their head but lacks the theory vocabulary to execute it
- Wants to create their own cover versions of favorite songs (e.g. a Final Fantasy VII main theme piano cover)
- Needs guidance that is practical, encouraging, and specific — not academic

---

## Core Features

### 1. Pitch Detection & Note Input
The app listens to notes played via microphone or accepts manual input via an on-screen piano keyboard. Detected notes are displayed as a melodic phrase in real time.

### 2. Local Music Theory Engine
Powered by **Tonal.js**, the app analyzes detected notes without requiring an API call:
- Key and scale detection
- Mood classification (major = bright, minor = dark/cinematic)
- Chord suggestions that harmonize with the detected phrase
- Suggested chord progressions based on the identified key

This layer provides instant feedback with zero cost and zero latency.

### 3. Aurelia AI Assistant
When the player wants deeper guidance, they engage Aurelia — the Claude-powered AI layer. Aurelia:
- Receives the detected notes, key context, and full project context
- Provides chord suggestions with explanations of *why* they work
- Suggests progressions with emotional/stylistic context
- Offers practical "what to try next" guidance
- Remembers prior conversations within a project across sessions

Aurelia is intentionally activated on demand (not on every note) to keep costs minimal and interactions meaningful.

### 4. Project System
Users organize their work into **projects** — one per song or composition. Each project is a self-contained musical context that persists across sessions.

A project contains:
- Song name and reference (e.g. "FF7 Main Theme — Nobuo Uematsu")
- Key, tempo, mood, and goals
- Saved melodic phrases
- Saved chord progressions
- Timestamped notes and annotations
- Full Aurelia conversation history

When a user opens a project and asks Aurelia a question, Aurelia receives all of this context automatically — so every suggestion is informed by the history of that specific song, not just the last 30 seconds of playing.

---

## Why This Approach Works

### Two-Tier Intelligence Model
The app uses two layers of intelligence deliberately:

| Layer | Technology | Cost | Latency | Use Case |
|---|---|---|---|---|
| Local theory engine | Tonal.js | Free | Instant | Key detection, chord options, progressions |
| AI assistant | Claude API via Aurelia (Haiku) | ~$0.50/month | 1–3 sec | Deep explanations, creative suggestions, context-aware guidance |

By reserving the AI for meaningful interactions (rather than every note), the app stays responsive and affordable.

### Project Context as a System Prompt
The most important architectural decision in the app is how project context feeds into Aurelia. On every AI request, the project's metadata, saved phrases, progressions, annotations, and prior conversation history are injected into the prompt. This means Aurelia behaves like a collaborator who was in the room for every prior session — not a stateless chatbot.

---

## Tech Stack

### Prototype (Current)
| Concern | Technology | Notes |
|---|---|---|
| Framework | React + Vite | Fast dev experience, browser-native |
| Styling | Tailwind CSS | Utility-first, no design system overhead |
| Music Theory | Tonal.js | Comprehensive JS music theory library |
| Pitch Detection | `pitchy` (planned) | Browser-based pitch detection via Web Audio API |
| AI | Claude API (Haiku) | claude-haiku-4-5 model; cheapest tier, sufficient for suggestions |
| State Management | Zustand | Lightweight, no boilerplate |
| Persistence | localStorage | Sufficient for single-device personal use |
| Hosting | Vercel (free tier) | Zero-config deployment |

### Production Upgrade Path
| Concern | Technology | Notes |
|---|---|---|
| Backend | Next.js API routes | BFF pattern; moves API key off the client |
| Database | Turso (SQLite) or Supabase (PostgreSQL) | Start with Turso; migrate if needed |
| Auth | Clerk or NextAuth | Only needed when adding multi-device sync |
| Pitch Detection | CREPE via TensorFlow.js | Higher accuracy ML-based pitch detection |
| API Key Security | Server-side only | Never exposed to the browser in production |

---

## Project Folder Structure

```
wanderkey/
├── public/
├── src/
│   ├── components/
│   │   ├── PianoRoll/           # Visual note display and keyboard input
│   │   ├── AureliaAssistant/     # AI chat panel
│   │   ├── ChordSuggestions/    # Local theory output cards
│   │   ├── ProjectManager/      # Project list, creation, switching
│   │   └── Controls/            # Record, analyze, clear buttons
│   ├── hooks/
│   │   ├── useMicrophone.js     # Web Audio API + pitch detection
│   │   ├── useMusicTheory.js    # Tonal.js wrapper
│   │   └── useAurelia.js         # Claude API integration + context builder
│   ├── services/
│   │   ├── pitchDetection.js    # Pitchy/CREPE wrapper
│   │   ├── theoryEngine.js      # Key/scale/chord logic
│   │   └── aureliaService.js     # Claude API calls
│   ├── store/
│   │   └── sessionStore.js      # Zustand global state
│   ├── prompts/
│   │   └── aureliaSystem.js      # Aurelia system prompt (versioned here)
│   ├── App.jsx
│   └── main.jsx
├── .env.example                 # VITE_ANTHROPIC_API_KEY placeholder
├── .gitignore                   # Must include .env
└── package.json
```

The `prompts/` directory is a first-class citizen. The Aurelia system prompt defines his persona, tone, and behavior — it should be iterated and version-controlled like code, not buried in a service file.

---

## Data Model

### localStorage Schema (Prototype)

```javascript
// Key: 'wanderkey_projects'
// Value: JSON array of Project objects

Project {
  id:              string (UUID)
  name:            string          // "FF7 Main Theme Cover"
  reference:       string          // "Final Fantasy VII — Main Theme (Nobuo Uematsu)"
  key:             string          // "A minor"
  tempo:           number          // BPM, optional
  mood:            string          // "Melancholic, cinematic"
  goals:           string          // Free text — what the user wants to accomplish
  status:          "active" | "archived"
  phrases:         Phrase[]
  progressions:    Progression[]
  annotations:     Annotation[]
  aureliaHistory:   Message[]         // Aurelia conversation history
  createdAt:       ISO datetime string
  updatedAt:       ISO datetime string
}

Phrase {
  id:        string (UUID)
  notes:     string[]     // e.g. ["A4", "G4", "E4", "F4"]
  createdAt: ISO datetime string
}

Progression {
  id:          string (UUID)
  progression: string     // e.g. "Am — G — F — E"
  createdAt:   ISO datetime string
}

Annotation {
  id:        string (UUID)
  text:      string
  createdAt: ISO datetime string
}

Message {
  role:    "user" | "assistant"
  content: string
}
```

### Relational DB Schema (Production)

```sql
users (id, email, created_at)

projects (id, user_id, name, reference, key, tempo, mood, goals,
          status, created_at, updated_at)

phrases (id, project_id, notes JSONB, created_at)

progressions (id, project_id, progression, created_at)

annotations (id, project_id, text, created_at)

mozart_messages (id, project_id, role, content, created_at)
```

---

## Aurelia AI — Prompt Architecture

Every request to the Claude API includes (via Aurelia):

**System prompt** (static, from `prompts/aureliaSystem.js`)
> Defines Aurelia's persona: warm, knowledgeable, encouraging. Speaks to beginners in plain language but is specific with note names, chord names, and theory terms.

**Project context block** (injected dynamically on every request)
```
Project: "FF7 Main Theme Cover"
Reference song: Final Fantasy VII — Main Theme (Nobuo Uematsu)
Key: A minor
Tempo: 72 BPM
Mood: Melancholic, cinematic
Goals: Create a personal piano cover by ear. Explore the Andalusian cadence feel.
Saved phrases: A4-G4-E4-F4, A4-B4-C5
Saved progressions: Am — G — F — E
Notes: "The E major chord at the end of phrases feels right. Try arpeggiated left hand."
```

**Conversation history** (all prior messages in this project)

This structure means Aurelia always has full context without the user re-explaining their work each session.

---

## Estimated Running Cost

At typical personal use (30 min/day, 5 days/week, ~15 Aurelia queries per session):

| Scenario | Queries/Month | Estimated Cost |
|---|---|---|
| Light use | ~160 | ~$0.28 |
| Moderate use | ~300 | ~$0.52 |
| Heavy use | ~500 | ~$0.85 |

Cost optimizations already designed in:
- Claude Haiku (cheapest tier) for routine suggestions
- Prompt caching for the system prompt (reduces repeated input cost ~90%)
- AI only called on explicit user action, not on every note
- Lean context: only recent conversation + project summary, not full session history

---

## Build Roadmap

### Phase 1 — Prototype (Complete)
- [x] React + Vite scaffold
- [x] On-screen piano keyboard with tone playback
- [x] Local theory analysis via Tonal.js (key, scale, chord suggestions)
- [x] Aurelia AI chat panel with project-aware context
- [x] Project management system (create, edit, archive, delete)
- [x] Per-project: annotations, phrases, progressions, Aurelia history
- [x] localStorage persistence

### Phase 2 — Microphone Input
- [ ] Integrate `pitchy` for browser-based pitch detection via Web Audio API
- [ ] Microphone permission flow and audio visualizer
- [ ] Real-time note detection feeding into phrase builder
- [ ] Debounce/phrase-end detection (pause = end of phrase)

### Phase 3 — Backend & Security
- [ ] Scaffold Next.js app (or add API routes to Vite app via Express)
- [ ] BFF route: `/api/aurelia` — receives context, calls Claude, returns response
- [ ] Move `ANTHROPIC_API_KEY` to server-side `.env` only
- [ ] Add Turso (SQLite) database
- [ ] Migrate persistence layer from localStorage to DB API
- [ ] Abstract persistence behind `projectStore` interface (swap is one file)

### Phase 4 — Polish & Features
- [ ] Piano roll with time axis (see phrases as sequences, not just note sets)
- [ ] Chord playback (hear the suggestion, not just read it)
- [ ] Aurelia context summarization for long projects (avoid token bloat)
- [ ] Export project as PDF/markdown practice sheet
- [ ] User auth for multi-device sync (Clerk or NextAuth)

---

## Development Environment

### Recommended Setup
- **Editor:** VS Code with GitHub Copilot
- **Node version:** 18+ (LTS)
- **Package manager:** npm or pnpm
- **Deployment:** Vercel (connect GitHub repo, auto-deploy on push)

### Key Environment Variables
```bash
# .env.local (never commit this file)
VITE_ANTHROPIC_API_KEY=sk-ant-...      # Prototype only — move server-side in Phase 3
```

### Useful VS Code Extensions
- ES7+ React/Redux/React-Native snippets
- Tailwind CSS IntelliSense
- Prettier
- GitLens

---

## Key Design Principles

**1. AI on demand, not on autopilot.**
Aurelia is a collaborator you invite into the conversation, not a system that fires on every keypress. This keeps the experience intentional and the costs minimal.

**2. Project context is the product.**
The value of Aurelia over a generic chatbot is that he knows your song. Every architectural decision — the project model, the context injection, the per-project conversation history — exists to make that true.

**3. Build in layers, not rewrites.**
The prototype uses localStorage; the production version uses a database. The prototype calls the API from the client; production routes it through a BFF. The code is structured so each upgrade is an isolated change, not a rewrite.

**4. Local theory first.**
Tonal.js handles everything that doesn't require AI — key detection, chord options, scale identification. The AI handles everything that requires judgment, context, and explanation. This keeps the app fast and affordable.

**5. Designed for learning, not just lookup.**
Aurelia doesn't just tell you what chord to play. He explains why it works, what it's called, and what to try next. The goal is that over time, the user internalizes the theory and needs Aurelia less — that's a feature, not a bug.

---

*Document generated from design and architecture discussions. Last updated: June 2026.*
