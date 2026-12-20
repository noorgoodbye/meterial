# guid_google.md — Complete Project Memory, Editing Guide & Handoff

> **Purpose:** Is file mein is chat/workspace ki saari memories, editing rules, character standards, asset/material mapping, rendering pipeline, bug fixes, completed reels, aur latest status save hai. **Har naye chat mein pehle is file ko padh kar hi kaam shuru karo.**

---

## 0. Lightweight Workspace & GitHub-First Rule (CRITICAL — MUST FOLLOW)

- **GitHub Source Repo (Public):** `https://github.com/noorgoodbye/meterial` (`main` branch)
  - Guide / Memory URL: `https://raw.githubusercontent.com/noorgoodbye/meterial/main/guid_google.md`
  - Materials ZIP URL: `https://raw.githubusercontent.com/noorgoodbye/meterial/main/meterials.zip`
  - Skill file URL: `https://raw.githubusercontent.com/noorgoodbye/meterial/main/ff-short-editor%20(1).skill`
- **Workspace Hamesha Khali / Lightweight Rakho (Anti-Lag Rule):**
  1. Jab bhi **nayi video** banani ho, pehle workspace mein rakhi **purani MP4/JPG videos, temp `.build_*` folders aur unused assets delete karo** (`rm -f public/*.mp4 public/*.jpg && rm -rf public/assets .build_*`).
  2. Sirf zaroorat ke waqt GitHub se `meterials.zip` (ya specific file) temporary folder mein download/extract karo, video render karo, **final MP4 + poster `public/` mein rakho**, aur temp files saaf kar do.
  3. **`src/App.tsx`** mein **sirf 1 current active reel** dikhao (9–10 purani reels ek saath preload mat rakho taaki mobile Chrome hang/crash na ho).
  4. **GitHub par sirf skill/guide (`guid_google.md`) update karo** jab bhi koi nayi editing trick, bug fix, ya user preference seekho. (Badi videos GitHub par mat bharo jab tak user khud na bole.)
  5. **Security:** Kabhi bhi GitHub token kisi file, git config, ya `.env` mein save mat karo.

---

## 1. User Preferences & Non-Negotiable Rules

1. **Language:**
   - Chat replies: **Hinglish**, chhote aur seedhe (2–3 sentences, bina extra jargon ke jab tak user detail na maange).
   - Video subtitles / captions / on-screen text: **100% Hinglish ONLY — ZERO Devanagari / Hindi script.**
2. **Fonts & Captions:**
   - Kabhi patla/thin font (jaise `LiberationSans` / default Arial) use mat karo.
   - Hamesha **ultra-bold `Poppins Black (900)`** (`Poppins-Black.ttf` / `Poppins-ExtraBold.ttf`) use karo.
   - Reference style captions: **Word-by-word (1–2 words pop-up fast)**, heavy dark stroke + drop shadow, glossy gradient highlights (yellow/gold, red, cyan/blue, white).
   - Floating captions — ugly plain boxes mat lagao.
3. **Editing & Motion Style (Rusher Reel Golden Reference):**
   - Reference file: `public/assets/aistudio/rusher_3_points_reel_ec7e65e8.mp4`
   - **Slide-up from bottom** spring entrance transitions (har board/card/element neeche se smooth spring ke saath aata hai).
   - **Glossy 3D royal-blue beveled boards** (`"Important points !!"`, `"3 Easy Steps !!"`) with yellow glow/highlight border.
   - **Dark-navy yellow-bordered summary cards** (`ID CHECKLIST`, `4 BIG BENEFITS`) with matte black **speed-wedge bars**.
   - **Animated `+ Follow → Following ✓` morph button**.
   - **Sound Effects (SFX):** Voiceover ke saath synced crisp stereo SFX — whooshes, pops, dings, click chord, coin ping, sparkle, electric zap, bass booms (exact Rusher-reel energy).
   - **Voice Sync:** Audio timing `ffprobe` + `ffmpeg silencedetect (noise=-32dB, d=0.18)` se exact match karo — voice aage aur screen peeche kabhi nahi honi chahiye.
4. **No Fake/Unwanted Intros or Visuals:**
   - Unwanted intros jaise `"Suno suno!"` hatao jab user mana kare — seedha hook line se start karo.
   - Pointing hand (`meterials/pngwing.com.png`) frame `0.0` par nahi aana chahiye — **strictly usi exact word par aaye** (e.g., `"tumhari"` bolne par `0.30–1.10s`).
   - **NO sharp map & NO avatar/enemy pins** jab user blur-only map bole (background sirf smooth blurred Bermuda map).
   - Custom images/posters (e.g. jersey, squad banner) ko **full-screen dynamic zoom** + light sweep ke saath clean dikhao, **zero text overlap**.
