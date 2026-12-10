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

<p align="center">
  <a href="https://github.com/alexanderbugar/Halbinsel/releases"><img src="media/download-button.svg" alt="Download for Mac" width="214"></a>
</p>

<p align="center"><img src="media/hero-opening-black.webp" alt="Halbinsel opening and closing" width="100%"></p>

I've always liked the Dynamic Island on the iPhone and wanted something similar on my Mac.

There certainly isn't a shortage of applications that do this already. I wanted one that felt like it should've come with macOS in the first place, something I'd actually leave running on my own Mac all the time.

Probably more time than necessary went into the details most people won't notice individually: the curvature of the notch, the blur, the motion, the glyph animations, how it responds to gestures.

I originally made it for myself and figured I might as well make it available to others. It's built with SwiftUI and AppKit.

## Features

### Now Playing

It shows what's playing, with artwork, playback info and a waveform driven by the actual audio levels. You can skip tracks, seek, change the volume or switch the media source without leaving whatever you're doing.

**Like it frosty?** The glass material has a frosted option, and you can set how much of your wallpaper comes through.

<p align="center"><img src="media/hero.png" alt="Expanded player in frosted glass" width="100%"></p>

Closed, it stays a small player in the notch.

<p align="center"><img src="media/compact-player.png" alt="Compact music player" width="100%"></p>

### Live Activities

Several activities can share the notch. You can expand either one, change which takes priority, or hide the ones you don't want.

<p align="center"><img src="media/multiple-activities.webp" alt="A timer activity appearing next to the compact music player" width="100%"></p>

Charging, full-charge and low-battery notifications use the same interface. They open out of the player and collapse back into it.

<p align="center"><img src="media/battery-notification.webp" alt="Battery notification opening from the compact player and closing again" width="100%"></p>

### Gestures and Animations

Everything is spring-based. The notch responds to dragging, hovering, scrolling, clicking and holding, with haptic feedback on trackpads that support it. Content blurs when tracks change, the skip glyphs animate, and the notch stretches a little under your fingers before it lets go. I tried to match how Apple's own interfaces move.

<p align="center"><img src="media/gestures-fast.webp" alt="Swiping to skip tracks" width="100%"></p>

Most gestures can be reassigned in Settings, including the individual interactions with the compact player.

### Appearance

There's native Liquid Glass on macOS 26 and later, and plain black if you'd rather have that. It works on displays without a physical notch and can be set to appear on specific displays only.

<p align="center"><img src="media/glass-material.png" alt="Expanded player with the glass material" width="100%"></p>

<p align="center"><img src="media/black-material.png" alt="Expanded player with the black material" width="100%"></p>

### Settings

A native settings window with live previews, reassignable gestures, appearance controls and a few hidden developer options for tinkering. Screenshots are at the bottom.

## Installation

Halbinsel requires **macOS 15 or later** and runs natively on both Apple silicon and Intel Macs.

1. Download the latest `.dmg` from [Releases](https://github.com/alexanderbugar/Halbinsel/releases).
2. Open the disk image and drag Halbinsel into your Applications folder.
3. Launch Halbinsel.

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

There are certainly things that could work, look or feel better. It's still a personal project that I'm actively working on, so if something doesn't work quite right, I'd like to hear about it.

This repository serves as the official distribution channel for Halbinsel. The application's source code is not publicly available.

## A look at Settings

<p align="center"><img src="media/settings-appearance.png" alt="Appearance settings" width="80%"></p>

<p align="center"><img src="media/settings-playback.png" alt="Playback settings" width="80%"></p>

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
