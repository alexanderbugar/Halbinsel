# <h1 align="center">Halbinsel</h1>

<p align="center">
  <strong>Yet another dynamic Mac notch.</strong><br>
  Designed to feel like it came with your Mac.
</p>

<p align="center">
  <a href="https://github.com/alexanderbugar/Halbinsel/releases"><strong>Download</strong></a> ·
  <a href="#features"><strong>Features</strong></a> ·
  <a href="#installation"><strong>Installation</strong></a> ·
  <a href="https://github.com/alexanderbugar/Halbinsel/releases"><strong>Release Notes</strong></a>
</p>

<p align="center">
  <a href="https://github.com/alexanderbugar/Halbinsel/releases">
    <img src="https://img.shields.io/github/v/release/alexanderbugar/Halbinsel?include_prereleases&sort=semver&style=flat-square&label=Release&color=4078C0" alt="Release">
  </a>
  <a href="https://github.com/alexanderbugar/Halbinsel/releases">
    <img src="https://img.shields.io/github/downloads/alexanderbugar/Halbinsel/total?style=flat-square&label=Downloads&color=8257C7" alt="Downloads">
  </a>
  <img src="https://img.shields.io/badge/macOS-15%2B-555555?style=flat-square&logo=apple&logoColor=white" alt="macOS 15+">
  <img src="https://img.shields.io/badge/Architecture-Universal-555555?style=flat-square" alt="Universal">
  <img src="https://img.shields.io/badge/Swift-Native-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Built with Swift">
</p>

<!-- HERO: Add a high-quality animation of Halbinsel expanding and collapsing. -->
<!-- <p align="center"><img src="assets/hero.gif" width="100%" alt="Halbinsel in motion"></p> -->

---

I've always liked the idea of the Dynamic Island on the iPhone and wanted something on my Mac that felt just as intentional.

There are already plenty of applications that bring the Dynamic Island to macOS. With Halbinsel, I wanted to focus less on how much I could fit into the notch and more on how natural I could make the experience feel.

A considerable amount of time went into things most people probably won't consciously notice. The curvature where the notch meets the display, the way content emerges from it, the spring animations, the responsiveness of gestures, and how each individual element transitions into the next.

The idea behind Halbinsel is simple. It shouldn't feel like another application running on your Mac. It should feel like part of it.

Built natively with SwiftUI and AppKit.

## Features

### Your music, always within reach.

See what's playing, control playback, adjust volume, and scrub through a track without leaving the application you're working in.

Album artwork, adaptive colors and real-time audio visualization make the island feel alive without being unnecessarily distracting.

<!-- <p align="center"><img src="assets/now-playing.png" width="100%" alt="Halbinsel Now Playing"></p> -->

### More than one thing at a time.

Activities can coexist without competing for your attention. Switch between primary and secondary activities, expand them independently, or hide the ones you don't need.

The island adapts to what you're doing rather than expecting you to adapt to it.

<!-- <p align="center"><img src="assets/activities.gif" width="100%" alt="Multiple simultaneous activities"></p> -->

### Designed around motion.

Every interaction has been carefully considered, from opening the island to something as simple as hovering over a playback control.

Continuous geometry, carefully tuned spring animations, interactive gestures and subtle haptic feedback make Halbinsel feel responsive and physically connected to your display.

<!-- <p align="center"><img src="assets/gestures.gif" width="100%" alt="Interactive gestures and fluid transitions"></p> -->

### A little more personal.

Choose how Halbinsel looks, behaves and responds to your gestures.

- Native Liquid Glass appearance on supported versions of macOS.
- Customizable playback gestures and secondary activity controls.
- Charging and battery notifications.
- Configurable display placement, including Macs without a physical notch.
- Interactive settings previews.
- Fine-grained appearance and animation controls.

<!-- <p align="center"><img src="assets/appearance.png" width="100%" alt="Halbinsel appearance customization"></p> -->

<!-- <p align="center"><img src="assets/settings.png" width="100%" alt="Native Halbinsel settings"></p> -->

### Native by design.

Halbinsel is a standalone macOS application built with Swift, SwiftUI, AppKit and Core Animation.

No Electron. No embedded browser. No account required.

Automatic updates are handled by Sparkle, with cryptographically signed update feeds and downloads.

## Installation

**Requirements:** macOS 15 or later, running on Apple silicon or Intel.

1. Download the latest `.dmg` from [GitHub Releases](https://github.com/alexanderbugar/Halbinsel/releases).
2. Open the downloaded disk image.
3. Drag Halbinsel into your Applications folder.
4. Launch Halbinsel and follow the initial setup.

Halbinsel is currently distributed as a release candidate and is not yet notarized by Apple. macOS may require you to approve the application under **System Settings → Privacy & Security**.

Only download Halbinsel from this repository.

<!-- <p align="center"><img src="assets/welcome.png" width="100%" alt="Halbinsel welcome experience"></p> -->

## Updates

Halbinsel includes a built-in updater. Once installed, future releases can be downloaded and installed directly from the application.

Update preferences and manual update checks are available under **Settings → About**.

## Privacy

Halbinsel does not require an account or a dedicated cloud service.

Permissions are used to provide specific system integrations, including media playback controls and audio visualization. Audio visualization uses system audio levels to animate the waveform.

Automatic update checks communicate with GitHub to retrieve release information.

## Development

Halbinsel is independently developed and is still actively evolving.

This repository serves as the official distribution channel for the application, release notes and updates. The application's source code is not publicly distributed.

## Acknowledgements

- [MediaRemote Adapter](https://github.com/ungive/mediaremote-adapter) for macOS Now Playing integration.
- [Sparkle](https://github.com/sparkle-project/Sparkle) for native application updates.
- Mia Galassi for the original artwork.

## License

Copyright © 2026 Alexander Bugar. All rights reserved.

Halbinsel is currently available free of charge for personal use. Redistribution, modification and commercial use require prior written permission, except as otherwise permitted by applicable law.

Third-party components remain subject to their respective licenses.

---

<p align="center">
  <strong>Halbinsel.</strong><br>
  <sub>Made with love in the 🇺🇸 by an 🇦🇹 Austrian.</sub>
</p>