5. **Preview / QA Discipline:**
   - Full render se pehle **preview / QA key frames** extract karke `view_file` se visually check karo (text cut, overlap, hand shapes, safe zones, font weight).
   - Final reply se pehle `public/<reel>.mp4` aur poster check karo, scratch build dirs (`rm -rf .build_*`) delete karo, `compile_applet` + `lint_applet` run karo, `restart_dev_server` aur `curl -sI` HTTP `200 OK` check karo.
6. **File Safety:**
   - Existing completed reels (`public/*.mp4`) bina poochhe delete ya overwrite mat karo.
   - Short captions maangne par **2–3 punchy lines + 4–5 tight hashtags** hi do (lamba paragraph mat likho).

---

## 2. Latest Work Completed (Last State as of 2026-12-20)

### Latest Reel: **Beast Battle Org Recruitment Reel (`v5`)**
- **Live Files:**
  - `public/beast_battle_org_reel.mp4` (`1080×1920`, `30fps`, `h264 High`, `yuv420p`, `aac 48kHz stereo 192k`, `39.67s`, `17,503,024 bytes`)
  - `public/beast_battle_org_poster.jpg` (extracted at `t=3.8s`, `191,853 bytes`)
- **App Preset (`src/App.tsx`):**
  - Default active key: `'bb-org'`
  - `videoSrc: '/beast_battle_org_reel.mp4?v=5'`
  - `poster: '/beast_battle_org_poster.jpg?v=5'`
  - `defaultDuration: 39.65`
- **All v5 Fixes Applied & Verified:**
  1. `"Suno suno!"` voiceover se cleanly trimmed (`0.86s` cut + 30ms fade-in) — starts straight on `"Agar tumhari..."`.
  2. Pointing finger hand (`meterials/pngwing.com.png`) strictly `"tumhari"` (`0.30–1.10s`) par pop hota hai.
  3. Ultra-bold `Poppins Black (900)` word-by-word (1–2 words pop-up) Hinglish captions.
  4. Blur-only Bermuda map backdrop everywhere — zero sharp map, zero avatar/enemy pins.
  5. Full-screen 4-member squad banner (`meterials/squad_banner.png`) with dynamic zoom (Scene 2: `4.28–10.54s` & Finale: `37.14–39.65s`).
  6. New uploaded **Beast Esports 2026 white jersey poster** (`public/assets/aistudio/IMG_20261219_211445_cfe54a3f.png`, `1728×2304`, 3:4) displayed full-screen keeping its original white studio layout (`31.66–32.90s`), shifted upward (`H / 2 - 115`, `fitS = Math.min(W / jw, (H - 260) / jh) * 0.98`) with `"ORG JERSEY"` caption at `y = 1735` — **zero overlap** with `"CUSTOM TEAM JERSEY • BEAST ESPORTS"`.
  7. Fixed **Pilot Boy** character rig (matching `Record_2026-12-18-01-53-00_...mp4`): real peach-skin open hands with 5 spread fingers + pointing index hand, thick dark stick-arms from orange jacket cuffs, flapping red scarf tail, sleek tight brown aviator cap with rounded ear-pads (no mushroom ears), glossy cyan goggles, real lip-sync mouth, eye blinks, expressive eyebrows, soft **radial white aura gradient**.
- **6 Synced Chapters (`bb-org` v5):**
  - `0.00–4.28s`: Hook (`"Agar Tumhari"`) + Pointing Hand + Fixed Pilot Boy + Glossy Blue `"Important points !!"` Board
  - `4.28–10.54s`: Full-Screen 4-Member Squad Banner + Dynamic Zoom (`KHATARNAK TEAM`)
  - `10.54–17.56s`: `"3 Easy Steps !!"` + `+ Follow → Following ✓` + Comment `"ORG"`
  - `17.56–25.96s`: `ID CHECKLIST` Speed-Wedge Bars + Clips Review + Story Ring
  - `25.96–34.38s`: `4 BIG BENEFITS` (Scrims, Fixed Salary, **White Beast Esports 2026 Jersey**, Free Recharge) + Coin/Zap SFX
  - `34.38–39.65s`: Grand Finale Squad Banner + Confetti + `ORG` CTA
