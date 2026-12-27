# *Help me to escape!* — Master Game Bible & AI Handoff Spec (A–Z)

> **Purpose:** Copy any section—or this entire document—into another AI when writing **Chapter 5+** or updating existing chapters so it matches **100%** of the codebase's architecture, save/cookie keys, story continuity, UI/fullscreen shell, Bengali style, and static MP3 voice pipeline **without pasting the full HTML files**.

---

## A. Story Overview, Tone & Setting

- **Title:** *Help me to escape!* (Bengali: *বাঁচাও! পালাতে দাও!*)
- **Genre:** Standalone HTML5 nocturnal survival-mystery / point-and-click puzzle adventure (atmospheric tension, dark humor, real-world safety logic—**not** gore).
- **Protagonist:** **Abhik** (male), returning home late at night across Barak Valley / Assam (**Udaychal Lane → NH-37 Fork → Silchar Midnight Bus Stand → Kalain**).
- **Core Theme:** Stay calm, stay alert, verify before acting, and remember consequences. Every chapter ends with a real-life **Survival Lesson** on bad endings and carries items, money, injuries, and **memories** (even future→past deja-vu) across chapters.
- **Tech Constraints:** Pure static HTML5 + CSS + Vanilla JS + Canvas 2D (`1280×720` virtual coords) + Web Audio API + pre-generated static `.mp3` files. **Zero backend / zero frameworks / GitHub Pages ready ($0 forever).**

```mermaid
flowchart LR
  H["index.html (Home + Fullscreen Shell)"]
  C1["chapterone.html (Udaychal Lane)"]
  C2["chaptertwo.html (Blackout Fork)"]
  C3["chapterthree.html (Silchar Bus Stand)"]
  C4["chapterfour.html (Kalain Window)"]
  C5["chapterfive.html (Next: Back Gate at Dawn)"]

  H --> C1 --> C2 --> C3 --> C4 -.-> C5
  C4 -. "Future alters past (deja-vu)" .-> C3
  C4 -. "Toast deja-vu" .-> C1
  C4 -. "Toast deja-vu" .-> C2
  C5 -. "Uses Ch. 3 ₹10 coin" .-> C3
```

> **Current Workspace Status (2026-12-27):** `chapterfive.html` is **now in the folder as a standalone draft (2,214 lines)**, **not yet wired** into `index.html`, Chapters 1–4's `endings.ch5` merge, the fullscreen shell, or static MP3 audio. See **Section H.5** for its full blueprint and exact compatibility checklist.

---

## B. Workspace & Deployment Layout

### Upload to GitHub Pages (ONLY these)
- `index.html` — Home menu, Chapter selector, global Settings, Reset Progress, and **persistent fullscreen iframe shell** (`#hmte-shell-frame`)
- `chapterone.html` — Chapter 1: Guddi's Lane
- `chaptertwo.html` — Chapter 2: The Blackout Fork
- `chapterthree.html` — Chapter 3: Midnight Bus Stand
- `chapterfour.html` — Chapter 4: Light in the Window
- `chapterfive.html` — Chapter 5: The Letter Dated Tomorrow *(draft present in folder; needs integration before publishing!)*
- `audio/` — Pre-generated static TTS clips + manifest:
  - `audio/manifest.js` (`window.HMTE_AUDIO_MANIFEST = { ... }`)
  - `audio/manifest.json` (same map for tools)
  - `audio/bn/*.mp3` (Bengali clips)
  - `audio/en/*.mp3` (English clips)

### Keep Local Only (DO NOT upload to GitHub Pages)
- `generate_audio.py` — Static MP3 generator using Piper + FFmpeg
- `bn_tts_script.py` — Phonetic Bengali preprocessor for `espeak-ng bn`
- `audio_lines.json` — Extracted EN + BN spoken line catalog (**530 lines** currently)
- `models/` — Local Piper ONNX models (`bn_BD-google-medium.onnx`, `en_US-hfc_female-medium.onnx`, `en_US-hfc_male-medium.onnx`)

> Currently **530/530** static MP3s (`EN=253`, `BN=277`), `54.49 MB`, MPEG-1 Layer 3 `44.1 kHz / 128 kbps` mono.

---

## C. Shared `HMTE_CORE` Contract & Save Schema

Every HTML file embeds its own standalone copy of `HMTE_CORE` so chapters work both inside `index.html`'s iframe shell **and** when opened directly.

### Exact Constants
| Constant | Value | Purpose |
| :--- | :--- | :--- |
| `SAVE_KEY` | `'hmte_save_v1'` | `localStorage` primary save JSON |
| `COOKIE_KEY` | `'hmte_save_c1'` | Mirror cookie (`max-age=31536000; SameSite=Lax`, **capped at `<= 3800` URI-encoded bytes**) |
| `HINTS_KEY` | `'hmte_hints_v1'` | JSON array of timestamps (ms) for shared hourly hints |
| `MAX_HINTS` | `3` | Shared across ALL chapters |
| `HINT_WINDOW_MS` | `3600000` | 1-hour rolling recharge window |
| `VALID_MODES` | `['mild', 'horror', 'extreme']` | Synced via URL `?mode=...` + save |
| `VALID_LANGS` | `['en', 'bn']` | Synced via URL `?lang=...` + save |

> **Rule:** Keep `storyFlags` keys short and flat (booleans, small numbers, short strings) so the serialized cookie stays comfortably under `3800` bytes!

