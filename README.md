# Last Stand Trooper

**Last Stand Trooper** is a retro pixel-art, 2D action-shooter survival game built entirely in a single HTML file using HTML5 Canvas, Vanilla JavaScript, and procedural Web Audio.

Fell asleep watching a war movie late at night—only to get pulled through the TV screen straight onto an active battlefield! Survive 3 intense enemy waves, collect weapon drops, and destroy the **Heavy Tank** boss to make it back home.

---

## Features

- **Story-Driven Cutscenes:** Animated comic-style intro and outro cutscenes telling the trooper's story from his living room to the battlefield and back.
- **3 Waves + Final Boss Fight:** Battle ground soldiers, armored troopers, and airborne drones across 3 waves before facing the **Heavy Tank** boss in Wave 3.
- **Arsenal & Weapon Drops:** Start with an infinite-ammo **Pistol** and pick up temporary weapon drops (`M` for **Machine Gun**, `S` for **Shotgun**) from defeated enemies.
- **100% Procedural Web Audio:** Zero external audio assets—includes custom synthesized sound effects (gunfire, explosions, pickups, warnings) plus an original synthesized 8-bar D-minor main menu theme (*"Final Stand"*) and gameplay soundtrack.
- **Cross-Platform Controls:** Full desktop keyboard support and responsive multi-touch on-screen controls (`LEFT`, `RIGHT`, `JUMP`, `FIRE`) with automatic device detection and safe-area scaling.
- **GamePix SDK Integration:** Built-in GamePix v3 lifecycle, pause/resume handling, happy/sad moments, and interstitial ad hooks—with graceful fallback so the game runs standalone in any browser.

---

## Controls

### Desktop (Keyboard)
| Action | Keys |
| :--- | :--- |
| **Move Left / Right** | `A` / `D` or `Left Arrow` / `Right Arrow` |
| **Jump** | `W` or `Up Arrow` |
| **Shoot** | `Space` or `J` |
| **Pause / Resume** | `P` or `Esc` |
| **Advance Cutscene / Menu** | `Enter` or `Space` |

### Mobile / Tablet (Touch)
- Use the on-screen **LEFT (`<`)**, **RIGHT (`>`)**, **JUMP**, and **FIRE** buttons (supports simultaneous multi-touch for running, jumping, and shooting at the same time).
- Top-right HUD icons let you **Pause**, **Restart**, or **Mute/Unmute** audio at any time, and the main menu includes a **Music On/Off** toggle.

---

## Gameplay & Mechanics

- **Health & Wave Recovery:** You start with **3 HP**. Clearing Wave 1 or Wave 2 restores `+1 HP` (up to 3 HP) before the next wave begins.
- **Weapons:**
  - **Pistol:** Infinite ammo, balanced fire rate.
  - **Machine Gun (`M`):** 80 rounds, rapid automatic fire.
  - **Shotgun (`S`):** 14 shells, 5-pellet spread with heavy knockback/recoil.
- **Enemies & Scoring:**
  - **Soldier:** `100 pts` (1 HP)
  - **Drone:** `150 pts` (1 HP, airborne sine-wave flight)
  - **Armored Soldier:** `300 pts` (3 HP, appears in Wave 2+)
  - **Heavy Tank (Wave 3 Boss):** `2,000 pts` (45 HP, telegraphed cannon blasts)

---

## Getting Started

Because all graphics, physics, and audio are self-contained inside `index.html`, no build tools or external dependencies are required.

### Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` directly in your web browser, or serve it with a local HTTP server:
   ```bash
   # Using Python 3
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser.

---

## Project Structure

```text
.
├── index.html      # Complete game (HTML, CSS, Canvas renderer, Web Audio engine & GamePix SDK hooks)
└── README.md       # Project documentation
```

---

## Credits

- **Created & Developed by:** Ilham Haizi
- **Built With:** HTML5 Canvas, Vanilla JavaScript & Web Audio API
- **AI Co-Pilot & Workflow:** Claude Code & Gemini
- **Event & Publishing:** Created for Xsolla Game Jam & GamePix

---

## License

This project is open source and available under the [MIT License](LICENSE).