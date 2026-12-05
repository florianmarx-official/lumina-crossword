# Lumina Crossword – Design Spec

**Date:** 2026-08-04  
**Status:** Approved for implementation planning  
**Package (Android v1):** `com.luminacrossword.app`  
**App name:** Lumina Crossword  

---

## 1. Product summary

Lumina Crossword is a newspaper-style crossword app in the **Lumina** family (same product DNA as Lumina Sudoku and Lumina PingPong): Jetpack Compose UI, Imagine assets, Google Sign-In for online highscores, Google Play Games Services, offline-first puzzles, no ads, EU/GDPR-ready store compliance.

**v1 platform:** Android  
**Future:** iOS via shared Kotlin Multiplatform game core (no second engine).

---

## 2. Decisions (locked)

| Topic | Decision |
|-------|----------|
| Content source | **A – Offline dictionaries** + on-device generator |
| Grid style | **A – Classic DE/EU newspaper** (black cells, numbers in cells, Across/Down clue lists) |
| Branding | **Lumina Crossword** / `com.luminacrossword.app` |
| Difficulty model | **A – Size + density + clue quality** (six tiers; “Unlösbar” = extreme but solvable) |
| Categories | **A – Core set** including Random |
| Languages | **A – Puzzle content DE + EN**; UI multi-language via system locale with EN fallback |
| Ads | **A – No ads**, no advertising ID |
| Architecture | **Approach 1** (Sudoku-like stack) **+ iOS-ready KMP shared module** |

---

## 3. Architecture (iOS-ready)

### 3.1 Modules

```
LuminaCrossword/
├── shared/                 # Kotlin Multiplatform (commonMain)
│   └── crossword engine, models, scoring, dictionaries, pure logic
├── app/                    # Android Compose application (v1 ship; same name as Lumina Sudoku)
│   └── UI, Play Games, Google Sign-In, Firebase, DataStore, resources
├── iosApp/                 # Phase 2 only (not part of v1 release)
├── play/                   # Play Console scripts, Data Safety, privacy hosting
├── keystore/
└── docs/superpowers/specs/
```

### 3.2 Layering rules

- **`shared`:** No Android/iOS framework imports. Pure Kotlin + kotlinx.serialization. Word lists as multiplatform resources.
- **Android app:** Implements ports for auth, leaderboard, local persistence, haptics/sound, Play Games.
- **iOS (later):** Same `shared` binary/framework; new UI (Compose Multiplatform preferred for max reuse, or SwiftUI); Apple Sign-In / Game Center adapters.

### 3.3 Ports (platform boundaries)

| Port | Android v1 | iOS later |
|------|------------|-----------|
| `AuthPort` | Google Credential Manager → Firebase Auth | Apple/Google → Firebase |
| `LeaderboardPort` | Firestore | Firestore |
| `PlayServicesPort` | Play Games Services v2 | Game Center |
| `PreferencesPort` | DataStore | UserDefaults / DataStore KMP |
| `StringResources` | Android resources + shared keys | iOS strings same keys |

### 3.4 Tech stack (Android v1)

- Kotlin, Jetpack Compose, Material 3  
- minSdk 24, targetSdk/compileSdk 36  
- Firebase Auth + Firestore (`europe-west1`)  
- Play Games Services v2, Google ID / Credential Manager  
- DataStore Preferences, kotlinx.serialization  
- No AdMob, no advertising ID usage  

---

## 4. Screens & UX

### 4.1 Navigation

```
Home
 ├─ Pick difficulty → Pick category → Game
 ├─ Resume paused game
 ├─ Highscores (Google login)
 ├─ Statistics
 └─ Settings (puzzle language, privacy, account, delete data)

Optional bottom bar: Home · Leaderboard · Stats · More
```

### 4.2 Screens

| Screen | Behavior |
|--------|----------|
| **Home** | Imagine hero, first-run onboarding, six difficulty tiles, resume cards, privacy/terms links, account chip |
| **Category** | Random + core categories; shows active puzzle language (DE/EN) |
| **Game** | Newspaper grid + Waagerecht/Senkrecht lists; letter keyboard; cell/clue selection; check, letter hint, word hint, undo; timer; pause |
| **Win** | Score, time, Imagine celebration; submit highscore if signed in; replay / home |
| **Leaderboard** | Google Sign-In; per-difficulty ranking; Play Games entry points |
| **Stats** | Solved counts, streaks, best scores/times by difficulty/category |
| **Settings** | Puzzle language DE/EN; UI follows system; sound/haptics; sign out; delete local data; links to privacy/terms/imprint |