### Exact Save JSON Shape
```json
{
  "currentChapter": "chapterfour.html",
  "lastChapter": "chapterfour.html",
  "completedChapters": ["chapterone.html", "chaptertwo.html", "chapterthree.html"],
  "playedChapters": ["chapterone.html", "chaptertwo.html", "chapterthree.html", "chapterfour.html"],
  "lastPlayedAt": 1798360000000,
  "audioMuted": false,
  "mode": "horror",
  "lang": "en",
  "wantFullscreen": false,
  "audio": {
    "muted": false,
    "master": 0.85,
    "ambience": 0.75,
    "sfx": 0.90,
    "heartbeat": 0.80,
    "voice": false,
    "voiceEngine": "static",
    "piperVoice": "en_US-hfc_female-medium",
    "piperServerUrl": "http://localhost:8000",
    "piperMaleSid": 9,
    "piperFemaleSid": 12,
    "hints": true,
    "fx": true
  },
  "endings": {
    "ch1": {},
    "ch2": {},
    "ch3": {},
    "ch4": {}
  },
  "storyFlags": {}
}
```

### Important `HMTE_CORE` Methods
- `getSave()` — reads `localStorage`, falls back to cookie `hmte_save_c1`.
- `setSave(patch)` — deep-merges `audio`, `endings`, and `storyFlags`; writes BOTH `localStorage` and cookie; auto-adds `patch.currentChapter` to `playedChapters`.
- `getStoryFlags()` / `setStoryFlags(patch)` — read/patch persistent cross-chapter flags.
- `getChapterEndings(chKey)` / `markEnding(chKey, endingKey)` — marks e.g. `endings.ch4.thrifty = true`.
- `markCompleted(file)` — appends filename to `completedChapters`.
- `getMode()` / `setMode(mode)` / `getLang()` / `setLang(lang)` — URL query params (`?mode=...&lang=...`) override saved values and persist them.
- `withModeUrl(file)` — appends `?mode=...&lang=...` (preserves both settings across links).
- `getAudioSettings()` / `setAudioSettings(patch)` — clamps volumes `0..1`; `voiceEngine` UI exposes **only `'static'` (Static MP3) and `'browser'` (Browser Voice)**.
- `getHintStatus()` / `useHint()` / `formatMMSS(ms)` — shared 3-hints-per-hour quota.
- `goToNextChapterOrHome()` — navigates directly to `NEXT_CHAPTER_FILE` (`1→2`, `2→3`, `3→4`, `4→5`, `5→6`) without `fetch()` probes (works reliably on `file://` and in `window.__HMTE_SHELL`); Chapter 6 returns to `index.html`.
- Each chapter sets at boot:
  - `CURRENT_CHAPTER`: e.g. `'chapterfour.html'`
  - `NEXT_CHAPTER_FILE`: e.g. `'chapterfive.html'`

---

## D. All 16 Endings & Cross-Chapter `storyFlags` Matrix

### Endings Catalog (Ch. 1–4 Live: `16` · With Ch. 5 Draft: **`20`**)
| Chapter | `chKey` | `endingCount` | Ending Keys (`good` vs `bad` / `secret`) |
| :--- | :--- | :---: | :--- |
| Ch. 1 (`chapterone.html`) | `ch1` | **2** | `good` (Safe Escape), `bad` (Dog Attack) |
| Ch. 2 (`chaptertwo.html`) | `ch2` | **3** | `good` (Reached Ek Dalia Lane), `bad_lane` (Wrong Lane / Chandan Sarani), `bad_shock` (11kV Shock) |
| Ch. 3 (`chapterthree.html`) | `ch3` | **6** | `good` (Safe Ride to Kalain), `cashLoss` (₹500 Blunder), `wrongBus` (Badarpur), `lostBag` (Forgotten Baggage), `ticketless` (Dropped Off), `injury` (Slip / Nodded Off) |
| Ch. 4 (`chapterfour.html`) | `ch4` | **5** | `home` (Safe at Home), `thrifty` (**Smart Saver** 💰), `pond` (Slipped in Pond), `para` (Para "Thief" 😂), `shock` (Short Circuit ⚡) |
| Ch. 5 (`chapterfive.html`, *draft*) | `ch5` *(currently `ch5Endings` in draft)* | **4** | `box` (Photo Box ✅), `secret` (**Secret Coin** 🏆), `bell` (5 PM Bell), `wrong_dig` (Wrong Spot) |