- **Last Short Caption Given:**
  > Beast Battle Org ke liye tagdi squad chahiye! 🔥
  > Like, Follow karo aur comment mein **"ORG"** likho — apni ID pe clips upload rakhna.
  > `#BeastBattleOrg #FreeFireIndia #FreeFireEsports #FFSquad #EsportsRecruitment`
- **Last Question Answered (New Kit Received):**
  - User ne `Reel_Studio_Kit_Complete_Guide_63570d77.pdf` + `CLAUDE_966cb5dc.md` + `claude_reels_guide_a767121b.pdf` bheja aur poocha kya hum is kit ka style/workflow use kar sakte hain.
  - Answer: **Haan!** Cream/crimson Reel Studio Kit workflow aur rules hum directly use kar sakte hain. **Sirf Otto Instagram auto-post connector** yahan connect nahi hoga (download karke user khud upload karega).

---

## 3. Dual Editing Style Modes Available

### Mode A: **Rusher / eSports Gaming Reel Style** (Used for `Beast Battle Org`)
- Background: Smooth blur-only Bermuda map (`meterials/explain map.png`), dark teal-navy vignette.
- Boards: Glossy 3D royal-blue beveled cards with yellow glow border + dark-navy summary cards with matte black speed-wedge bars.
- Character: Fixed 2D **Pilot Boy** (5-finger open hands, pointing hand, red scarf, sleek aviator cap, glossy cyan goggles, lip-sync, blinks, eyebrows, radial white aura).
- Font: `Poppins Black (900)`, word-by-word 1–2 word pop-ups, thick dark stroke + glossy gradient.
- SFX: Crisp stereo whooshes, pops, dings, click chord, coin ping, sparkle, zap, bass booms.

### Mode B: **Reel Studio Kit Style** (from `CLAUDE_966cb5dc.md` & `Reel_Studio_Kit_Complete_Guide_63570d77.pdf`)
- Format: Always `1080×1920 (9:16)`, `30 fps`, `H.264`, `yuv420p`, `AAC audio`.
- Colors: Alternate **Cream (`#F8E4B0`)** and **Crimson Red (`#AC080E`)** scenes.
- Typography: Bold sans-serif (`Inter Black` or `Poppins Bold/Black`), large size, red/white highlights, occasional outline text. Max 3–4 lines per screen.
- UI Elements: Step pills (`STEP 01`), clean rounded cards, terminal boxes, checklists, icons, bottom progress bar (`INTRO / STEPS / START`).
- Motion: Slide-up + fade, card pops, staggered element reveals, crisp fast scene cuts synced to voice pauses.
- **Safe Zones (strict):** Top `220 px` khali, Bottom `340 px` khali, Left/Right margin min `80 px`.
- Workflow:
  1. Topic + length confirm karo (default `30–45s`).
  2. Hinglish script likho (strong hook in first `3s`, 1 line = 1 idea).
  3. Voiceover audio mile toh `ffprobe` (duration) + `ffmpeg silencedetect (noise=-32dB, d=0.18)` se exact timing nikalo.
  4. Frames render karo + subtle SFX (`whoosh`, `pop`, `typing click`, `check ding`) mix karo.
  5. Full render se pehle 3–4 preview frames dikhao/check karo.
  6. Final MP4 `public/<name>.mp4` mein save karo + poster JPG extract karo + `src/App.tsx` mein preset add karo.
- Note: **Otto / MCP Instagram connector** (`claude_reels_guide_a767121b.pdf`) is environment mein supported **nahi** hai — video manually upload karna hoga.

---

## 4. Assets & Materials Inventory (Exact Paths)

### `/meterials/` *(spelling dhyan rakho: `meterials`, NOT `materials`!)*
| File | Size | What It Is / How To Use |
| --- | --- | --- |
| `bb_logo.png` | ~233 KB | Beast Battle Org logo (top pill & finale) |
| `squad_banner.png` | ~4.86 MB | **4-member squad banner** — full-screen with dynamic zoom for team recruitment/finale |
| `explain map.png` | ~7.15 MB | Bermuda map *(filename has a space!)* — **use blurred only** unless sharp map explicitly asked |
| `pngwing.com.png` | ~1.24 MB | Real **pointing finger hand** — trigger ONLY on `"tumhari"` / `"tum"` / pointing line, never at `t=0` |
| `enemy_pin.png` | ~162 KB | Enemy map pin (skip when user says no avatar/enemy pins) |
| `glue.png` | ~470 KB | Gloo wall graphic |
| `knock_icon.png` | ~104 KB | Knock icon |
| `loot_box.png` | ~124 KB | Loot box graphic |
| `rusher.png` | ~5.13 MB | Rusher character PNG |
| `sniper.png` | ~5.18 MB | Sniper character PNG |
| `nader.png` | ~5.07 MB | Grenader character PNG |
| `secoundry.png` | ~1.61 MB | Secondary/Support character PNG *(exact spelling `secoundry`)* |
| `narrator.png` | ~6.17 MB | Narrator PNG |
| `narrator1.png` | ~5.73 MB | Alt Narrator PNG |