### 4.3 Newspaper play UX

- Tap **cell** or **clue number** → highlight whole word; toggle direction (across/down).  
- Input only in white cells; reveal/pre-fill letters (if any) are locked.  
- Error feedback: soft highlight on Check (default), not aggressive permanent red-spam.  
- Pause persists game like Lumina Sudoku.

### 4.4 Scoring (highscore)

```
score = base(difficulty) + timeBonus - hintPenalty
```

- Primary leaderboard metric: **best score**  
- Tie-breaker: **best time**  
- Hints reduce score; finishing without hints maximizes points.

---

## 5. Content, generator, difficulty

### 5.1 Offline dictionaries

Path pattern:

```
shared/.../dictionaries/{de|en}/{category}.json
```

Categories (v1):

- `random` (mix at generation time)  
- `general` – Allgemeinwissen  
- `geography` – Geographie  
- `history` – Geschichte  
- `nature` – Natur & Tiere  
- `sports` – Sport  
- `film_tv` – Film & TV  
- `music` – Musik  
- `science` – Wissenschaft  
- `food` – Essen & Trinken  
- `language` – Sprachen & Wörter  

Entry schema:

```json
{
  "word": "BERLIN",
  "clue": "Hauptstadt von Deutschland",
  "difficulty": 1,
  "categories": ["geography", "general"]
}
```

- **German letters:** Support Ä, Ö, Ü, ß as single letters in DE mode.  
- **English:** A–Z only.  
- Words stored uppercase; generator normalizes input.

### 5.2 Generator algorithm (shared)

1. Choose target size and black-cell density from difficulty.  
2. Build block pattern (variable newspaper-like blocks; optional 180° symmetry, not mandatory US-style).  
3. Place category-filtered words with intersections.  
4. Number starts of across/down answers (classic numbering).  
5. Attach clues from dictionary.  
6. Validate: every white cell in at least one word; all answers in lexicon; puzzle is solvable (solution grid complete).  
7. Seed-based RNG for reproducible “level” ids.

“Unlösbar” is **marketing for extreme difficulty**, not unsolvable content. Every shipped puzzle must have a valid solution.

### 5.3 Difficulty table

| Level | ID | Grid (approx.) | Words / clues | Hints budget |
|-------|-----|----------------|---------------|--------------|
| Einfach | `EASY` | 7×7–9×9 | short, common, clear clues | generous |
| Mittel | `MEDIUM` | 9×9–11×11 | mixed | normal |
| Schwer | `HARD` | 11×11–13×13 | longer, harder clues | limited |
| Sehr schwer | `VERY_HARD` | 13×13–15×15 | rarer words, indirect clues | few |
| Extrem schwer | `EXTREME` | 15×15–17×17 | dense graph, tricky clues | very few |
| Unlösbar | `IMPOSSIBLE` | 17×17–19×19 | max hardness | minimal (e.g. 1 letter hint) |

Optional pre-filled letters only on EASY/MEDIUM.

### 5.4 Local game state

Persisted fields: grid, user letters, active direction, timer ms, hints used, seed, category, difficulty, language, paused flag.

### 5.5 Online leaderboard document

```
leaderboard/{EASY|MEDIUM|HARD|VERY_HARD|EXTREME|IMPOSSIBLE}/scores/{uid}
  displayName: string
  bestScore: number
  bestTimeMs: number
  updatedAt: timestamp
  difficulty: string
```

---

## 6. Google Play, auth, achievements

### 6.1 Auth

- Google Sign-In via Credential Manager + Firebase Auth.  
- Offline play always allowed.  
- Online submit requires signed-in user.  
- Display name from Google profile; user-editable.

### 6.2 Play Games Services