### Complete `storyFlags` Dictionary
| Flag | Type | Written By | Read By | Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `ch1CleanRun` | `bool` | Ch. 1 (`good`) | Ch. 2 (`btn-begin`) | Calm biscuit escape bonus (`-5` starting tension in Ch. 2) |
| `ch1Pick`..`ch4Pick` | `string` | Ch. 1–4 | Same chapter | Remembers last selected inventory item glow |
| `ch2Torch` | `bool` | Ch. 2 (`good`) | Ch. 3, Home (`🔦`) | Carries repaired Ch. 2 Beam Torch into Ch. 3 |
| `ch2Keys` | `bool` | Ch. 2 (`good`), Ch. 3 | Ch. 3, Home (`🔑`) | Mashi's spare Kalain house keys |
| `ch2Wrench` | `bool` | Ch. 2 (`good`) | Ch. 3, Home (`🔩`) | Raju's rusty wrench (used in Ch. 4 gate!) |
| `ch2Called1912` | `bool` | Ch. 2 (`good`) | Future chapters | Whether Abhik called 1912 Electricity Helpline |
| `ch2Shocked` | `bool` | Ch. 2 (`bad_shock`) | Ch. 3 (`btn-begin`) | Triggers 11kV shock memory line in Ch. 3 |
| `ch3Cleared` | `bool` | Ch. 3 (`good`) | Ch. 4 (`btn-begin`) | Finished Ch. 3 normally |
| `ch3HouseKey` | `bool` | Ch. 3 | Home (`🔑`) | Confirms Kalain house key carried |
| `ch3TorchLeft` | `0..3` | Ch. 3 (`good`) | Ch. 4 (`btn-begin`) | Remaining weak-torch charges (`0` = fresh battery line in Ch. 4!) |
| `ch3Wrench` | `bool` | Ch. 3 (`good`) | Home (`🔩`) | Confirms wrench carried through Ch. 3 |
| `ch3DrankChai` | `bool` | Ch. 3 (chai / `good`) | Ch. 4 (`btn-begin`, inventory) | Drank ₹10 ginger chai |
| `ch3SpentCoinOnChai` | `bool` | Ch. 3 (chai / `good`) | Ch. 4 (`getActiveItems`) | Spent `coin10` at chai stall |
| `ch3BusTimeLeft` | `int` | Ch. 3 (`good`) | Future chapters | Seconds left on bus clock at boarding |
| `ch3LostNote500` | `bool` | Ch. 3 (`cashLoss`) | Ch. 3 & Ch. 4 recall | Remembers losing ₹450 even on retry |
| `hasNote500` | `bool` | Ch. 3 (`cashLoss` / `good`) | Ch. 4 (`getActiveItems`, `triggerGoodEnding`), Home (`💵`) | Persistent `₹500 Note` (`undefined` treated as `true` on fresh save) |
| `hasCoin10` | `bool` | Ch. 3 (chai / `good`), Ch. 4 (`coin10` use) | Ch. 4 (`getActiveItems`, `triggerGoodEnding`), Home (`🪙`) | Persistent `₹10 Coin` saved if ginger chai is skipped |
| `ch4Cleared` | `bool` | Ch. 4 (`good`) | Future chapters | Completed Ch. 4 |
| `ch4LetterFound` | `bool` | Ch. 4 (`good`) | Ch. 1–3 (**deja-vu!**), Home (`✉️`), **Ch. 5** | Found the letter dated tomorrow inside the trunk |
| `ch4CoinUsed` | `'' \| 'cat_clue' \| 'trunk_secret'` | Ch. 4 Stage 5 | Ch. 3 (omits `coin10` + recall), Ch. 4 (`getActiveItems`, modal) | How the saved ₹10 coin was spent in Kalain |
| `ch4ThriftyEnding` | `bool` | Ch. 4 (`thrifty`) | Home (`💰`) | Unlocked Smart Saver ending |
| `ch4PastAltered` | `bool` | Ch. 4 (`coin10` / `thrifty`) | Home (`🔄`), future chapters | Marks future event altering past timeline |

> **Core Timeline Rule (Carry Into Ch. 5+):**
> - Treat `note500` (`hasNote500`) and `coin10` (`hasCoin10`) as real persistent objects carried until spent/lost.
> - **Never soft-lock a chapter** if a player jumps straight from Home or skipped an optional item earlier—always keep core puzzle tools playable.
> - Revisiting earlier chapters after major future flags (`ch4LetterFound`, `ch4CoinUsed`) unlocks **deja-vu / memory lines**!

### Home `#progress-summary` Badges (`index.html`)
`🔦` (`ch2Torch`) · `🔑` (`ch2Keys || ch3HouseKey`) · `🔩` (`ch2Wrench || ch3Wrench`) · `💵` (`hasNote500 === true`) · `🪙` (`hasCoin10 === true`) · `💰` (`ch4ThriftyEnding`) · `🔄` (`ch4PastAltered`) · `✉️` (`ch4LetterFound`)

---

## E. Difficulty / Horror Modes (`MODE_CONFIG`)

Every chapter implements `mild` (**Mild Tension** / *হালকা উত্তেজনা*), `horror` (**Horror** / *ভৌতিক*), and `extreme` (**Extreme** / *চরম ভয়*):

| Chapter | `mild` | `horror` | `extreme` |
| :--- | :--- | :--- | :--- |
| Ch. 1 (dogs) | `startThreat: 30, stickDelta: 10, stoneDelta: 20` | `startThreat: 45, stickDelta: 15, stoneDelta: 30` | `startThreat: 60, stickDelta: 25, stoneDelta: 35` |
| Ch. 2 (blackout) | `startTension: 25, blackoutTension: 32` | `startTension: 35, blackoutTension: 45` | `startTension: 50, blackoutTension: 62` |
| Ch. 3 (bus stand) | `startSleep: 35, sleepRate: 0.8, startTime: 120` | `startSleep: 55, sleepRate: 1.5, startTime: 90` | `startSleep: 70, sleepRate: 2.4, startTime: 65` |
| Ch. 4 (Kalain house) | `beamR: 200, gateNoise: 25, keyNoise: 20, darkAlpha: 0.78` | `beamR: 155, gateNoise: 40, keyNoise: 28, darkAlpha: 0.90` | `beamR: 118, gateNoise: 55, keyNoise: 40, darkAlpha: 0.96` |

**Design Rule for New Chapters:** Scale starting danger, resource/visibility tightness, mistake penalties, and heartbeat/ambience intensity across `mild` / `horror` / `extreme`. Never lock content behind a mode.

---

## F. UI Shell, Fullscreen, Mobile Landscape & Design System

