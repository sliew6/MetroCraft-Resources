# MetroCraft — Player Manual

Welcome to **MetroCraft**, an isometric city-building game for desktop browsers, tablets, and phones. Build cozy neighborhoods or sprawling skylines, balance power and water, complete city quests, host pop-up festivals, ride along inside your traffic, and customize your city with free content packs.

---

## Contents

1. [Quick Start](#1-quick-start)
2. [Screen Layout](#2-screen-layout)
3. [Controls (Desktop, Touch & Keyboard)](#3-controls-desktop-touch--keyboard)
4. [Build Tools & Landmarks](#4-build-tools--landmarks)
5. [Map Views & Day/Night Cycle](#5-map-views--daynight-cycle)
6. [How Your City Works](#6-how-your-city-works)
7. [Difficulty Modes](#7-difficulty-modes)
8. [Budget, Taxes & Bankruptcy](#8-budget-taxes--bankruptcy)
9. [Quests, Reward Buildings & Festivals](#9-quests-reward-buildings--festivals)
10. [Store & Packs](#10-store--packs)
11. [Sharing & Multiplayer (Postcard Tours, Relay & Challenges)](#11-sharing--multiplayer-postcard-tours-relay--challenges)
12. [Saving, Auto-Resume & Offline Play](#12-saving-auto-resume--offline-play)
13. [City Planning Tips](#13-city-planning-tips)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Quick Start

A new city starts on a **`128 × 128`** map in **Jan 2026** (with **`$25,000`** when finite funds are enabled). On your very first visit, **Welcome — Name Your City** opens automatically with a random suggested name (click **Random** to shuffle, or type your own) and lets you pick your starting mode and terrain.

1. **Place power** *(Standard & Full modes)*: Pick **Wind Turbine** (`5`, `$600`, `+60 MW`) for a clean, affordable start, or **Coal Plant** (`4`, `$3,000`, `+600 MW`) for larger towns.
2. **Lay roads**: Pick **Road** (`R`, `$20/tile`) and drag L-shaped streets. Drag straight across water to build a **Bridge**.
3. **Zone neighborhoods**: Drag **Residential** (`1`), **Commercial** (`2`), and **Industrial** (`3`) along your roads.
4. **Connect power** *(if enabled)*: Power flows orthogonally (`N/E/S/W`) between plants, power lines, and adjacent zones. **Grass, roads, and parks do not conduct power on their own**—use **Power Line** (`E`) to bridge gaps across them.
5. **Press Play or speed up**: Pick **`1×`**, **`2×`**, or **`3×`** in the top bar. Homes, shops, and factories will sprout and vehicles will begin driving your streets.

---

## 2. Screen Layout

### Top Bar
Every toolbar button uses a clean **icon with an instant hover tooltip** showing its name, cost, and hotkey.

- **Left side (City stats):**
  - **City Name**
  - **Cash** & **Net/mo** *(income minus upkeep; hidden in Free Build)*
  - **Pop** *(total population)*
  - **Pwr** *(demand / supply MW; hidden when Power is off)*
  - **H2O** *(demand / supply water; hidden when Water is off)*
  - **RCI Demand Bars** (**R** green, **C** blue, **I** amber — bars above center mean growth demand; red below means negative demand)
- **Right side (Alerts & controls):**
  - **Alert Badges** *(Brownout, Low Water, dry L2+, Deficit, BANKRUPT)*
  - **Date** *(month & year)*
  - **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y` — last 20 build/bulldoze actions)
  - **Play / Pause & Speed** (`1×`, `2×`, `3×`)
  - **Budget**, **Mode**, **Store & Packs**, **Time-Lapse**, **Social** *(globe icon)*, **Save / Load**, **Center Camera**, **Fullscreen** *(when supported)*, and **New Map**

### Left Tool Dock
Tools are grouped by **Tools**, **Roads**, **Power**, **Water**, **Nature**, and **Zones**. Groups for disabled features hide automatically.
- **Desktop & tablet landscape:** Compact 2-column icon rail on the left.
- **Portrait tablets & phones:** Scrollable horizontal strip along the bottom.

### Right View Rail
Collapsible slim icon rail (auto-collapsed on narrow screens; collapsing returns to **Normal** view).
- **Overlays:** **Normal**, **Power**, **Water**, **Traffic**, **Land Value**, **Pollution**, **Zones** *(plus a color legend beneath the active view)*.
- **Actions:** **Follow Car** *(shows active vehicle count)*, **Sky** *(Auto / Day Lock / Night Lock)*, and **Festival** *(Balloons / Lanterns / Fireworks with countdown badge)*.
- **FPS** readout at the bottom.

### Other HUD Panels
- **City Quests (`★`):** Collapsible star pill with **Active**, **Done**, and **Packs** tabs, **Town Pride (`★`)** score, and a shortcut to **Store & Packs**.
- **Minimap:** Interactive `128 × 128` overview in the bottom-right corner *(click or drag to jump; collapsible)*.
- **Tile Inspector:** Appears at the bottom-left when clicking a tile with **Inspect** (`Q`).
- **Drag Pill:** Appears at the bottom-center while placing roads, zones, or buildings to show tile count, total cost, and **Water Pump shoreline bonus** (`+3×`).

---

## 3. Controls (Desktop, Touch & Keyboard)

### Desktop Mouse & Camera
| Action | Control |
| --- | --- |
| Pan | Right-drag, Middle-drag, `W`/`A`/`S`/`D`, or Arrow keys |
| Zoom (toward cursor) | Mouse wheel (`0.4×` to `2.5×`) |
| Center camera | `C`, `Home`, or **Center** button |

### Touch Controls (Tablets & Phones)
| Action | Gesture |
| --- | --- |
| Pan (any tool) | **Two-finger drag** *(cancels any active placement drag)* |
| Zoom | **Two-finger pinch** |
| Pan (in **Inspect** mode) | **One-finger drag** |
| Build / Zone | Select a tool, then **one-finger drag** |
| Ride-Along Camera | Tap near any moving vehicle in **Inspect** *(enlarged touch hit radius)* |
| Fullscreen | Tap the **Fullscreen** icon in the Top Bar |

### Keyboard Shortcuts
| Key | Action |
| --- | --- |
| `Space` or `P` | Pause / Resume at `1×` |
| `Ctrl+S` / `Cmd+S` | Quick-save to Auto-Save slot |
| `Ctrl+Z` / `Cmd+Z` | Undo (up to 20 steps) |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Q` or `Esc` | Switch to **Inspect** / cancel active drag / exit Ride-Along |
| `O` | Normal view |
| `U` | Power view |
| `Y` | Water (underground pipes) view |
| `T` | Traffic view |
| `L` | Land Value view |
| `M` | Pollution view |
| `Z` | Zones view |

> Shortcuts are ignored while typing in text fields or when a feature is disabled in your current **Mode**.

---

## 4. Build Tools & Landmarks

### Core, Roads & Utilities
| Tool | Key | Size / Drag | Cost | Upkeep | Notes |
| --- | :-: | --- | --- | --- | --- |
| **Inspect** | `Q` | Click | Free | — | Opens the Tile Inspector. Keeps current view. |
| **Bulldoze** | `B` | Rect | `$1`/tile | — | Removes overhead power lines first on roads; in **Water** view, removes **pipes only**. |
| **Road** | `R` | L-line | `$20` (`$60` bridge) | `$1` (`$2`)/mo | Auto-tiles intersections. Drag over water for a **Bridge**. |
| **Avenue** | `V` | L-line | `$45` upgrade (`$65` new) / `$90` bridge | `$2` (`$4`)/mo | Upgrades roads/bridges in place with **`2×` traffic capacity** and preferred routing. |
| **Power Line** | `E` | L-line | `$5` (`$15` water) | `$0.25`/mo | Bridges power across grass, roads, parks, or water. |
| **Coal Plant** | `4` | `3×3` | `$3,000` | `$120`/mo | `+600 MW` power. Emits heavy smog. |
| **Wind Turbine** | `5` | `1×1` | `$600` | `$20`/mo | `+60 MW` clean power, zero smog. |
| **Water Pump** | `6` | `2×2` | `$800` | `$40`/mo | `+400` water on shoreline (`+120` inland). Uses `-15 MW` (`25%` output unpowered). |
| **Water Pipe** | `7` | L-line | `$5`/tile | `$0.25`/mo | Underground; runs beneath any tile. Covers itself + 1 adjacent tile. |

### Zones
| Tool | Key | Cost | Density Growth |
| --- | :-: | --- | --- |
| **Residential** | `1` | `$10`/tile | Levels `1–3` (`6 / 24 / 75` residents) |
| **Commercial** | `2` | `$15`/tile | Levels `1–3` (`5 / 20 / 60` jobs) |
| **Industrial** | `3` | `$15`/tile | Levels `1–3` (`8 / 26 / 65` jobs; emits smog) |

### Off-Road Parks & Nature
Place these **anywhere** (no road access needed). They replace empty zones automatically (crediting zone cost). Grouping `2+` adjacent parks or placing near water grants a **`+25%` Green Cluster bonus**.

| Tool | Key | Size | Cost | Upkeep | Effect |
| --- | :-: | --- | --- | --- | --- |
| **Tree Grove** | `8` | `1×1` | `$10` | Free | `+5` Land Value (r2), `-4` smog (r2) |
| **Pocket Park** | `9` | `1×1` | `$40` | `$2`/mo | `+12` Land Value (r3), `-8` smog (r3) |
| **Pond Garden** | `0` | `2×2` | `$150` | `$6`/mo | `+20` Land Value (r5), `-12` smog (r4) |

### Quest Rewards & Store Landmarks
*(Appear in the Tool Dock once unlocked in the current city or claimed in **Store & Packs**.)*

| Building | Key | Size | Cost | Upkeep | Unlocked By | Effect |
| --- | :-: | --- | --- | --- | --- | --- |
| **Flower Meadow** | `F` | `1×1` | `$15` | Free | *First Steps* | `+8` Land Value (r2), `-5` smog (r2) |
| **Town Clocktower** | `K` | `1×1` | `$120` | `$2`/mo | *First Steps* | `+18` Land Value (r4), `-6` smog (r3), warm night glow |
| **Wind Plaza** | `J` | `1×1` | `$60` | `$1`/mo | *Mayor's Desk* | `+12` Land Value (r3), `-5` smog (r3) |
| **Grand Fountain** | `G` | `2×2` | `$240` | `$6`/mo | *Mayor's Desk* | `+24` Land Value (r5), `-10` smog (r4), color-cycling night glow |
| **Solar Station** | `H` | `2×2` | `$1,200` | `$30`/mo | *Skyline Foundations* | `+180 MW` clean power, zero smog, `+4` Land Value (r2) |
| **Botanical Dome** | `N` | `2×2` | `$450` | `$10`/mo | *Skyline Foundations* | `+35` Land Value (r6), `-20` smog (r6) |
| **Harbor Lighthouse** | `I` | `1×1` | `$220` | `$3`/mo | **Store Free Gift** | `+22` Land Value (r5), `-6` smog (r3), rotating light beam |

> **Preview Colors:** **Blue** = valid · **Emerald Green** = valid Water Pump shoreline bonus (`+3×`) · **Red** = blocked, unaffordable, or locked by bankruptcy.

---

## 5. Map Views & Day/Night Cycle

- **Normal (`O`)**: Full city view with warning badges (`!` abandoned, red bolt unpowered, blue droplet dry L2+).
- **Power (`U`)**: Yellow = plants · Green = powered · Red = unpowered / brownout.
- **Water (`Y`)**: Underground pipe view. Cyan/blue = pressurized · Red = dry or low capacity.
- **Traffic (`T`)**: Green (clear) → Amber (busy) → Red (jammed).
- **Land Value (`L`)**: Colorblind-safe ramp — Indigo (low) → Teal → Gold/Emerald (high).
- **Pollution (`M`)**: Colorblind-safe ramp — Yellow (light) → Orange → Purple (heavy).
- **Zones (`Z`)**: Green (`R`), Blue (`C`), Amber (`I`).

### Automatic View Switching
Selecting a build tool switches to the most helpful view automatically:
- **Roads / Avenues** (`R`, `V`) → **Traffic** *(if enabled)*
- **Zones** (`1`, `2`, `3`) → **Zones**
- **Nature / Landmarks** → **Pollution** *(if enabled)*
- **Water Pipe / Pump** (`7`, `6`) → **Water**
- **Power Line / Plants** (`E`, `4`, `5`, `H`) → **Power**
- **Inspect (`Q`)** & **Bulldoze (`B`)** keep your current view.

### Day/Night Cycle (`Sky` Button)
Cycles between **Auto Cycle** (`~120 s` sunrise → day → sunset → night, paused when the game is paused), **Day Lock**, and **Night Lock** (glowing windows, headlights in 3D Dash Cam, clocktower glow, color-cycling Grand Fountain, and rotating Harbor Lighthouse beam). Data overlays pause the night tint automatically so colors stay clear.

---

## 6. How Your City Works

- **Power & Brownouts:** Electricity flows orthogonally across power lines, plants, and adjacent zones. If demand exceeds supply, tiles **farthest from plants** lose power first.
- **Water & Pressure:** Shoreline **Water Pumps** produce **`+400`** vs. **`+120`** inland (`25%` if unpowered). Level `1` buildings can appear without water; **Level `2` and `3` require water** and downgrade after `45` dry days.
- **Growth Requirements (Levels `0–3`):**
  - Road access within Manhattan distance `≤ 2`
  - Power *(if enabled)* + Water *(Levels `2–3`, if enabled)*
  - **Residential:** L2 needs `landValue ≥ 40`, `pollution ≤ 35` · L3 needs `landValue ≥ 68`, `pollution ≤ 20`
  - **Commercial:** L2 needs `landValue ≥ 45` · L3 needs `landValue ≥ 72` *(and `trafficLoad ≤ 80` in Full traffic mode)*
  - **Industrial:** Ignores low land value and tolerates pollution (higher levels emit more smog)
  - Positive matching **R**, **C**, or **I** demand
- **Traffic & Ride-Along Camera:** Cars, delivery vans, and buses cruise your streets in **every mode**. Click any moving vehicle with **Inspect (`Q`)**—or click **Follow Car**—to ride along in **Chase**, **Dash Cam**, or **Full POV** 3D view. When the trip ends, the vehicle parks until you click **Next Car** or **Exit**.

---

## 7. Difficulty Modes

Switch modes live anytime using the **Mode** icon in the top bar without losing your city:

| Mode | Best For | What's Active |
| --- | --- | --- |
| **Starter (`Builder`)** | Relaxed building & ages 8–10 | Free Build (no budget/bankruptcy), clean R/C/I growth to L3, purely visual traffic |
| **Standard (`Mayor`)** | Balanced strategy | Adds Power Grid, Budget & Taxes, and light traffic slowdown/heatmap |
| **Full (`Master`)** | Full simulation | Adds underground Water, Pollution, Land Value, Abandonment, and full traffic feedback |
| **Custom** | Mix & match | Toggle any system individually |

Turning a feature off never deletes already-built plants, pipes, or lines—turning it back on resumes simulating them right away.

---

## 8. Budget, Taxes & Bankruptcy

Open **Budget** in the top bar to adjust:
- **Taxes (`0%–20%` per R/C/I):** Neutral baseline is **`9%`**. Lower taxes boost demand; above **`13%`** sharply lowers demand; **`15%+`** can cause abandonment.
- **Funding (`50%–100%`):** Power and Water funding scale both upkeep and output; Road funding lowers upkeep without slowing traffic.
- **Ledger & 24-Month Charts:** Review exact monthly income/expenses and track **Population**, **Treasury**, and **Net Cashflow**.

If treasury stays below **`-$10,000`** for **3 consecutive months** *(Finite Funds on)*, time pauses and **City Bankrupt** lets you **Load Last Auto-Save**, **Continue in Sandbox Mode**, or **Reset City (New Map)**.

---

## 9. Quests, Reward Buildings & Festivals

### City Quests (`★`) & Tiny Wishes
Open the **City Quests** drawer to track bite-sized goals, earn **Town Pride (`★`)** stars, and unlock reward buildings across **Active**, **Wishes**, **Done**, and **Packs** tabs:

- **First Steps** *(Free)* — 8 starter quests unlocking **Flower Meadow** (`F`) & **Town Clocktower** (`K`).
- **Mayor's Desk** *(Free)* — 5-step sequential chain ending with *Tax Cut Boom* (2 profitable months at `≤ 7%` tax), unlocking **Wind Plaza** (`J`) & **Grand Fountain** (`G`, `2×2`).
- **Skyline Foundations** *(Free)* — 6-step Full-mode chain unlocking **Solar Power Station** (`H`, `2×2`) & **Botanical Dome** (`N`, `2×2`).

> Quest rewards belong to **each city** and are restored automatically when you load or import that city's save.

### Named Shops & Tiny Wishes
Every developed home, shop, or factory gets its own cozy name (like *"Mina's Bakery"* or *"Riverbend Cottage"*). Click any building with **Inspect (`Q`)** and tap **`✎`** to rename it anytime (up to 28 characters; clearing the name restores the default).

Buildings occasionally display a small **heart speech-bubble** when they have a **Tiny Wish** (up to **3** active at once, or **5** in **Full** mode):
- Open the **Wishes** tab in **City Quests (`★`)** and click any wish to jump straight to that building.
- Wishes never expire with penalties — fulfilling one immediately awards **Town Pride (`★`)** stars (multi-factor Full-mode wishes award `+3 ★` to `+4 ★`!).

#### Customizing Wishes (`config/wishes.json`)
Wish templates live in a plain, unencrypted JSON file at **`config/wishes.json`** (no signing or recompiling required). Each wish entry supports:
```json
{
  "id": "cozy_bakery_tree",
  "text": "Wishes for a tree and a park view!",
  "stars": 2,
  "sectors": ["C"],
  "fullOnly": false,
  "requiredFlags": ["environmentFields"],
  "requireTraffic": false,
  "conditions": [
    { "type": "nearby_nature", "radius": 3, "minCount": 1, "label": "Nature nearby" },
    { "type": "max_pollution", "threshold": 20, "label": "Pollution <= 20" }
  ]
}
```
- **Supported fields:** `id`, `text`, `stars`, `sectors` (`"R"`, `"C"`, `"I"`), optional `fullOnly`, optional `requiredFlags` (`"powerNetwork"`, `"waterNetwork"`, `"environmentFields"`, `"economyBudget"`), optional `requireTraffic`, and `conditions` (all must be met).
- **Supported condition types:** `nearby_nature`, `nearby_park`, `nearby_shop`, `nearby_residential`, `nearby_bridge_or_avenue`, `nearby_bridge`, `nearby_avenue`, `nearby_water`, `active_festival`, `powered`, `watered`, `max_pollution`, `min_land_value`, `max_traffic_load`, `max_tax_rate`, `no_brownout`, `no_low_water`.
- Save your edits and refresh MetroCraft to load the updated wishes immediately.

### Joyful Pop-Up Festivals
Click the **Festival** icon in the **View** rail to celebrate right over your map *(balloons, lanterns, and fireworks pan & zoom with your city; free in Starter mode)*:

| Festival | Duration | Cost | Effect |
| --- | --- | --- | --- |
| **Hot-Air Balloon Day** | `30 s` | `$250` | `+8` Land Value & `+10` R demand |
| **Lantern Night** | `30 s` | `$300` | `+10` Land Value & `+12` C demand |
| **Fireworks Finale** | `20 s` | `$400` | `+15` R & C demand burst |

---

## 10. Store & Packs

Open **Store & Packs** from the shopping-bag icon in the top bar (or **City Quests → Packs → Open Store & Packs**):
- Official free packs and gifts load **automatically** from [MetroCraft-Resources](https://sliew6.github.io/MetroCraft-Resources/) (and fall back to the built-in copy when offline).
- Filter by **All**, **Quest Packs**, or **Buildings**.
- Browse free quest packs and claim the **Harbor Lighthouse** **Free Gift**.
- Downloading a quest pack **automatically downloads its associated reward building artwork** as well.
- Every pack is verified with **Ed25519 signatures** and **SHA-256 hashes**, then cached locally for offline use. Removing an installed pack never deletes your city saves.

---

## 11. Sharing & Multiplayer (Postcard Tours, Relay & Challenges)

Click the **globe icon (`Social`)** in the top bar to share cities and play together—designed to be **cozy, invite-only, and kid-safe**:
- **Curated Safe Titles:** Everyone automatically receives a friendly generated title (such as *Harbor Builder #18*)—no emails, passwords, accounts, or open chat required.
- **Grown-Up Check (Starter Mode):** Creating a public share link or joining a friend's invite code asks a quick math check when **Starter** mode is active.

### A. Ride-Along Postcard Tours
Share a read-only link so friends can visit your city and ride through your streets:
1. Open **Social → Postcard**, pick a title, and choose whether visitors start in **3D Dash Cam** and/or **Night View**.
2. Click **Create Share Link** and copy or share the link (`https://metrocraft.pages.dev/?tour=...`).
3. Anyone opening the link enters **Read-Only Visit** mode:
   - Their own city is automatically saved and restored when they click **Return to My City**.
   - Visiting cannot alter your city, and custom free-text shop names are hidden for safety.
   - Visitors can react using **5 preset stickers** (🏡 Cozy · 🧠 Genius Grid · 🌳 Love the Parks · 🌉 Great Bridge · 🌙 Night Vibes — once per sticker per player).
4. Postcard links stay active for **90 days**, and you can remove your own links anytime under **My Postcards → Delete**.

### B. Pass-the-Baton City Relay *(Build One City Together)*
Take turns growing a single shared city with `2–6` friends, family members, or classmates—combining your history into one **Time-Lapse Replay**!
- **Online Relay (Invite Code):**
  1. Open **Social → Relay**, pick turn length (`6`, `12`, or `24` months) and max players (`2–6`), and click **Create Relay**.
  2. Share the **`MC-XXXX-XXXX`** invite code. Friends paste it into **Join Code** to take a turn slot.
  3. On your turn, click **Load Turn**, build your section, then open **Social → Relay → Submit & Pass Baton**.
  4. The host can click **Skip** if a player is away. Only the active player can commit the next turn so edits never overwrite each other.
- **Offline City File Relay (No Server Needed):**
  - Click **Pass Baton (City File)** in **Social → Relay** (or **Pass Baton** inside **Save / Load**) to download a turn-stamped **City File** (`metrocraft-<city>-turn-<N>-<date>`).
  - Send it by email, AirDrop, or USB. Your friend uses **Import City File** and sees whose turn just finished.
- **Missing Pack Landmarks:** If a shared or relayed city contains a landmark from a content pack you haven't installed yet, it appears safely as a gray **`?` crate** and stays intact when you pass the baton back—it never disappears or crashes.

### C. Weekly Same-Seed City Challenge
Every week, everyone gets the exact same map seed and terrain preset:
1. Open **Social → Challenge** to see this week's challenge and rules.
2. Click **Start Challenge City** to launch a matching map.
3. Once you reach the target month (**Month 24**), click **Submit Result** to compare your **Population**, **Smog**, and **Town Pride (★)** against the community median and see your percentile—numbers and safe titles only.

---

## 12. Saving, Auto-Resume & Offline Play

Open **Save / Load** in the top bar (or press **`Ctrl+S` / `Cmd+S`**):
- **Auto-Resume:** Opening or refreshing MetroCraft automatically resumes your newest saved city.
- **Auto-Save:** Runs every **3 game months** by default (configurable: Disabled / 1 / 3 / 6 months).
- **Manual Slots:** Up to **10 named slots** stored locally in your browser.
- **Export / Import City File:** Back up cities to local City Files and safely import them on another device.
- **Pass Baton:** Save a turn-stamped City File to send to a friend for an offline Relay.
- **Offline Play:** After your first visit on a live build, MetroCraft caches the app, 3D Dash Cam, and shipped packs. Once you see **`"Ready for offline play!"`**, you can play offline. When a new release is available, you'll see **`"Update ready — reload for the latest version."`**.

---

## 13. City Planning Tips

- **Separate smog from homes:** Keep **Coal Plants** and heavy **Industry** `8+` tiles from **Residential** zones, using **Commercial** shops and off-road **Parks** as buffers.
- **Put Water Pumps on shorelines:** Shoreline pumps give **`+400`** water vs. **`+120`** inland (`3.3×` output).
- **Space pipes every 3 tiles:** Each pipe serves itself plus 1 tile on either side.
- **Loop streets & upgrade bottlenecks:** Parallel grids keep traffic moving; upgrade busy corridors to **Wide Avenues (`V`)** for **`2×` capacity**.
- **Balance RCI & taxes:** If `R` stalls, zone `C` or `I`. Use `7%–8%` tax to spark growth waves, or `10%–12%` once demand is strong.
- **Flat Plains still has water:** Every **New Map** preset (including **Flat Plains**) generates organic lakes while leaving a dry starter meadow clear.

---

## 14. Troubleshooting

| Issue | What to Check |
| --- | --- |
| Zones aren't growing | Click with **Inspect (`Q`)** to verify **Road Access**, **Power**, and positive matching RCI demand. |
| Power stops across a road or park | Bare roads and parks don't conduct electricity—drag a **Power Line (`E`)** across them. |
| Can't place a Coal Plant or Water Pump | Coal Plants need clear `3×3` grass (`$3,000`); Water Pumps need clear `2×2` grass (`$800`). |
| Quest reward building missing from Tool Dock | Check **City Quests (`★`)**. Rewards unlock **per city** and save with that city. |
| Gray `?` crate in a visited or relayed city | That landmark comes from a content pack you haven't installed yet. It stays preserved safely until the pack is installed. |
| Can't edit a friend's Postcard Tour link | Postcard Tours are intentionally **Read-Only**—click **Return to My City** to resume building your own city. |
| Relay says it isn't your turn or out of date | Tap **Refresh** in **Social → Relay** to check who holds the baton or load the newest turn. |
| Weekly Challenge Submit button is disabled | Start the matching weekly seed first and play until **Month 24**. |
| Pack install fails over `http://` | Signature verification requires `https://` or `http://localhost`. |
| Stuck in a build tool | Press **`Esc`** or **`Q`** to return to **Inspect**. |
| `"Renderer Unavailable"` | Enable WebGL / hardware acceleration in your browser settings. |
| Save slots unavailable | Private/restricted browsing may disable IndexedDB—use **Export City File / Import City File**. |
