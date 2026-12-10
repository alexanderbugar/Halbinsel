<h1 align="center">Halbinsel</h1>

<p align="center">
  <strong>Yet another dynamic Mac notch.</strong><br>
  Designed to feel like it came with your Mac.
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

<p align="center"><img src="media/hero-opening-black.webp" alt="Halbinsel opening and closing" width="100%"></p>

<p align="center">
  <a href="https://github.com/alexanderbugar/Halbinsel/releases"><img src="media/download-button.svg" alt="Download for Mac" width="214"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="https://github.com/alexanderbugar/Halbinsel/releases">Release Notes</a>
</p>

<br>

Halbinsel brings music controls, timers and battery notifications to your Mac's notch. Built with SwiftUI and AppKit, it works on displays without a notch too.

<br>

## Why I made it

I've always liked the Dynamic Island on the iPhone and wanted something like it on my Mac.

There are plenty of notch apps out there. I tried quite a few of them and liked different things about each. Halbinsel started as an attempt to bring those things together into something I'd want to use myself.

What mattered most to me was how the whole thing felt. I wanted it to feel as though Apple had shipped it with my MacBook, something I could leave running all day without ever getting annoyed by the way it behaves.

I spent a somewhat unreasonable amount of time getting the animations right. I wanted the notch to feel liquid, for gestures to carry their momentum through transitions and for animations to feel natural even when interrupted. Even the way the notch curves into the top of the screen took quite a bit of experimenting.

I originally had no intention of releasing it. It was a personal project and an excuse to get into macOS app design. There are certainly apps out there that do more than Halbinsel does, but I ended up pretty proud of how this one turned out.

So here it is.

<br>

## Features

### Gestures

The notch responds to dragging, hovering, scrolling, clicking and holding, with haptic feedback on supported trackpads.

Its movements are spring-based, so it can stretch under your fingers and carry that motion into the next animation.

<p align="center"><img src="media/gestures-fast.webp" alt="Swiping to skip tracks" width="100%"></p>

Most gestures can be reassigned in Settings if you prefer a different way of interacting with it.

<br>

### Now Playing

Artwork, playback controls and a waveform driven by the actual audio levels. Skip tracks, seek, adjust the volume or switch between media sources without leaving what you're doing.

<p align="center"><img src="media/compact-player.png" alt="Compact music player" width="100%"></p>

**Like it frosty?** There's a frosted glass option, with control over how much of your wallpaper comes through.

<p align="center"><img src="media/hero.png" alt="Expanded player in frosted glass" width="100%"></p>

<br>

### Live Activities

The notch isn't limited to music. Multiple activities can coexist, and you can choose which ones take priority or hide the ones you don't need.

<p align="center"><img src="media/multiple-activities.webp" alt="A timer activity appearing next to the compact music player" width="100%"></p>

Battery notifications expand from the notch and return to whatever was there before once they're done.

<p align="center"><img src="media/battery-notification.webp" alt="Battery notification opening from the compact player and closing again" width="100%"></p>

<br>

### Appearance

Native Liquid Glass on macOS 26 and later, or plain black if you'd rather keep it simple.

<p align="center"><img src="media/glass-material.png" alt="Expanded player with the glass material" width="100%"></p>

<p align="center"><img src="media/black-material.png" alt="Expanded player with the black material" width="100%"></p>

You can also choose which displays Halbinsel appears on, including those without a physical notch.

<br>

### Settings

Most of Halbinsel's appearance and behavior can be adjusted in Settings, with live previews so you can see what you're changing.

<p align="center"><img src="media/settings-appearance.png" alt="Appearance settings" width="80%"></p>

<p align="center"><img src="media/settings-playback.png" alt="Playback settings" width="80%"></p>

There are also a few hidden developer settings if you feel like tinkering with the notch geometry or animations yourself.

<br>

### Staying out of the way

An app that's meant to run all day shouldn't need much attention or many resources.

In my testing, Halbinsel settles at near-zero CPU usage with a memory footprint of around 23 MiB when idle.

<br>

## Installation

Halbinsel requires **macOS 15 or later** and supports both Apple silicon and Intel Macs.

1. Download the latest `.dmg` from [Releases](https://github.com/alexanderbugar/Halbinsel/releases).
2. Open it and drag Halbinsel into your Applications folder.
3. Launch it.

> [!NOTE]
> Halbinsel is currently a release candidate and hasn't been notarized by Apple yet. If macOS blocks the first launch, you may need to approve it under **System Settings → Privacy & Security → Open Anyway**.

Please only download Halbinsel from this repository.

<br>

## Updates and privacy

Halbinsel doesn't collect personal data or track your usage. There's no account, and media playback information and audio visualization are handled locally on your Mac.

The app requests system permissions where they're needed for certain features.

Updates are handled through Sparkle, with a cryptographically signed update feed and signed downloads. Update checks connect to GitHub and can be performed manually or automatically under **Settings → About**.

<br>

## What's next

I'm planning something called HAL, short for the Halbinsel Abstraction Layer.

The idea is to give other applications, extensions and even command line tools a common interface for interacting with the notch. I'd like to eventually use Halbinsel for things beyond the usual music controls and system notifications.

For now, I want to get the foundation right before building more things on top of it.

Halbinsel was built around what I personally wanted from a notch app, but I'm interested in what other people would use it for.

<br>

## Acknowledgements

- [Tuneful](https://tuneful.app/) for design inspiration.
- [MediaRemote Adapter](https://github.com/ungive/mediaremote-adapter) for macOS Now Playing integration.
- [Sparkle](https://github.com/sparkle-project/Sparkle) for automatic updates.
- Mia Galassi for the original artwork.

## License

Copyright © 2026 Alexander Bugar. All rights reserved.

Halbinsel is proprietary software and is currently available free of charge for personal use. Its source code is not publicly available.

Redistribution, modification and commercial use require prior written permission, except as otherwise permitted by applicable law.

Third-party components remain subject to their respective licenses.

---

<p align="center">
  <strong>Halbinsel.</strong><br>
  <sub>Made with love in the 🇺🇸 by an 🇦🇹 Austrian.</sub>
</p>