### Design Tokens (CSS `:root`)
- `--bg-void: #05060c` (or `#05070e`) · `--glass-bg: rgba(10, 12, 22, 0.80–0.88)`
- `--amber: #f59e0b` · `--amber-bright: #fbbf24` · `--cyan: #38bdf8` · `--crimson`/`--danger: #ef4444` · `--safe: #10b981`
- `--text-main: #f8fafc` · `--text-muted: #94a3b8`
- **Fonts (Google Fonts):** `'Noto Serif Bengali'` (primary Bengali story/UI font!) + `'Hind Siliguri'` + `'Inter'` fallback.
- **Favicon:** Inline SVG data URI matching Abhik portrait with glowing sodium halo (`rel="icon"` + `rel="apple-touch-icon"`).

### Mandatory Layout & Fullscreen Rules
1. **App Shell:** `100vw × 100dvh`, `overflow: hidden`, slim `#top-hud`, flex-1 `#stage-wrap` containing `<canvas id="game-canvas">` scaled to virtual `1280×720` with `ResizeObserver` + `visualViewport` + `orientationchange` handlers, slim `#bottom-dock` (`#dialogue-strip` + `#inventory-dock`).
2. **Mobile Landscape:** Must keep `viewport-fit=cover`, compact HUD on short heights (`@media (max-height: 520px)` / mobile landscape rules), and never clip canvas or buttons in Chrome/Brave. Keep PC layout intact.
3. **Persistent Fullscreen Across Chapters:**
   - `index.html` hosts `<iframe id="hmte-shell-frame" allow="fullscreen; autoplay">` and exposes `window.__HMTE_SHELL` (`isFullscreen()`, `enterFullscreen()`, `toggleFullscreen()`, `navigate(url)`, `goHome()`, `syncFsBtn()`).
   - Every chapter includes `<button id="btn-fullscreen" class="icon-btn fs-btn">` with `.fs-btn { display: inline-flex; }` and `.fs-btn.fs-active { ... }` — **never hide it on desktop or mobile**.
   - Chapters delegate fullscreen/navigation to `window.parent.__HMTE_SHELL` when inside the shell, and persist `wantFullscreen` in `HMTE_CORE` (auto-reentering on first `pointerdown`) when opened standalone.
4. **Selected Inventory Item Glow:**
   - `.inv-card.selected` gets a clear animated amber glow (`@keyframes selectedItemGlow`), adequate `#inventory-dock` padding so box-shadow never clips, and persists per chapter via `saveSelectedPick(id)` / `restoreSelectedPick(fallback)` using `chXPick`.
5. **Next-Gated Endings (Important UX Rule!):**
   - **Never** immediately cover a bad or good ending dialogue with a modal popup!
   - Show all ending dialogue & speech clearly; use `state.pendingEndAction` + pulsing `#btn-next` (`Next ▶` / `পরেরটি ▶`, then `View Ending ▶` / `সমাপ্তি দেখো ▶`) so modals open **only after the player taps Next**.
6. **Settings Modal:**
   - Horror Mode pills (`mild` / `horror` / `extreme`)
   - Language pills (`English` / `বাংলা`)
   - Volume sliders (`master`, `ambience`, `sfx`, `heartbeat`) + Mute toggle (`M` hotkey)
   - Narrator Voice (TTS) toggle + **Voice Engine pills: `Static MP3` | `Browser` ONLY** (do NOT re-add `vits-web` or local `Piper Server` UI!)
   - Voice test buttons (general, male, female) + Visual Hotspot Rings toggle + Flicker/Shake FX toggle
   - Escape closes open modals; `Enter`/`Space` advances dialogue when no modal is open.

---

## G. Bilingual Bengali Translation & Static Piper TTS Pipeline

### Locked Speaker Profiles & Voice IDs (`models/bn_BD-google-medium.onnx`)
| Speaker | Gender | BN `bnSid` | Notes |
| :--- | :--- | :---: | :--- |
| `Narrator` | `female` | `12` | Clear expressive female (`262.5 Hz`, dataset 4811) |
| `Hint` | `female` | `12` | Same female family |
| `Guddi` | `female` | `12` | Slightly higher pitch in browser TTS |
| `Mashi` | `female` | `12` | Warm elder female |
| `Letter` | `female` | `12` | Ch. 4 mysterious letter voice |
| `Abhik` | `male` | `9` | Deep primary male (`128.2–142.3 Hz`, dataset 3713) |
| `Conductor` | `male` | `9` | Authoritative bus conductor |
| `Chaiwala` | `male` | `5` | Distinct tea-seller male |
| `Clerk` | `male` | `0` | Ticket counter clerk |
| `Para` | `male` | `0` | Neighbor shouting "CHOR! CHOR!" |
| `Electric Dept` | `male` | `13` | 1912 helpline officer |

> Never revert to old IDs `7`, `0` (as female), or `15` (weak clip volume).

### Exact Static Manifest Key Format
```
{lang}|{gender}|{cleanedText}
```
Example:
```json
"bn|male|বাঁচাও! আজ রাতে আমাকে নিরাপদে বাড়ি ফিরতে হবে।": "audio/bn/male_xxxxxxxxxxxx.mp3"
```
`cleanText(text, lang)` normalizes:
- `₹50` → `50 rupees` (EN) / `50 টাকা` (BN)
- `→` → ` to ` (EN) / ` থেকে ` (BN)
- Strips `*asterisks*`, emojis, `✓`, `⚠`, and collapses whitespace.