### `/public/assets/aistudio/` (User Uploads & Reference Files)
- **New Beast Esports 2026 Jersey (white studio poster, 1728×2304, 3:4):**
  `public/assets/aistudio/IMG_20261219_211445_cfe54a3f.png`
  *(Preserve full original white poster layout; shift up so bottom caption has zero overlap.)*
- **Rusher Editing & SFX Golden Reference:**
  `public/assets/aistudio/rusher_3_points_reel_ec7e65e8.mp4`
- **Pilot Boy Character & Clock Animation Reference:**
  `public/assets/aistudio/Record_2026-12-18-01-53-00_1c337646f29875672b5a61192b9010f9_347885f7.mp4`
- **Reel Studio Kit Files:**
  - `public/assets/aistudio/CLAUDE_966cb5dc.md`
  - `public/assets/aistudio/Reel_Studio_Kit_Complete_Guide_63570d77.pdf`
  - `public/assets/aistudio/claude_reels_guide_a767121b.pdf` *(Otto MCP guide — not applicable here)*
  - `public/assets/aistudio/Instagram_Reel_Master_Prompt_Process_ac6896e0.pdf`

---

## 5. Pilot Boy Rig Specs (So It Never Breaks Again)

- **Head:** Sleek tight dark-brown aviator cap hugging the head with compact rounded ear-pads (**NO giant mushroom ears**).
- **Goggles:** Glossy cyan aviator goggles on forehead/cap band with crisp white specular highlights.
- **Face:** Big expressive eyes with periodic blinks, animated eyebrows matching voice tone, pink cheek blushes, real lip-sync mouth driven by audio RMS/amplitude JSON.
- **Scarf:** Bright red scarf around neck + flowing red scarf tail flapping to the right.
- **Body:** Orange sleeveless/short-sleeve aviator jacket with yellow/orange chest pockets, white center zip stripe, dark-brown belt with gold buckle, dark teal shorts/skirt, dark stick legs + rounded brown shoes.
- **Arms & Hands (CRITICAL):** Thick dark stick-arms coming out of the orange jacket shoulder cuffs, ending in **real peach-skin hands with 5 clearly spread fingers** (open waving hands) or a **clear pointing index hand** — **NEVER stumps/blobs**.
- **Aura:** Use a **fast radial white gradient aura** behind the character instead of `ctx.filter = 'drop-shadow(...)'`.

---

## 6. Technical Pipeline & Known Gotchas

### Environment Paths
- `ffmpeg`: `/usr/bin/ffmpeg`
- `ffprobe`: `/usr/bin/ffprobe`
- `python3`: `/usr/bin/python3`
- `node`: `/usr/local/bin/node`
- Pre-installed Chromium binary:
  `/ms-playwright/chromium_headless_shell-1247/chrome-headless-shell-linux64/chrome-headless-shell`

### Server & App Preview Architecture (`server.ts` + `src/App.tsx`)
- Express dev server runs on **port 3000** (`"dev": "tsx server.ts"`).
- MP4s served directly from `public/` with full HTTP `206` Range support and `Cache-Control: no-store`.
- Verified download endpoint: `GET /api/download/:filename` (only matches `/^[a-zA-Z0-9_-]+\.mp4$/`, sends `Content-Disposition: attachment` + `no-store`).
- Always bump cache-busting query string in `src/App.tsx` (`?v=5`, `?v=6`, etc.) whenever overwriting an existing MP4 or poster so the preview reloads fresh.

### Critical Performance & Safety Gotchas
1. **`ctx.filter = 'drop-shadow(...)'` kills software Chromium speed!** (~5.6s/frame vs ~0.11s/frame). Always use a radial gradient aura or drawn shadows in Canvas2D — renders 1,190 frames in ~2.3 min total.
2. **Never run `pkill -f chrome-headless-shell`** — it kills its own bash subshell.
3. **`ffmpeg` benign warning:** Reading `meterials/squad_banner.png` or `IMG_20261219_211445_cfe54a3f.png` prints an `Invalid PNG signature` warning (trailing metadata) but still exports crisp full-res JPEG/PNG frames.
4. **Always use `Poppins-Black.ttf` / `Poppins-ExtraBold.ttf` loaded via local HTTP server `/fonts/...`** (wait for `document.fonts.ready` before capturing frame 0).
5. **Final MP4 encoding flags:**
   `-c:v libx264 -pix_fmt yuv420p -profile:v high -preset medium -crf 18 -r 30 -c:a aac -b:a 192k -ar 48000 -movflags +faststart`
