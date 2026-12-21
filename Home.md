# OpenMix Roadmap: Google TV & VR (Meta Quest / PCVR)

This roadmap outlines the steps to expand **OpenMix-Android** from a mobile `.NET 9.0` application into a living-room **Google TV / Android TV** app, and ultimately into a near-native **Meta Quest 3 & PCVR** experience.

---

## Phase 1: Core Architecture Split (Prerequisite)
Decouple the core hardware and audio engine from the Android UI layer so bug fixes and features can be shared across mobile, TV, and VR.

- [ ] **Extract `OpenMix.Core`:** Move Bluetooth LE board pairing, NFC card ID decoding, track state, and audio mixing out of the Android UI project into a shared C# library.
- [ ] **Define a state/event API:** Expose platform-agnostic events such as:
  - `OnCardPlaced(slot, cardData)`
  - `OnCardRemoved(slot)`
  - `OnBpmChanged(bpm)`
  - `OnStemVolumeChanged(slot, volume)`
- [ ] **Standardize 64-bit (`arm64-v8a`) builds:** Ensure all native audio and Bluetooth dependencies compile cleanly for ARM64 (required for modern Google TV/Android TV and Meta Quest standalone).

---

## Phase 2: Google TV / Android TV Port
Target living-room screens using the existing Android codebase with updated navigation and layout.

- [/] **Manifest & Leanback setup:** Add the `LEANBACK_LAUNCHER` intent filter and declare `android.software.leanback` (`required="false"` if sharing a single APK with phones).
- [/] **D-pad / Remote navigation:** Replace touch-only gestures with focusable UI controls mapped to remote D-pad, Select, and Back buttons. Arrange virtual deck slots in a horizontal grid for quick swapping.
- [/] **10-foot UI & Visualizer:** Scale typography and artwork for TV viewing distances, keep the screen awake during active mixes, and add a background visualizer reacting to master BPM and active stems.
- [/] **TV Bluetooth & Storage testing:** Verify BLE pairing stability on Google TV / Chromecast hardware (accounting for aggressive radio sleep) and ensure the bring-your-own-data folder picker works without a touchscreen.

---

## Phase 3: VR App (Meta Quest 3 & PCVR)
Build a dedicated 3D frontend in a VR engine (**Unity 6** with OpenXR**) that feels like a native VR game while reusing the C# `OpenMix.Core` logic.

- [ ] **Engine setup:** Initialize a C#-friendly OpenXR project (Unity 6 + XR Interaction Toolkit / Meta XR SDK, or Godot 4 OpenXR).
- [ ] **Tabletop 3D stage:** Build a 3D 5-slot mixing board on a virtual DJ booth or desk, plus a **Passthrough / Mixed Reality toggle** on Quest 3 to overlay the board in a real room.
- [ ] **SteamVR Bindings:** Make sure different types of controllers work
- [ ] **6DoF & Hand Tracking interactions:**
  - Grabbable physical cards with controller and hand-tracking support
  - Magnetic slot snap-zones with haptics and drop animations
  - Interactive 3D slot faders, mute buttons, and crossfader
- [ ] **Spatial audio & reactive environment:** Map each of the 5 slots to directional audio sources and reactive 3D equalizer/lighting rigs.
- [ ] **Optional physical board bridge:**
  - *Quest Standalone:* Direct BLE connection to the board, or local Wi-Fi state sync from a phone running OpenMix-Android.
  - *PCVR:* Lightweight Windows C# companion bridge streaming board events over OSC, WebSockets, or UDP.
- [ ] **Performance optimization:** Target a steady 90 fps on Quest 3 (72 fps fallback on older headsets) and keep real-time audio processing/time-stretching off the main render thread. 

---

## Milestone Summary

| Milestone | Focus | Deliverable |
| :--- | :--- | :--- |
| **M1** | Decouple `OpenMix.Core` | Shared C# library (`arm64-v8a` ready) |
| **M2** | Google TV App | Couch-friendly APK with D-pad navigation & audio visualizer |
| **M3** | VR Prototype (PCVR) | OpenXR scene with 5 snap-zones & grabbable cards |
| **M4** | Quest 3 Standalone | ARM64 build with hand tracking, Passthrough toggle, and 90 fps tuning |
| **M5** | Live Board Sync | Optional Wi-Fi/BLE bridge mirroring physical card drops in real time |