### Everyday Conversational Bengali Rules (for `BN_MAP` & new dialogue)
- **Translate by meaning, not word-for-word textbook Bengali.**
- Use natural spoken forms: `গেলো` (not `গেল`), `করলো`, `পড়লো`, `হারাবো`, `পারসেন্ট` (never `শতাংশ`), `২ নম্বর বাসে ওঠো`, `৫০ টাকা`, `১০ টাকা`, `৫০০ টাকা`, `রাত একটা`.
- Use **দাঁড়ি (`।`)** for sentence endings (not ASCII `.`).
- **Keep exact English key strings in `BN_MAP`** matching the exact strings passed to `showDialogue` / `queueDialogue` / `triggerBadEnding` / `getContextualHint`.
- Add dynamic regex handling inside `tr(txt)` for interpolated strings (hints remaining, equipped item, stone/fuse numbers, dates).
- **Do not edit existing spoken EN/BN strings** unless you intend to regenerate their MP3s.

### Audio Export Pipeline (`generate_audio.py` + `bn_tts_script.py`)
- `bn_tts_script.py` runs **only** on text handed to Piper (UI text & manifest keys stay clean):
  - Suppresses extra inherent vowels with হসন্ত+ZWNJ (`শুকলো → শুক্‌লো`, `নাড়তে → নাড়্‌তে`, `রাত → রাত্`).
  - Restores vowels dropped by `espeak-ng` after `ড়`/`ঢ়`/`য়` (handles **both** precomposed and decomposed Unicode nukta sequences!).
  - Expands all Latin words, currency, times, digits, and symbols into spoken Bengali words.
- `generate_audio.py` settings:
  - `--bn-male 9 --bn-female 12 --bn-speed 0.93 --bitrate 128`
  - `130 ms` gap between Bengali sentences (`।` boundary)
  - Leading/trailing silence trim (`50 ms` pad + `8 ms` fades)
  - RMS normalization (`-18 dBFS` target, `-1 dBFS` peak limiter)
  - **128 kbps Mono MP3, 44.1 kHz**
- Running **without `--overwrite`** reuses all existing MP3s and generates **only new lines** in ~15–20 seconds!

---

## H. Chapter-by-Chapter Blueprint

1. **`chapterone.html` — Guddi's Lane (Udaychal Lane)**
   - **Goal:** Get past 3 street dogs safely using `Glucose Biscuits` (avoid provoking with `Wooden Stick` / `Loose Stone`).
   - **Key Flags:** Writes `ch1CleanRun`, `endings.ch1.{good,bad}`. Shows toast deja-vu if revisited after `ch4LetterFound`.
2. **`chaptertwo.html` — The Blackout Fork (NH-37)**
   - **Goal:** Transformer blows (11kV). Combine `Dead Torch` + `2x D-Cell Batteries` → `Working Beam Torch`, read signboards, optionally call `1912`, grab Raju's `Rusty Iron Wrench`, take **Ek Dalia Lane** (avoid Chandan Sarani & live 11kV box).
   - **Key Flags:** Writes `ch2Torch`, `ch2Keys`, `ch2Wrench`, `ch2Called1912`, `ch2Shocked`, `endings.ch2.{good,bad_lane,bad_shock}`. Shows toast deja-vu if revisited after `ch4LetterFound`.
3. **`chapterthree.html` — Midnight Bus Stand (Silchar → Kalain)**
   - **Goal:** Exhausted after clinic checkup. Carry-over weak torch has **only 3 flashes** (`torchCharges: 3`). Wake up with **free cold water** (saves `₹10`!) OR **`₹10` ginger chai** (spends `coin10`), grab `Travel Backpack` from bench, pay exact **`₹50 Note`** (never `₹500` while drowsy!), board **Bay 2 (`SILCHAR → KALAIN`)** before timer runs out (avoid Bay 1 Badarpur & Bay 3 Hailakandi oil spill).
   - **Key Flags:** Writes `ch3Cleared`, `ch3HouseKey`, `ch3TorchLeft`, `ch3Wrench`, `ch3DrankChai`, `ch3SpentCoinOnChai`, `ch3BusTimeLeft`, `ch3LostNote500`, `hasNote500`, `hasCoin10`, `endings.ch3.{good,cashLoss,wrongBus,lostBag,ticketless,injury}`.
   - **Future→Past Memory:** Reads `ch2Shocked`, `ch3LostNote500`, `ch4LetterFound`, `ch4CoinUsed` on opening!