6. **File tool paths:** File tools use `/...` workspace root (`/src/App.tsx`, `/public/...`); shell `run_command` uses relative paths (`src/App.tsx`, `public/...`).
7. **Always clean up** scratch folders (e.g., `rm -rf .build_*`) after verification.

---

## 7. Previous Reels History *(Deleted Locally on 2026-12-20 — Keep Workspace Empty)*

> Mobile Chrome lag/crash rokne ke liye saari purani `public/*.mp4`, `public/*.jpg`, `public/assets/`, aur local `meterials/` delete kar di gayi hain. Source materials GitHub repo **`noorgoodbye/meterial`** (`meterials.zip`) se zaroorat padne par pull karo.

| Former File | Size | Description |
| --- | --- | --- |
| `beast_battle_org_reel.mp4` | ~17 MB | Last rendered (`v5`) — Beast Battle Org recruitment (`39.67s`, Pilot Boy × Rusher edit, white 2026 jersey) |
| `sunset_reach_reel.mp4` | ~3.3 MB | Creator Group Sunset → Reach proof (`11.4s`) |
| `creator_group_g2_reel.mp4` | ~18 MB | Creator Group G2 3D Plaza + 2D character (`24.87s`) |
| `beastzbattle_army_reel.mp4` | ~22 MB | `@beastzbattle.in` 1,320 → 1,00,000 Fauji 3D (`56.23s`) |
| `duo_134_dec18_reel.mp4` | ~6.1 MB | 18 Dec 134 Duo Matchmaker (`26.7s`) |
| `creator_group_reel.mp4` | ~4.1 MB | Creator Group Blue & White Explainer (`50.03s`) |
| `beastzbattle_story_promo.mp4` | ~3.3 MB | BeastzBattle IG Story Promo (`16.17s`) |
| `ff_bermuda_city_reel.mp4` | ~5.4 MB | Free Fire Bermuda Nagar Day 1 (`30.53s`) |
| `duo_matchmaker_part5.mp4` | ~5.5 MB | Duo Matchmaker Final Special (`30.73s`) |
| `rusher_3_points_reel.mp4` | ~18 MB | Golden reference Rusher 3 Points reel |
| `4v4_coordination_reel.mp4`, `4v4_mistakes_reel.mp4` | ~16 MB each | Earlier 4v4 reels |
| `duo_matchmaker_reel.mp4`, `part2`, `part3`, `part4` | 1.4–7 MB | Earlier Duo Matchmaker parts |
| `gt650_day1_reel.mp4` | ~2.2 MB | Earlier GT650 Day 1 reel |

---

## 8. Quick Resume Checklist (For Any New Chat)

1. Read `guid_google.md` (ya GitHub se: `https://raw.githubusercontent.com/noorgoodbye/meterial/main/guid_google.md`).
2. Purani koi video/file workspace mein ho toh pehle delete karo (`rm -f public/*.mp4 public/*.jpg && rm -rf public/assets .build_*`).
3. Confirm with user: **style** (Mode A: Rusher/Pilot Boy ya Mode B: Reel Studio Kit Cream `#F8E4B0` & Crimson `#AC080E`), **topic**, **length (30–45s)**, aur **voiceover MP3**.
4. Agar materials chahiyein toh seedha GitHub se `meterials.zip` temp folder mein pull + extract karo.
5. Build with `Poppins Black (900)`, 100% Hinglish, word-by-word pop-up captions, exact audio silence/lip-sync, crisp SFX, aur safe zones.
6. Extract & visually inspect key QA frames before full render.
7. Export single `1080×1920 @ 30fps` H.264/AAC MP4 + poster JPG into `public/`, aur **`src/App.tsx` mein sirf wahi 1 active video** rakho.
8. Remove `.build_*` scratch dir & temporary extracted materials, run `compile_applet` + `lint_applet`, call `restart_dev_server`, and verify HTTP `200 OK` + exact `Content-Length` via `curl -sI`.
9. Agar koi nayi trick/rule seekha ho toh GitHub par **`guid_google.md`** update karo.
10. Give a short, simple Hinglish reply (no jargon/paths unless asked).
