<img width="864" height="1152" alt="image" src="https://github.com/user-attachments/assets/393afe75-b2ad-47d5-94b5-26388f1faef0" />

Quick Start Guide

Extract the Archive: Extract all html files into a single folder on your device.

Launch the Suite: Double-click and open morphs_GamerSuite.html in your web browser.
Load the Utilities: Click the second dropdown menu and select all the required HTML tool files.

All the games will now load into the workspace.

### Morphs GamerSuite — Master Product Profile & Description
---

### Executive Summary

**Morphs GamerSuite** is a lightweight, zero-bloat arcade workstation designed to bring together procedural physics simulations, reaction gyms, and kinetic cloud games into a single, cohesive command center. Engineered specifically for high-performance desktop displays and containerized mobile environments (Web2Android, AppCreator24, Hermit, native Chrome PWA), GamerSuite eliminates app bloat by housing an entire 9-title ecosystem inside a unified responsive viewport.

GamerSuite operates on a **hybrid runtime architecture**: cloud-powered WebGL titles stream seamlessly with zero installation required, while offline physics and puzzle games run entirely in RAM from the device’s air-gapped IndexedDB storage vault.

---

### Key Architectural Pillars

* **Hybrid Cloud & In-Memory Vault:** Seamlessly bridges live cloud viewports with local offline games. Users can import standalone single-file `.html` game releases directly into the local browser database, allowing complete offline execution with zero network roundtrips.
* **11-Theme Color Vault & Dynamic Mixer:** Features 10 pre-calibrated WCAG AAA accessibility palettes (including Soft Slate, Dark Stealth, Nordic Frost, Dracula, Matrix Green, and Cyber Yellow) plus **Slot #11 — The Morphs Dynamic Theme Mixer**, allowing real-time RGB color blending with automated $4.5:1$ contrast enforcement.
* **Hardware Notch Shield (52px):** A dedicated hardware-safe buffer that adds a top 52px hazard-striped zone, preventing mobile camera punch-holes and curved displays from obstructing gameplay canvases or scores.
* **Morphs Fullscreen Engine v2.10:** Provides an edge-to-edge immersive experience with floating touch-exit pills and hardware Android back-button (`popstate`) interception.
* **Pure-RAM Bare-Metal Reset:** Performs a complete factory restore in volatile memory—purging IndexedDB tables, clearing cached settings, and resetting typography and themes—without triggering page reloads (`window.location.reload()` is strictly prohibited across all containers).
* **Android SAF Picker Bypass:** File inputs enforce `accept="*/*"` to prevent the Android 13/14+ Google Photo Picker from stalling folder access.

---

### Complete 9-Game Arcade Catalog (Strictly Alphabetical)

1. **Morphs 3D Cube Studio (🎲)**  
   *Architecture: Online WebGL Cloud Viewport / Offline HTML Override*  
   Interactive 3D kinetic spatial simulation featuring real-time dynamic shaders, rotational momentum physics, and low-latency WebGL canvas rendering.

2. **Morphs BounceSynth (🎵)**  
   *Architecture: Offline Tactile Physics Sandbox*  
   A 2D musical ballistic sandbox utilizing 3-substep Euler physics (up to 40 active balls and 160 particle sparks). Ball collisions against length-mapped drawn lines generate procedural Web Audio polyrhythmic tones and synth scales.

3. **Morphs KaleidoPad (✨)**  
   *Architecture: Offline Generative Canvas Studio*  
   A neon radial symmetry and mandala art sandbox. Translates continuous touch or mouse gestures into multi-axis mirrored brush strokes, chromatic particle trails, and hypnotic kinetic visualizers.

4. **Morphs Lemmings Arcade (⛏️)**  
   *Architecture: Online Kinetic Cloud Stage / Local Override*  
   A retro-inspired tactical pathfinding puzzle simulation. Direct marching lemming hordes across hazardous platforms using real-time assignment mechanics (diggers, blockers, builders, bashers), dynamic terrain demolition, and procedural levels.

5. **Morphs Luminal Roll (🌀)**  
   *Architecture: Online WebGL Cloud Stage / Local Override*  
   A high-velocity kinetic fog rush 3D rolling physics game. Navigates momentum-based spherical movement through procedural obstacle courses, atmospheric volumetric fog, and dynamic audio-reactive stages.

6. **Morphs NeonFluid (🌊)**  
   *Architecture: Offline 2D Navier-Stokes Dynamics*  
   Real-time Eulerian fluid simulation powered by Jacobi pressure projection and multi-touch vorticity confinement on a $112 \times 196$ staggered grid. Features neon particle advection, burst impulses, and gesture-driven ink swirls.

7. **Morphs PixelSand (⏳)**  
   *Architecture: Offline Cellular Automata*  
   A falling-sand physics sandbox driven by a $192 \times 240$ `Uint32Array` state machine. Simulates 11 reactive elements (Sand, Water, Fire, Oil, Gunpowder, Acid, Ice, Wood, Steam, Smoke, and Embers) with real-time hardware accelerometer tilt steering.

8. **Morphs ReflexArcade (⚡)**  
   *Architecture: Offline Cognitive & Reaction Gym*  
   A 5-mode neuro-reaction testing suite powered by sub-millisecond `performance.now()` precision and procedural Web Audio feedback:
   * *F1 Lights Out:* Visual reaction gate.
   * *Chimp Grid:* Working spatial memory test.
   * *Stroop Trap:* Chromatic interference reaction.
   * *Blind 10.000s:* Internal time perception challenge.
   * *Sequence Simon:* Incremental pattern recall.

9. **Morphs Single Thumb 2048 (🔢)**  
   *Architecture: Offline Mobile Puzzle Arcade*  
   A mobile-optimized, one-handed rendition of the 2048 number-tile puzzle. Features ergonomic bottom-docked directional touch zones, keyboard WASD/arrow bindings, and instantaneous animation loops.

---

### Technical Specification Matrix

| Metric / Dimension | Specification Standard |
| :--- | :--- |
| **Mobile Runtime Target** | Single-File HTML5 / PWA / Android WebView (Web2APK) |
| **Desktop Runtime Target** | Native WinForms (.ps1 / PS2EXE) with Per-Monitor v2 DPI Awareness |
| **Storage Subsystem** | IndexedDB (`MorphsGamerSuiteDB`, store: `installed_games`) |
| **Comment Rule (Web)** | AppCreator24 `//`-Only Syntax (Zero `/* ... */` comment tokens in `<script>`) |
| **Theme System** | 10 Token-Mapped WCAG Presets + Slot #11 Dynamic Theme Mixer |
| **Privacy Baseline** | Zero external analytics, dynamic ASCII byte-array email relay, fully air-gapped offline support |
