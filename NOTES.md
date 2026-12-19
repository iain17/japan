# Japan Trip Planner — Agent Context & Handoff Notes

Live site: **https://iain17.github.io/japan/** (`index.html`, GitHub Pages from `main`)  
Repo: **https://github.com/iain17/japan** (push via `gh auth token --hostname github.com` as `iain17`; `~/.ssh/teckel` authenticates as `itsTeckel` and is denied push access).

## 1. Trip Overview & User Preferences
- **Full trip:** Wed Feb 3 – Sat Feb 27, 2027 (24 nights; CDG 18:40 → Haneda Thu Feb 4 16:10; Fri Feb 5 Tokyo jet-lag recovery near Shinagawa/Hamamatsucho).
- **This planner's focus:** **Sat Feb 6 – Tue Feb 9, 2027 (3 nights)** with Ronan — comparing Hokkaidō vs. Main-Island (Tōhoku / Nagano) winter options, before continuing south (Feb 10–27: Kyūshū incl. Dazaifu plum blossoms, Onomichi / Shimanami Kaidō, Kurashiki Bikan Historical Quarter, Kyoto plum blossoms, Tokyo + optional Kawazu-zakura).
- **Calendar constraint:** **Sat Feb 6, 2027 is Lunar New Year's Day** — colliding directly with Sapporo Snow Festival weekend. Famous spots (Sapporo, Zao, Jigokudani, Otaru, Biei) will be peak-crowded.
- **Preferences:**
  - Loves **winter nature walks, shrines/temples, dramatic scenery, and fun snow activities together** (NO skiing; snow tubing, snowshoeing, winter canoeing/kayaking, coal-stove trains, kotatsu boats are great).
  - **Onsen is a nice-to-have**, not required every day.
  - Wants **quiet, off-the-beaten-track places** and good-guest manners (Japan Guide overtourism rules: forward big suitcases via *takkyubin*, travel with small backpack for Feb 6–9, never trespass on snow-covered Biei farmland).
  - **Nervous about snow driving / getting stranded** → daylight driving only (sunset ~16:50), clear Plan B per route, and strong **0 km driving car-free options** up front. (Main-island Pacific corridors like Kōriyama/Aizu or Hiraizumi/Ichinoseki are fine with a 4WD; Aomori/Tsugaru & Gassan Rt 112 carry whiteout risk.)
  - Wants atomic **"Wake-to-Pillow" micro-steps** (wake time, exact station/bus/flight, car pickup buffer, drive times) with realistic transit + waiting times and costs in **€ + ¥** (€1 ≈ ¥165).
  - **Driving license rule:** French/Swiss/German license requires an official **JAF Japanese translation** (IDP NOT accepted); UK/US uses a **1949 Geneva Convention IDP**.

## 2. Wanderlog Sync State
- Plan URL: `https://wanderlog.com/plan/ybanpmkihqxilyia/trip-to-japan` (`trip_id: 19095494`), edited via `~/.pi/agent/skills/wanderlog/scripts/wl.py`.
- **Rule:** Never delete user POIs — move unused POIs out of day plans into region lists instead.
- Current state:
  - `Sapporo & Hokkaidō` (`326822095`): holds all original + 11 new POIs (Hill of the Buddha, Takino Park, Lake Shikotsu, Marukoma, Oyunuma, Chikiumisaki/Cape Chikyū, Upopoy, Kojohama, KAI Poroto, Chapel on the Water, Lake Shikaribetsu) plus moved scratch stops (`Jozankei`, `Kappabuchi`, `Sounkyo`, `Asahikawa`).
  - `Hiroshima` (`958277116`): added `Kurashiki Bikan Historical Quarter`.
  - **Feb 6–9** currently holds the tentative **Pacific & Caldera** loop with tentative hotels pinned each night (`Nakamuraya Ryokan`, `Kyukamura Shikotsuko`, `Kojohama Onsen`) and `Upopoy` on Tuesday Feb 9 (`CTS → Fukuoka ~15:00`).

## 3. Verified Ground Truth (Checked Against Primary Sources)
These facts were verified during 4 adversarial Mixture-of-Agents rounds (`Opus 5.5` + `Gemini 4 Argon` + `Kimi K3`, final verdict `CONVERGED — NO MATERIAL DEFECTS`, `0 P0 / 0 P1`):

- **Closed in winter / day-of-week traps:**
  - **Upopoy (Shiraoi):** **Closed Mondays** (Feb 8, 2027 is Monday) → always schedule Tuesday morning.
  - **道道141号 樽前錦岡線 (Shikotsu → Noboribetsu shortcut):** Closed **2026-11-09 – 2027-04-12** → route via `Rt 276` (`[42.705, 141.535]`) → Tomakomai-Nishi IC → Do-O Expwy (71.4 km).
  - **Northern Rt 341 (Kazuno/Hachimantai → Tamagawa):** Closed Nov–Apr → route `t2` Sun via Tōhoku Expwy → Morioka IC → Shizukuishi (`[39.6961, 140.9747]`) → Rt 46.
  - **Nakayama Pass (Rt 230):** Avoid in snow; `b` Mon requires **both** Chitose IC (`[42.825, 141.615]`) and Noboribetsu (`[42.456, 141.180]`) `via: true` waypoints so OSRM stays on Do-O Expwy + Rt 36/37 (205.7 km).
  - **Chapel on the Water (Tomamu):** Public viewing is **evening-only (~20:00–21:30)**, not daytime.
  - **Oyunuma road & footbath:** Road closed in winter; trail/footbath status varies (marked 🟡).
  - **Jozankei Yukitōrō / Otaru Snow Light Path / Shikotsu Ice Fest / Stove Train weekday times / Iiyama Kamakura 2027 dates:** All marked 🟡 verify once 2027 schedules publish.