4. **`chapterfour.html` — Light in the Window (Kalain, 1:00 AM)**
   - **5 Stages:** (1) Dark Pond Path (sweep Torch, Stones `1→2→3`), (2) Jammed Gate (use Wrench quietly), (3) Front Door (match Mashi's Key notches), (4) Fuse Box (`2→4→1→3` from back of Ch. 3 Ticket), (5) Final Room (twist: emergency lamp knocked by stray cat; unlock Brass Trunk `7-4-2` from Backpack tag → **letter dated tomorrow**).
   - **Persistent Wallet Twist:** Carries `note500` (if not lost) and `coin10` (if saved from Ch. 3). Using `coin10` on the **Para Cat** (`cat_clue`) OR **Brass Trunk** (`trunk_secret`) alters the timeline and unlocks the 5th ending: **Smart Saver (`thrifty`)**.
   - **Ch. 5 Handoff:** `NEXT_CHAPTER_FILE` is already `'chapterfive.html'`. The trunk letter hints: *"do not take the 6:00 AM road back out of Kalain tomorrow... Check the back gate at dawn."*

5. **`chapterfive.html` — The Letter Dated Tomorrow *(Added as Standalone Draft — 2,214 lines)***
   - **Setting & Live Clock:** Sunlit afternoon in Kalain, **`1:30 PM` (`810` mins) → `5:00 PM` (`1020` mins)** Temple Bell deadline (`+1` in-game min every `5s` real-time while exploring + `10 min` per stage travel + `10 min` per trade + `35 min` washing glasses + `25 min` wrong dig; `-15 min` shortcut bonus if calling Guddi).
   - **4 Interactive Stages:**
     1. **Home Kitchen:** Pick up `Letter Dated Tomorrow` (smells of lemon juice) and `Garden Lemons`; read Wall Calendar (`4 PM sun in West → shadows due East`); hold button to **Warm Letter Over Stove** revealing hidden ink: **PCO Code `240918`** + *"Where we tied the faded red thread on the eastern bough — follow the 4 PM shadow straight to the hollow root."*
     2. **Kalain Weekly Bazaar:** 3-NPC trade chain + optional coin job:
        - **Bishu Da** (Tea Stall): `Garden Lemons` → `Hot Singara & Jilipi`; OR tap dirty tea glasses stack (if no `₹10` coin!) to play **Wash 6 Tea Glasses** mini-game → earns `₹10 Coin` (`+35 min`).
        - **Haridas** (Antiques): `Hot Singara & Jilipi` → `Reading Glasses`.
        - **Nitai Da** (Bench): `Reading Glasses` → `PCO Booth Key`.
     3. **Yellow STD/PCO Booth:** Unlock door with `PCO Booth Key`. Inside: **Retro Coin Payphone** (inserts `₹10 Coin`, DTMF dial **`240918`** → Guddi confirms **East Knotted Root** + `-15 min` shortcut) AND **Kalain Sunset Almanac Poster** (lets player deduce `4:00 PM = DUE EAST` **without spending `₹10`!**).
     4. **Old Banyan Tree:** Pick up `Garden Trowel`, slide **Shadow Sightline Dial** (`2:00 PM NW`, `3:00 PM NE`, `4:00 PM DUE EAST ✓`, `4:45 PM SE`), and dig among 4 spots: **East Knotted Root** (`980, 530`, red thread — wins!) vs 3 decoys (`West Shrine 290,520`, `North Stone 520,440`, `South Mud 640,610`; 1st wrong dig `-25 min`, 2nd wrong dig triggers `wrong_dig`).
   - **7 Inventory Items (`ITEMS`):** `coin10`, `letter`, `lemons`, `singara`, `glasses`, `pco_key`, `trowel`.
   - **Characters / Speakers (suggested Piper `bnSid` when wired):** `Abhik` (`male`, `9`), `Guddi` (`female`, `12`), `Narrator` (`female`, `12`), `Hint` (`female`, `12`), `Bishu Da` (`male`, `5` — chaiwala), `Haridas` (`male`, `0` or `13`), `Nitai Da` (`male`, `0`).
   - **4 Endings (`endings` / `modal-ending` with animated `end-cutscene-canvas`):**
     - `bell` (Bad 1: **Missed the Evening Bell** — clock hits `5:00 PM`)
     - `wrong_dig` (Bad 2: **Dug in the Wrong Spot!** — 2 wrong digs crack a clay pot of dusk hornets)
     - `box` (Good ✅: **Found the Family Photo Box!** — Guddi reveals she dated the letter tomorrow so Abhik would open family memories today!)
     - `secret` (🏆 **Secret Ending — Unspent Coin, Clever Mind!** — unlocked when `savedCh3Coin && originalCoinUnspent && !calledGuddi` at the East Knotted Root; Abhik & Guddi celebrate with bazaar tea & jilipi using the unspent Ch. 3 `₹10` coin!)
   - **Next Hook:** `tryGoChapter6()` probes `chaptersix.html` and otherwise falls back to `index.html`.
   - **⚠️ 10 Integration Gaps to Fix Before Publishing `chapterfive.html`:**
     1. **Save Schema Mismatch:** Uses `ch3SavedCoin` (instead of `storyFlags.hasCoin10` / `ch3DrankChai`), `ch5Endings` (instead of `endings.ch5`), and `unlocked`/`completed` arrays (instead of `completedChapters`/`playedChapters`); lacks cookie mirror `hmte_save_c1`.
     2. **Language Key Mismatch:** Uses `hmte_lang_v1` with `'both' | 'bn' | 'en'` (dual EN+BN mode) instead of `HMTE_CORE.getLang()` (`'en' | 'bn'`) synced via `?lang=`. *(Note: decide whether to keep `'both'` as a Ch. 5 bonus pill while keeping `'en'|'bn'` synced!)*
     3. **Difficulty Mode Mismatch:** Local `atmos-pills` (`cozy` / `suspense` / `eerie`) are NOT synced with `HMTE_CORE.getMode()` (`mild` / `horror` / `extreme`) or `?mode=`.
     4. **Audio / Piper TTS Missing:** No `<script src="audio/manifest.js">`, no `PiperTTS` (`bnSid` `9`/`12`/`5`/`0`/`13`), no `Static MP3 | Browser` engine toggle, no volume/mute sync with `HMTE_CORE.getAudioSettings()`, no `M` mute hotkey, and **0 static MP3 clips generated** yet (uses Web Speech only).
     5. **Fullscreen Shell Missing:** No `#btn-fullscreen` / `.fs-btn`, no `window.__HMTE_SHELL` delegation, no `wantFullscreen` persistence, and `btn-end-home` / `tryGoChapter6()` navigate directly to `'index.html'` without `withModeUrl()` or `sh.goHome()`.
     6. **Font / Favicon / Mobile Polish:** Missing `Noto Serif Bengali` Google Fonts link, SVG Abhik favicon, and `viewport-fit=cover` + `ResizeObserver` / `visualViewport` mobile-landscape checks.
     7. **Ending UX Difference:** `triggerEnding()` opens `#modal-ending` immediately instead of Next-gating behind `state.pendingEndAction`.
     8. **Bengali Spelling Drift:** Uses `অভীক` (instead of `অভিক`) and `কালৈন` (instead of `কালাইন`) used across Ch. 1–4 — unify before generating MP3s!
     9. **Cross-File Registration Pending:** `index.html` does not yet list `chapterfive.html` in `CHAPTER_CATALOG`, `HOME_BN_CHAPTERS`, `endings.ch5` (in `getSave`/`setSave`/`#btn-reset-progress`), or `#progress-summary`; Chapters 1–4's `setSave()` also do not yet include `ch5` in `endings` merge!
     10. **Story Continuity Bridge:** Ch. 5 currently uses manual intro branch buttons (`opt-saved-coin` / `opt-drank-tea`) — wire them to auto-read `HMTE_CORE.getStoryFlags()` (`hasCoin10`, `ch3DrankChai`, `ch4CoinUsed`, `ch4LetterFound`, `hasNote500`) and optionally keep the manual buttons for replay testing only! Also note the minor narrative transition to harmonize between Ch. 4's *"back gate at dawn"* warning and Ch. 5's warm *"1:30 PM afternoon"* Guddi surprise (e.g., an opening line linking dawn → afternoon!).

---

## I. Exact Integration Checklist: Adding Chapter 5 (or Any Chapter N)

When adding `chapterfive.html`, update **all** of these places:

1. **In `chapterfive.html` (copy shell/HMTE_CORE/PiperTTS/settings pattern from `chapterfour.html`):**
   - `CURRENT_CHAPTER: 'chapterfive.html'`, `NEXT_CHAPTER_FILE: 'chaptersix.html'`
   - `HMTE_CORE` `endings` default includes `ch5: {}` (and `ch1..ch4`)
   - `SPEAKER_PROFILES` keeps `Abhik: 9`, `Narrator/Hint/Mashi/Guddi/Letter: 12`, secondary males `0/5/13`
   - Read upstream `storyFlags`: `ch4LetterFound`, `ch4CoinUsed`, `ch4ThriftyEnding`, `ch4PastAltered`, `hasNote500`, `hasCoin10`, `ch2Called1912`, `ch2Wrench`, `ch3BusTimeLeft`
   - Keep `voiceEngine` UI strictly `static` | `browser`, `.fs-btn` enabled, `wantFullscreen` synced, `ch5Pick` persisted, Next-gated endings, `BN_MAP` + `tr()` complete, and core puzzle items soft-lock-proof.
2. **In `index.html`:**
   - Add entry `{ id: 5, chKey: 'ch5', endingCount: <N>, file: 'chapterfive.html', shortTitle: 'CH. 5: ...', title: 'Chapter 5: ...', desc: '...', playable: true }` to `CHAPTER_CATALOG`.
   - Add `5: { title: '...', desc: '...' }` to `HOME_BN_CHAPTERS`.
   - Add `ch5: {}` to `getSave()` base `endings`, `getSave()` merged `endings`, `setSave()` `endings` merge, and `#btn-reset-progress` `fresh.endings`.
   - Add any new Ch. 5 carry-over badge emojis to `#progress-summary`.
3. **In `chapterfour.html`:**
   - `NEXT_CHAPTER_FILE` is already `'chapterfive.html'`, so `#btn-next-ch5` automatically detects it! Update `#btn-next-ch5` label if desired (and add `ch5` to `endings` merge if Ch. 4 writes/reads it).
4. **In Chapters 1–4 (optional continuity):**
   - Add `ch5` future→past deja-vu lines/toasts if a Ch. 5 choice alters the past timeline.
   - Add `ch5: {}` to `HMTE_CORE` `endings` merge across Chapters 1–4 so saving from an earlier chapter never drops `ch5` endings! *(Important catch!)*
5. **Audio Regeneration:**
   - Extract all new EN + BN lines into `audio_lines.json` (`Missing BN mappings: 0`).
   - Verify new Bengali lines with `bn_tts_script.py` (`0` Latin/digits).
   - Run: `python generate_audio.py --bn-male 9 --bn-female 12 --bn-speed 0.93 --bitrate 128` (no `--overwrite` needed for new clips only).
6. **Verification:**
   - CSS braces balanced, JS syntax valid, no duplicate HTML IDs or `BN_MAP` keys.
   - Dual cookie + `localStorage` fallback preserves `ch5` endings & flags (check serialized cookie `< 3800` bytes).
   - `audio/manifest.js` matches disk MP3s (`100%` hit rate, `0` missing, `0` empty, `0` orphans).

---

## J. Ready-to-Paste AI Prompts

### Prompt 1 — Build Chapter 5 (`chapterfive.html`)
> Use the *Help me to escape!* Game Bible above as the strict spec. Create a standalone `chapterfive.html` continuing directly from the Chapter 4 dawn letter hook (*"Check the back gate at dawn"*). Keep the exact `HMTE_CORE` (`hmte_save_v1`, `hmte_save_c1`, `hmte_hints_v1`), `window.__HMTE_SHELL` fullscreen compatibility (`.fs-btn`, `wantFullscreen`), `1280×720` canvas + mobile-landscape shell, `Noto Serif Bengali` styling, `Static MP3 | Browser` voice settings only (`bnSid` male=`9`, female=`12`), Next-gated endings (`pendingEndAction`), `mild`/`horror`/`extreme` `MODE_CONFIG`, persistent `note500`/`coin10` carry-over (no soft-locks!), natural everyday Bengali `BN_MAP` (`-লো`/`-বো`, `পারসেন্ট`, `।`), and 3–5 endings including at least 1 secret/continuity ending tied to earlier `storyFlags`.

### Prompt 2 — Integrate the Current `chapterfive.html` Draft
> I already added `chapterfive.html` to the folder. Following Section H.5 (all 10 integration gaps) and Section I of the Game Bible, fully align `chapterfive.html` with `HMTE_CORE` (`hmte_save_v1`, `hmte_save_c1`, `hmte_hints_v1`, `endings.ch5`, `storyFlags.hasCoin10` / `ch3DrankChai` / `ch4CoinUsed` / `ch4LetterFound` / `hasNote500`), unify `mild`/`horror`/`extreme` mode & `en`/`bn` language sync, add `Noto Serif Bengali`, SVG favicon, `.fs-btn` + `__HMTE_SHELL` fullscreen, `Static MP3 | Browser` voice settings (`bnSid` `9`/`12`/`5`/`0`/`13`), Next-gated endings (`pendingEndAction`), and consistent Bengali spellings (`অভিক`, `কালাইন`). Then index `chapterfive.html` in `index.html` (`CHAPTER_CATALOG`, `HOME_BN_CHAPTERS`, `#progress-summary`, reset), add `ch5: {}` to `endings` merges in **Chapters 1–4**, extract only Ch. 5's new EN+BN lines, generate their static MP3s (`python generate_audio.py --bn-male 9 --bn-female 12 --bn-speed 0.93 --bitrate 128` without `--overwrite`), and verify everything with 0 failures.

### Prompt 3 — Translate & Generate Only New Voices
> Audit all spoken EN lines in the HTML files against `BN_MAP` using natural everyday conversational Bengali (`-লো`/`-বো`, `পারসেন্ট`, `২ নম্বর`, `।`). Keep existing spoken strings untouched so existing MP3s are reused. Run `bn_tts_script.py` checks (0 stray Latin/digits) and run `python generate_audio.py --only all --overwrite-bn --bn-engine edge` for Neural Bengali + new English clips. Confirm 100% manifest-to-MP3 hit rate.

---

## K. Completed Updates Log (Chapters 5 & 6 + Bus Ticket Scene + Neural Bengali Audio)

- **Chapters 5 & 6 Fully Integrated (`chapterfive.html`, `chaptersix.html`, `index.html`):**
  - Both chapters are indexed in `index.html` (`CHAPTER_CATALOG`, `HOME_BN_CHAPTERS`, `#progress-summary` badges `📸`/`🛡️`/`🏆`/`🔄`, `#btn-reset-progress`) and `ch5`/`ch6` `endings` are preserved across all 7 HTML files (`25` total endings; serialized cookie `2,004` bytes `< 3,800` byte cap).
  - Unified `HMTE_CORE`, `MODE_CONFIG` (`mild`/`horror`/`extreme`), `en`/`bn` language toggle, unified Settings Modal (`Static MP3 | Browser` only), fullscreen shell (`.fs-btn`, `wantFullscreen`), Next-gated endings (`pendingEndAction`), and Past–Future deja-vu across Chapters 1–6.
- **Chapter 3 → Chapter 4 Logic Fix (`chapterthree.html` & `chapterfour.html`):**
  - Added an interactive **Baba's Phone Call** scene during the Chapter 3 `kalain_ride` bus cutscene (Seat 14): Baba calls Abhik about the storm tripping Kalain's main breaker and tells him the exact sequence (`2 → 4 → 1 → 3`), which Abhik visually jots in pencil onto the back of his fresh `₹50` Kalain bus ticket (setting `ch3BabaCodeNoted: true`) while confirming Mashi's `7 - 4 - 2` trunk tag in his backpack zipper.
  - Updated `chapterfour.html`'s ticket inspection modal caption to match the bus call.
- **Direct Next-Chapter Transitions (Chapters 1→2→3→4→5→6):**
  - Removed `file://`-breaking `fetch()`/`HEAD` probes from `chapterfour.html` and `chapterfive.html` so finishing any playable chapter opens the next chapter directly (`1→2`, `2→3`, `3→4`, `4→5`, `5→6`).
- **100% Local Piper Per-Character Cast (`generate_audio.py`, `bn_tts_script.py`, `audio/manifest.js`):**
  - Completely replaced the previous Narrator voice (`en_US-hfc_female-medium` / BN `sid=12`) and assigned 7 distinct, non-overlapping character voice groups synced identically across all 7 HTML files (`getStaticUrl` / `manifest.js`):
    - **Narrator / Hint / Letter (`narrator`)**: EN `en_GB-alan-medium` (`0.96x`) | BN `bn_BD-google-medium` `sid=11` (`0.93x`)
    - **Abhik (`abhik`)**: EN `en_US-hfc_male-medium` (`1.00x`) | BN `sid=9` (`0.96x`)
    - **Guddi (`guddi`)**: EN `en_US-amy-medium` (`1.02x`) | BN `sid=15` (`0.98x`)
    - **Mashi / Mashi (Call) (`mashi`)**: EN `en_US-hfc_female-medium` (`0.93x`) | BN `sid=6` (`0.93x`)
    - **Baba / Haridas / Nitai Da (`elder`)**: EN `en_US-ryan-medium` (`0.90x`) | BN `sid=13` (`0.90x`)
    - **Bishu Da / Rafiq / Chaiwala / Clerk / Conductor / Lineman / Cyber Officer / Electric Dept / Para (`staff`)**: EN `en_US-ryan-medium` (`0.98x`) | BN `sid=5` (`0.95x`)
    - **Caller — Ch. 6 Scammer (`caller`)**: EN `en_US-ryan-medium` (`1.08x`) | BN `sid=10` (`1.06x`)
