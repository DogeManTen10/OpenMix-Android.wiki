# OpenMix Wiki & Roadmap

Welcome to the **OpenMix** documentation and roadmap — an unofficial, 100% local fan preservation suite bringing DropMix boards, cards, and live mixing to **Windows PC**, **Android & Foldables**, **Wear OS**, **Google TV**, and **VR**.

> **Source Code Only:** No copyrighted DropMix audio, card art, OBBs, or prebuilt APKs are hosted here. Supply your own legally owned assets locally when building.

---

## Live Suite Overview

| Platform | Project | Highlights |
| :--- | :--- | :--- |
| **Windows PC** | `src/OpenMix.Host` | True borderless fullscreen (`F11`), PS5 DualSense (rumble, lightbar, adaptive triggers, controller speaker) & Xbox controller engine, **Song-to-Card Studio**, **Local CUDA AI Audio-to-DropMix-Art** (20 human art mediums + 84 offline styles), **Endless Auto-DJ**, **DropBeat**, **DropHero 5-Lane**, **Online Rooms**, **Discord RPC**, and private LAN APK updater host (`/update`). |
| **Android & Foldables** | `src/OpenMix.Android` | Adaptive slab, folded, unfolded, and Flex Mode layouts, **Background Auto-DJ** with native **Lock-Screen MediaSession Player** (Swap, Play/Pause, Next Mix, Save Mix, Stop), **Private Wi-Fi In-App Updater** with update-available notifications, **Card Remapper** & **63×88mm Card Printer**, **Two-Way PC ↔ Mobile Saved Mixes & Custom Card Sync**, **Discord RPC**, and **Live Update** board battery chip. |
| **Wear OS** | `src/OpenMix.Wear` | Circular AMOLED watch companion with multi-host auto-discovery (PC, Phone, Google TV), split Wild stem faders, Always-On Display card art, offline 440-card cache, and wrist-shake DropMix transitions. |
| **Google TV / Android TV** | `src/OpenMix.TV` | Standalone BLE or beat-locked Phone ↔ TV Wi-Fi handoff, 10-foot D-pad UI, 4-style 4K audio-reactive visualizer, and Subwoofer Bass Heaviness DSP. |

---

## Roadmap Progress

### Phase 1: Core Architecture Split — Completed
Decoupled hardware, card data, game rules, and audio mixing into shared `.NET 9.0` libraries reused across Windows PC, Android, Wear OS, and Google TV.

- [x] **Shared Core Libraries:** Split into `OpenMix.Board`, `OpenMix.Cards`, `OpenMix.Audio`, `OpenMix.Game`, and `OpenMix.Importer`.
- [x] **Shared Game & Mixing Engines:** All 7 modes (Clash, Party, Puzzle, Freestyle, Overdrive, MixGrid, Showdown), **Classic DropMix Mode**, **DropHero 5-Lane**, and **Endless Auto-DJ** (`AutoDjEngine`) run natively in shared C#.
- [x] **Standardized `arm64-v8a` & Compressed Asset Pack:** ARM64-focused Android builds with Vorbis `.ogg` audio compression (~455 MB APK).

---

### Phase 2: Google TV, PC & Ecosystem Expansion — Completed
Expanded beyond phones into a connected multi-device DropMix ecosystem.

- [x] **Google TV / Android TV (`OpenMix.TV`):** Leanback launcher, full D-pad navigation, 10-foot UI, 4-style 4K visualizer, Subwoofer Bass DSP, and beat-locked Phone ↔ TV audio handoff.
- [x] **Windows PC App (`OpenMix.Host`):** Photino WebView2 desktop host with native PS5 DualSense & Xbox controller support, Song-to-Card Studio, Online Rooms, and LAN discovery (`UDP :5051`).
- [x] **Wear OS Companion (`OpenMix.Wear`):** Auto-discovers PC, Phone, and TV with split Wild faders and offline artwork cache.
- [x] **Background Auto-DJ & Media Controls:** Native Android `MediaSession` foreground service for screen-off Auto-DJ mixing with lock-screen controls and live Discord RPC.
- [x] **Custom Cards, AI Art & Local Wi-Fi Sync/Updates:** Song-to-Card Studio, Card Printer, local RTX GPU Audio-to-DropMix-Art (`scripts/openmix_ai_art_server.py`), two-way Saved Mixes & Remap sync, and private LAN in-app Android updates with notifications.

---

### Phase 3: VR App (Meta Quest 3 & PCVR) — Planned / In Progress
Dedicated 3D VR frontend built on OpenXR reusing OpenMix's live board/audio engine.

- [x] **PCVR Launcher Hook:** 1-click `VR MODE` entry point in OpenMix PC Settings.
- [ ] **Native OpenXR 3D Stage:** Tabletop 5-slot DJ booth (Unity 6 / Godot 4 OpenXR) + Quest 3 **Passthrough / Mixed Reality** mode.
- [ ] **SteamVR & Controller Bindings:** Support for Quest Touch, PSVR2, and Valve Index controllers + hand tracking.
- [ ] **6DoF Card & Mixer Interactions:** Grabbable cards, magnetic slot snap-zones with haptics, 3D stem faders, and crossfader.
- [ ] **Spatial Audio & Live Board Bridge:** Directional per-slot audio and real-time Wi-Fi/BLE mirroring of physical board drops at 90 fps.

---

## Milestone Summary

| Milestone | Focus | Status | Deliverable |
| :--- | :--- | :--- | :--- |
| **M1** | Core Architecture Split | **Done** | Shared `.NET 9` libraries (`Board`, `Cards`, `Audio`, `Game`, `Importer`) & `arm64-v8a` builds |
| **M2** | Google TV & Ecosystem | **Done** | `OpenMix.TV`, `OpenMix.Host` (PC), `OpenMix.Wear`, Auto-DJ, AI Art, Sync & LAN Updater |
| **M3** | PCVR Prototype | **In Progress** | OpenXR 3D tabletop scene with 5 snap-zones & grabbable cards |
| **M4** | Quest 3 Standalone | **Planned** | ARM64 build with hand tracking, Passthrough toggle & 90 fps tuning |
| **M5** | Live VR Board Sync | **Planned** | Real-time Wi-Fi/BLE bridge mirroring physical card drops into VR |
