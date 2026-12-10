<h1 align="center">Halbinsel</h1>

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
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/release/alexanderbugar/Halbinsel.svg?variant=ghost&amp;font=geist-mono&amp;mode=dark&amp;label=RELEASE&amp;logo=lu:Tag&amp;valueColor=60A5FA" />
      <img alt="Latest release" src="https://shieldcn.dev/github/release/alexanderbugar/Halbinsel.svg?variant=ghost&amp;font=geist-mono&amp;mode=light&amp;label=RELEASE&amp;logo=lu:Tag&amp;valueColor=2563EB" />
    </picture>
  </a>
  <a href="https://github.com/alexanderbugar/Halbinsel/releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/downloads/alexanderbugar/Halbinsel.svg?variant=ghost&amp;font=geist-mono&amp;mode=dark&amp;label=DOWNLOADS&amp;logo=lu:CloudDownload&amp;valueColor=A78BFA" />
      <img alt="Total downloads" src="https://shieldcn.dev/github/downloads/alexanderbugar/Halbinsel.svg?variant=ghost&amp;font=geist-mono&amp;mode=light&amp;label=DOWNLOADS&amp;logo=lu:CloudDownload&amp;valueColor=7C3AED" />
    </picture>
  </a>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/UPDATES-SIGNED.svg?variant=ghost&amp;font=geist-mono&amp;mode=dark&amp;logo=lu:ShieldCheck&amp;valueColor=4ADE80" />
    <img alt="Signed updates" src="https://shieldcn.dev/badge/UPDATES-SIGNED.svg?variant=ghost&amp;font=geist-mono&amp;mode=light&amp;logo=lu:ShieldCheck&amp;valueColor=16A34A" />
  </picture>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/MACOS-15%2B.svg?variant=ghost&amp;font=geist-mono&amp;mode=dark&amp;logo=apple" />
    <img alt="macOS 15 or later" src="https://shieldcn.dev/badge/MACOS-15%2B.svg?variant=ghost&amp;font=geist-mono&amp;mode=light&amp;logo=apple" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/BUILT%20WITH-SWIFT.svg?variant=ghost&amp;font=geist-mono&amp;mode=dark&amp;logo=swift&amp;valueColor=FB923C" />
    <img alt="Built with Swift" src="https://shieldcn.dev/badge/BUILT%20WITH-SWIFT.svg?variant=ghost&amp;font=geist-mono&amp;mode=light&amp;logo=swift&amp;valueColor=EA580C" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/ARCH-UNIVERSAL.svg?variant=ghost&amp;font=geist-mono&amp;mode=dark&amp;logo=lu:Cpu" />
    <img alt="Apple silicon and Intel" src="https://shieldcn.dev/badge/ARCH-UNIVERSAL.svg?variant=ghost&amp;font=geist-mono&amp;mode=light&amp;logo=lu:Cpu" />
  </picture>
</p>

<!-- <p align="center"><img src="assets/hero.gif" alt="Halbinsel in motion" width="100%"></p> -->

I've always liked the Dynamic Island on the iPhone and wanted something similar on my Mac.

There certainly isn't a shortage of applications that do this already, but I wanted to make one that felt as close to a native macOS feature as possible. Something I would actually want to have running on my own Mac all the time.

Most of the development went into the smaller details: the curvature of the notch, the spring animations, the way content moves in and out of it, and how it responds to gestures.

Halbinsel started as a personal project. I figured I might as well make it available to anyone who enjoys these things as much as I do.

Built natively with SwiftUI and AppKit.

## Features

### Now Playing

Control your music directly from the notch. Halbinsel displays album artwork, playback information and a waveform driven by actual audio levels.

Skip tracks, seek through them, adjust the volume or change the active media source without leaving whatever you're doing.

<!-- <p align="center"><img src="assets/now-playing.png" alt="Expanded music player" width="100%"></p> -->

### Live Activities

Multiple activities can coexist in the notch. Expand either island, switch which activity takes priority, or hide individual activities altogether.

Charging, full-charge and low-battery notifications are integrated into the same interface.

<!-- <p align="center"><img src="assets/activities.gif" alt="Primary and secondary activities" width="100%"></p> -->

### Gestures and Animations

Halbinsel uses spring-based animations throughout the interface. The notch responds to dragging, hovering, scrolling, clicking and holding, with haptic feedback on supported trackpads.

Most gestures can be reassigned in Settings, including the individual interactions with the compact music player.

<!-- <p align="center"><img src="assets/gestures.gif" alt="Interactive notch gestures" width="100%"></p> -->

### Appearance

Customize the appearance and behavior of the notch, including native Liquid Glass on macOS 26 and later.

Halbinsel also works on displays without a physical notch and can be configured to appear on individual displays.

<!-- <p align="center"><img src="assets/appearance.png" alt="Halbinsel appearance and Liquid Glass" width="100%"></p> -->

### Settings

A native macOS settings window with interactive previews, customizable gestures, appearance controls and a few hidden developer options for those who like to tinker.

<!-- <p align="center"><img src="assets/settings.png" alt="Halbinsel settings" width="100%"></p> -->

## Installation

Halbinsel requires **macOS 15 or later** and runs natively on both Apple silicon and Intel Macs.

1. Download the latest `.dmg` from [Releases](https://github.com/alexanderbugar/Halbinsel/releases).
2. Open the disk image and drag Halbinsel into your Applications folder.
3. Launch Halbinsel.

<!-- <p align="center"><img src="assets/welcome.png" alt="Halbinsel welcome window" width="100%"></p> -->

Halbinsel is currently in its release candidate stage and is not yet notarized by Apple. You may need to approve its first launch under **System Settings → Privacy & Security**.

Only download Halbinsel from this repository.

## Updates

Halbinsel includes automatic updates through Sparkle. Both the update feed and the downloads are cryptographically signed.

You can check for updates manually or configure automatic updates under **Settings → About**.

## Privacy

No account is required to use Halbinsel.

Media playback and audio visualization are handled locally. Halbinsel requests system permissions where necessary for playback controls and audio visualization.

Update checks communicate with GitHub.

## Feedback

There are undoubtedly things that could work better, look better, or simply feel better.

Halbinsel is still a personal project that I'm actively working on. If you encounter something that doesn't work quite right, I'd appreciate hearing about it.

This repository serves as the official distribution channel for Halbinsel. The application's source code is not publicly available.

## Acknowledgements

- [MediaRemote Adapter](https://github.com/ungive/mediaremote-adapter) for macOS Now Playing integration.
- [Sparkle](https://github.com/sparkle-project/Sparkle) for automatic updates.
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