- **Official winter bus & rail timetables verified:**
  - **JR Bus Tōhoku (`Hakkōda-gō`, 11/12–3/31):** 3 runs/day, reserve from Aomori/Shin-Aomori, covered by JR East Tōhoku Pass (€185 / ¥30,000). Southbound Bus 6: Shin-Aomori `11:10` → Ropeway `12:15` → Sukayu `12:30` (last southbound bus!). Northbound Bus 1: Sukayu `10:55` → Ropeway `11:08` → Aomori `12:03` (Bus 3 Ropeway `13:43`).
  - **JR East Shinkansen (`t3`):** Sat `Hayabusa 53` (`07:08 → 10:15`, runs Feb 6, 55m buffer) or `Hayabusa 3` (`07:32 → 10:52`); Tue `09:51` JR local Hirosaki → `10:29` Shin-Aomori → `Hayabusa 16` (`10:39 → 14:08` Tokyo).
  - **Akan Bus (`Line 30`, 2025-04 revision):** Sun Bus 103 Kushiro `10:10` → 丹頂の里 GRUS (`[43.1434, 144.1491]`) `11:22` (→ Akanko `12:10`); Bus 107 `16:02` → Akanko BC `16:50` (note: Tsurui has no direct bus to Lake Akan, and Airport Liner skips GRUS). Tue Bus 104 (`09:45` hotel pickup / `10:20` BC → `11:30` KUH, no reservation) for `13:45+` ANA/JAL flights; bookable Airport Liner 2 (`11:50 → 13:10`) fits `15:25+` flights only.
  - **Hokkaidō Chūō Bus (`c` Mon):** Runs Shikotsu Kohan ↔ Chitose Stn ↔ New Chitose Airport (no Minami-Chitose stop; 3 min JR to Minami-Chitose for Ltd Exp Hokuto).
- **Verified OSM coordinates (within 2–5 m):** Hakkōda Ropeway base `[40.6809, 140.8317]`, KAI Tsugaru `[40.5118, 140.5743]`, Goza-no-ishi Shrine `[39.7516, 140.6505]`, Lake Mashū First Observatory `[43.5570, 144.5074]`, Mont Haguro 5-Story Pagoda `[38.7048, 139.9676]`, Silo Observatory `[42.6258, 140.7997]`.
- **Toyota Rent a Car English URL:** `https://rent.toyota.co.jp/eng/` (HTTP 200; `/global_eng/` is 404).

## 4. Architecture & Asset Rules (`index.html`)
- **Single-file app** (`index.html`) + same-origin `frames/*.jpg` and `clips/*.mp4` (always host hotlink-protected photos like `media.hoshinoresorts.com` locally in `frames/`!).
- **Map tiles:** Default **Esri World Topo** (clean English labels + terrain, zero API key; NEVER use CartoDB `{r}` tiles — they show an `API KEY REQUIRED` watermark), plus **OpenStreetMap** and **Esri Satellite** switcher.
- **OSRM routing:** `getChainLegs()` issues **one single multi-waypoint request** per route (never parallel per-leg requests — public OSRM rate-limits bursts).
  - Micro-steps (`micro: true`) are skipped from the driving chain **unless** `via: true` (used intentionally for highway bypass waypoints & CTS Rental Village). Never regex-match emoji without the `/u` flag (UTF-16 surrogate-pair collision).
  - OSRM failure falls back cleanly to `"Drive time unavailable offline"` (never `"Short walk"`).
- **Photos:** Visually inspect every new photo or extracted video frame before shipping (never trust blind YouTube timestamps or Wikimedia filenames without viewing). Keep winter-appropriate shots only.
- **Local state:** `localStorage` persists `hokkaido_route`, `hokkaido_step`, `hokkaido_tl_choices`, `hokkaido_stay_choices`, `hokkaido_day_notes`, and `hokkaido_checks`.

## 5. Open / Next Work for Future Agents
1. **Extend to Feb 10–27 (rest of the Japan trip):** Once Iain & Ronan pick their Feb 6–9 winter plan (Hokkaidō vs. Tōhoku vs. Nagano), build out the Feb 10–27 southbound/northbound itinerary (Kyūshū + Dazaifu plum blossoms, Onomichi / Shimanami Kaidō, Kurashiki, Kyoto plum blossoms, Tokyo + optional Kawazu-zakura) and sync it to Wanderlog.
2. **Finish atomic micro-steps on secondary routes:** `a`, `t3`, `t4`, `e1` have crisp Wake-to-Pillow micro-steps; secondary routes (`ab`, `b`, `c`, `d`, `t1`, `t2`) can get full micro-step breakdowns if any of them becomes the finalist.
3. **Swap remaining stand-in/summer photos:** If better winter Commons/free shots become available for Hakodate/Chūson-ji/Geibikei/Akan/Blue Pond/Kanagi, inspect on a contact sheet and swap in.
4. **Booking window (now / Dec 2026 → Jan 6, 2027):** JR East Shinkansen seats for Feb 6 open **Jan 6, 2027 10:00 JST**; book refundable rooms immediately for the chosen route (especially Sapporo Snow Fest Sat, Sukayu, Togakushi shukubō, or Nyūtō).