- Play Games v2 sign-in linkage.  
- Leaderboards mirrored per difficulty.  
- Example achievements: first solve, 10 medium, clear IMPOSSIBLE, 7-day streak, no-hint win.  
- IDs in `res/values/play_games_ids.xml`; setup docs under `play/`.

### 6.3 No ads

- No AdMob / mediation.  
- Manifest must not require advertising ID for product features.  
- Data Safety: no advertising data sale/share.

---

## 7. EU / compliance requirements

| Requirement | Implementation |
|-------------|----------------|
| Privacy policy + terms | Hosted pages (Firebase Hosting), linked in app + Play Console |
| Legal basis | Offline core without account; optional highscore processing disclosed |
| Access / erasure | In-app clear local data; policy contact for cloud deletion; sign-out |
| Consent | No ad tracking SDK; account only when using online features |
| Data minimisation | uid, displayName, scores/times only |
| Storage region | Firestore Europe (`europe-west1`) |
| Play Data Safety | `play/DATA_SAFETY.md` + console form |
| Age / IARC | Puzzle game rating; no personalized ads |
| Developer identity | Imprint/contact in policy as required |
| Accessibility baseline | Content descriptions, scalable text, grid contrast |
| Offline-first | Network only for auth/leaderboard |

Also ship: `AD_ID_ERKLAERUNG.md` (no ads), backup/data extraction rules XML, store listing copy.

---

## 8. Imagine assets (images + video)

### 8.1 Images

| Asset | Use |
|-------|-----|
| Launcher / 512 icon | App + Play |
| Feature graphic 1024×500 | Play Store |
| Hero home | Home banner |
| Difficulty visuals | Six tier tiles/badges |
| Win celebration | Win screen |
| Optional category thumbs | Category screen |
| Play Games icon/feature | Play Games listing |

**Visual language:** Lumina dark theme, soft neon (violet/cyan), newspaper grid motif — consistent with Sudoku/PingPong.

### 8.2 Videos

| Asset | Use |
|-------|-----|
| 6–10s gameplay loop | Play Store promo / marketing |
| Optional win clip | Store / social |

Generated with **Imagine** during implementation/store prep.

---

## 9. Project layout (target)

```
LuminaCrossword/
├── settings.gradle.kts          # include :shared + :app
├── shared/
│   └── src/commonMain/kotlin/.../engine|model|data
├── app/                         # Android application (namespace com.luminacrossword.app)
│   └── src/main/java/.../ui|data
├── play/
│   ├── hosting/                 # privacy + terms HTML
│   ├── DATA_SAFETY.md
│   ├── STORE_LISTING.md
│   └── upload-*.js
├── keystore/
└── docs/superpowers/specs/
```

Mirror patterns from `C:\Users\flori\LuminaSudoku` for Gradle, signing, Firebase optional apply, and Play upload scripts.

---

## 10. Explicit non-goals (v1)

- iOS App Store release (architecture only)  
- Ads / rewarded video  
- Server-side or AI-generated live puzzles  
- Full EU language puzzle packs beyond DE/EN content  
- Multiplayer / real-time co-op  
- US-only NYT crossword rules as primary style  

---

## 11. Success criteria

1. User can generate and solve newspaper-style crosswords offline in DE and EN.  
2. Six difficulties and core categories (incl. Random) work end-to-end.  
3. Google login submits highscores; leaderboard readable across installs.  
4. Play Games services integrated (leaderboards/achievements wiring).  
5. No ads; privacy/terms + Data Safety docs complete for EU/Play.  
6. `shared` module contains engine with no Android dependencies (iOS-ready).  
7. Imagine assets for icon, hero, difficulties, win; promo video assets produced for store.  

---

## 12. Implementation phases (preview)

1. Scaffold KMP `shared` + Android app (Lumina theme shell).  
2. Dictionary format + DE/EN seed word lists + generator MVP.  
3. Game UI (grid, clues, keyboard, hints, timer, pause).  
4. Home/category/win/stats + difficulty/category flows.  
5. Auth + Firestore leaderboard + Play Games.  
6. EU docs, hosting pages, Data Safety, onboarding.  
7. Imagine images/videos + Play listing pipeline.  
8. Polish, tests for engine, release bundle.

Detailed task breakdown belongs in the implementation plan (next document after spec approval).
