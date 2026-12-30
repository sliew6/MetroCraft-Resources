# MetroCraft — Documentation & Community Packs

Official player documentation, free content packs, and community-created add-ons for **MetroCraft**, an isometric city-building game.

> **Note:** This repository contains **documentation and free/community content packs only**. The **MetroCraft** game engine, source code, branding, and any paid packs are **proprietary (All Rights Reserved)** and are not distributed here.

---

## Install Packs in MetroCraft

You can load this live catalog straight into the game with no app rebuild required:

1. Open **MetroCraft**.
2. Click the **Store & Packs** icon in the top bar (or open **City Quests `★` → Packs → Open Store & Packs**).
3. Paste the catalog URL into the **Load URL** bar:
   ```text
   https://<your-username>.github.io/<repo-name>/packs/catalog.json
   ```
4. Click **Load URL**, then install any free pack or claim a gift.

All packs are verified in the browser with **Ed25519 signatures** and **SHA-256 sprite hashes**, then cached locally in your browser so they keep working offline.

*(Note: Signature verification uses Web Crypto, so play via `https://` or `http://localhost`.)*

---

## Included Free Packs

| Pack | Category | Price | Highlights |
| --- | --- | --- | --- |
| **First Steps** (`pack.starter_core`) | Quest Pack | Free | 8 starter quests covering roads, power, bridges, and green blocks. Unlocks **Flower Meadow** (`F`) & **Town Clocktower** (`K`). |
| **Mayor's Desk** (`pack.mayor_essentials`) | Quest Pack | Free | 5-step sequential chain ending with *Tax Cut Boom*. Unlocks **Wind Plaza** (`J`) & **Grand Fountain** (`G`, `2×2`). |
| **Skyline Foundations** (`pack.master_foundations`) | Quest Pack | Free | 6-step Full-mode mastery chain for pressurized water, land value, and clean L3 towers. Unlocks **Solar Power Station** (`H`, `2×2`) & **Botanical Dome** (`N`, `2×2`). |
| **Harbor Lighthouse** (`pack.harbor_lighthouse`) | Landmark | **Free Gift** ~~10 cr~~ | Isometric coastal beacon with an animated rotating light beam (`I`, `+22` Land Value, `-6` smog). |

Each quest pack bundles its own modifiable reward building PNG sprites right inside its folder—when a quest pack is downloaded, its artwork is downloaded, SHA-256 verified, and cached alongside the quests.

---

## Documentation

- **[Player Manual](docs/USER_MANUAL.md)** — Quick start, desktop & touch controls, tools, overlays, quests, festivals, Store & Packs, offline play, and city planning tips.

---

## Repository Layout

```text
.
├── docs/
│   └── USER_MANUAL.md               # Player manual
├── packs/
│   ├── catalog.json                 # Public catalog loaded by MetroCraft's Store & Packs menu
│   ├── index.json                   # Auto-generated list of active packs
│   ├── landmarks/
│   │   └── harbor-lighthouse/
│   │       ├── manifest.json
│   │       └── harbor-lighthouse.png
│   ├── nature/                      # Nature & park packs
│   └── quests/
│       ├── starter-core/
│       │   ├── manifest.json
│       │   ├── flower-meadow.png
│       │   └── town-clocktower.png
│       ├── mayor-essentials/
│       │   ├── manifest.json
│       │   ├── wind-plaza.png
│       │   └── grand-fountain.png
│       └── master-foundations/
│           ├── manifest.json
│           ├── solar-station.png
│           └── botanical-dome.png
└── README.md
```

---

## Submit Your Own Community Pack

Players are welcome to create and share **free** buildings, quests, and festivals!

1. **Fork** this repository and create a new folder under the matching category, for example: `packs/landmarks/<your-pack-slug>/`, `packs/nature/<your-pack-slug>/`, or `packs/quests/<your-pack-slug>/`.
2. Add your **`manifest.json`** (set `"creditCost": 0`) and any local PNG sprites.
   - **Leave `"signature"` omitted.** Only repository maintainers sign packs after review.
   - **Do not** include copyrighted/ripped assets or any private keys.
3. Open a **Pull Request** describing what your pack adds, screenshots (if applicable), and confirming that you created or have the rights to share all included assets.
4. After review, a maintainer will compute sprite SHA-256 hashes, Ed25519-sign the pack, regenerate `packs/index.json`, and add it to `packs/catalog.json`.

---

## Security & Privacy

- Every published pack in `packs/catalog.json` is signed by the MetroCraft maintainer using **Ed25519**.
- Tampered or unsigned manifests (and modified PNG sprites) are automatically rejected by the game client.
- Packs are pure data (JSON + images) — **no executable code** is run inside MetroCraft.

---

## License

- **Documentation & Free/Community Packs:** Licensed under **[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)**.
  - You are free to **use, share, translate, and remix** the docs and free packs for non-commercial purposes with attribution.
  - **You may not** sell them or bundle them into paid/commercial products.
- **MetroCraft Software & Branding:** The **MetroCraft** application, source code, logos, trademarks, and any paid packs remain **proprietary — All Rights Reserved**.
- **Contributions:** By submitting a Pull Request, you confirm you own or have rights to your submission, license it under **CC BY-NC 4.0**, and grant MetroCraft a perpetual, worldwide, royalty-free license to host, Ed25519-sign, serve in the Store/Catalog, display in-game, and feature/promote your pack (including alongside the MetroCraft app).
