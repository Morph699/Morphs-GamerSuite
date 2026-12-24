<img width="864" height="1152" alt="image" src="https://github.com/user-attachments/assets/393afe75-b2ad-47d5-94b5-26388f1faef0" />

Quick Start Guide

Extract the Archive: Extract all html files into a single folder on your device.

Launch the Suite: Double-click and open morphs_GamerSuite.html in your web browser.
Load the Utilities: Click the second dropdown menu and select all the required HTML tool files.

All the games will now load into the workspace.

### Morphs GamerSuite — v1.60

**Morphs GamerSuite** is a lightweight, Web2APK-hardened **11-Game Hybrid Mobile Arcade** that unifies 3 live cloud WebGL experiences and 8 offline HTML physics, audio, and emergent-AI sandboxes inside a single, distraction-free arcade cabinet shell.

---

#### 🎮 Integrated 11-Game Arcade (Strictly Alphabetical)

**Cloud WebGL Stages (Online — No File Import Required):**
1. **Morphs 3D Cube Studio** *(Default Launch Title)* — Interactive 3D kinetic spatial simulation with real-time dynamic shaders and WebGL physics.
2. **Morphs Lemmings Arcade** — Tactical pathfinding puzzle arcade with real-time unit assignment, terrain demolition, and procedural stages.
3. **Morphs Luminal Roll** — Kinetic fog-rush 3D rolling physics game with procedural obstacles and momentum dynamics.

**Offline Local HTML Titles (IndexedDB Vault — `0/8`):**
4. **Morphs BounceSynth** — Tactile 2D musical physics sandbox with ballistic collisions and a procedural Web Audio synth.
5. **Morphs KaleidoPad** — Glowing neon mandala, radial symmetry, and chromatic particle art studio.
6. **Morphs NeonFluid** — 2D Eulerian Navier-Stokes fluid simulator with multi-touch vorticity confinement and neon ink swirls.
7. **Morphs PinballSynth** *(New)* — Offline sonic pinball arcade where every bumper, slingshot, and custom-drawn rail triggers a live Web Audio synthesizer.
8. **Morphs PixelSand** — 11-element falling-sand cellular automata physics sandbox with accelerometer tilt support.
9. **Morphs ReflexArcade** — 5-mode reaction speed and cognitive gym (F1 Lights Out, Chimp Grid, Stroop Trap, Blind 10s, Sequence Simon).
10. **Morphs Single Thumb 2048** — Precision one-handed 2048 puzzle arcade built for single-thumb mobile play.
11. **Morphs Slime & Swarm** *(New)* — Artificial Life & Emergent AI Lab across three real-time `<canvas>` engines: *Physarum polycephalum*, Reynolds Boids, and Particle Life.

---

#### ✨ What’s New in v1.60

* **Ultra-Clean Dual-Row Cabinet Shell:** Redundant suite theme, support, and about controls have been removed to eliminate double-header clutter and reclaim vertical screen space for gameplay:
  * **Top Header:** `[📖 Guide]` on the left, centered **MORPHS GAMERSUITE** title, and `[♻️ Master Reset]` on the right.
  * **Compact Toolbar:** Wide, uncluttered game selector dropdown paired with the `[📁 0/8]` Offline Vault button.
* **100% Independent Per-Game Theme Persistence:** With the host theme engine removed, every game manages its own colors and UI with zero overwrite conflicts. An early-boot storage isolation shim (`mgs_<appId>_*`) transparently saves and restores each game’s selected theme before the canvas renders—so *Cyberpunk Pink* in KaleidoPad, *Blood Matrix* in PinballSynth, or *Cyber Yellow* in NeonFluid stay locked in across switches.
* **Decoupled Offline Vault (`0/8`):** Cloud-only titles (3D Cube Studio, Lemmings Arcade, Luminal Roll) are excluded from file selection and import lists since no standalone HTML files exist for them. The Vault Manager strictly tracks and manages the **8 offline HTML games**.
* **Instant 0ms Photosensitivity & Strobe Safety Sentry:** A synchronous pre-stage advisory modal appears immediately on launch *before* any flashing WebGL/canvas stage connects or renders, complete with a *"Don't show this advisory again this session"* toggle.
* **Instant Default Launch (Zero Empty Screen):** GamerSuite boots straight to **Morphs 3D Cube Studio** once the safety notice is acknowledged, avoiding any blank "Select a Game" landing screen.
* **WebView & Pure-RAM Hardening:** Built with a 52px hardware notch buffer, fullscreen exit pill, hardware back-button support, unrestricted system file picker (`accept="*/*"`), and a pure-RAM Master Factory Reset (zero `window.location.reload()`).
