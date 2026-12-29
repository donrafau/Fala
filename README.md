<p align="center">
  <img src="media/fala.png" width="104" alt="Fala app icon">
</p>

<h1 align="center">Fala for Mac</h1>

<p align="center">
  <strong>Switch headphones, speakers and microphones from the macOS menu bar.</strong><br>
  Przełączaj wyjście audio i mikrofon z paska menu na Macu.
</p>

<p align="center">
  <a href="https://github.com/donrafau/Fala/releases/download/v1.2.0/Fala-1.2.0-arm64.dmg"><strong>Download Fala 1.2.0 for Mac ↓</strong></a> ·
  <a href="INSTALL.md">Installation guide</a> · <a href="README.pl.md"><strong>Po polsku</strong></a> · <a href="INSTALACJA.md">Jak zainstalować</a>
</p>

<p align="center">macOS 26+ · Apple silicon · English + Polski · 5.2 MiB</p>

<p align="center"><a href="https://github.com/donrafau/Fala/releases/tag/windows-v1.0.0-preview.1"><strong>Windows 11 x64 · 1.0.0-preview.1 (public test release) ↓</strong></a></p>

> The separate Windows app is unsigned, cross-built and tested in simulation only. Native Windows GUI, installation, COM/audio, TTS, Bluetooth and physical devices remain untested. Sonora Windows integration is not confirmed. Read the PL/EN release notes, first-run guide and checksums; start with the portable ZIP and keep Windows security enabled. The instructions and screenshots below describe the stable macOS app.


<p align="center">
  Fala works with <a href="https://github.com/donrafau/Sonora"><strong>Sonora</strong></a> · <a href="GUIDE.md#sonora">Set up both apps</a><br>
  Keep your Sony WH-1000XM6 controls in Sonora and use Fala’s shortcut to hear the room.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/panel-en-dark.png">
    <img src="media/panel-en-light.png" alt="Menu bar panel with Sony WH-1000XM6 as output and the MacBook microphone as input" width="294">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/chat-en-dark.png">
    <img src="media/chat-en-light.png" alt="Click to Chat settings with Sonora connected and three listening options" width="376">
  </picture>
</p>

**Fala** is a menu bar audio switcher for Apple silicon Macs. Listen on Bluetooth headphones while keeping the MacBook microphone, or have a USB microphone take over when you plug it in. Set a separate priority list for each direction. Fala runs locally, without an account or extra audio drivers.

**Po polsku** · Fala wybiera słuchawki, głośniki i mikrofony według Twojej kolejności. Skrótem Click to Chat przyciszysz dźwięk aplikacji i usłyszysz otoczenie. [Opis po polsku](README.pl.md) · [Instalacja](INSTALACJA.md)

## Choose your language

Click the waveform, then the gear → **General** (Ogólne) → **Język / Language**. Choose **English** or **Polski**. The change is immediate and stays in effect after a restart. Your device names and Polish voice prompts stay the same. [See the language picker](media/general-en-light.png)

## Get started

1. [Download the DMG](https://github.com/donrafau/Fala/releases/download/v1.2.0/Fala-1.2.0-arm64.dmg) and drag **Fala** onto **Aplikacje** (Applications). Eject the disk, then start Fala from Applications.
2. Click the waveform in the menu bar. Choose your headphones or speakers under **Output** and a microphone under **Input**.
3. Click the gear → **Priorities**. Put your headphones above the speakers. Choose **On Disconnect** to switch when they disconnect or **Priorities** to switch back when they reconnect.

> [!IMPORTANT]
> This build is ad hoc signed and has no Apple notarization. macOS may block the first launch. Check the [SHA-256 checksum](https://github.com/donrafau/Fala/releases/download/v1.2.0/SHA256SUMS.txt) and follow the [step-by-step guide](INSTALL.md) only if you trust the download.

## What you can do

| Task | In Fala |
| --- | --- |
| Choose your audio devices | Change the system input and output independently. Adjust volume or mute where the device supports it. |
| Automate switching | Choose disconnect fallback, priority order, newest connection or manual selection for each direction. |
| Check the signal | Open a live peak graph beside either slider. Metering stops when the panel closes. |
| Check headphone batteries | See charge levels when macOS reports them. Hover for available details. |
| Hear device changes | Choose from 28 built-in Polish prompts or let a Polish macOS voice read custom names. |
| Set up the menu bar | Follow the system appearance or pick light or dark mode. Optionally start at login. |

## Click to Chat

A short press of a keyboard shortcut can quiet the app mix on your stereo headphones. Hold it to listen just until you release the keys. Choose **Lower Audio Only** to lower playback alone or **MacBook Mic** to hear the room through the built-in mic. Bluetooth monitoring can introduce a delay.

With **Sony WH-1000XM6**, choose **Sony Ambient Sound**. The headphones switch to Ambient Sound at 20/20 and pick up the room with their own microphones. Fala reduces the app mix to 20% of its original amplitude. When you finish, the earlier listening mode returns. The Mac microphone stays out of this path.

## Fala + Sonora

[Sonora](https://github.com/donrafau/Sonora) adds noise cancellation, EQ and multipoint controls for your **WH-1000XM6**. Keep it open while you use Click to Chat. Only Sonora sends Bluetooth commands to the headphones when both apps are connected. Fala handles the shortcut, lowers playback and selects your preferred audio devices. Sonora’s call profile takes priority during calls.

Both apps work independently. [Download Sonora](https://github.com/donrafau/Sonora/releases/latest) · [Set up Fala and Sonora](GUIDE.md#sonora)

## Learn more

- [Installation and first launch](INSTALL.md) · [User guide](GUIDE.md) · [Screenshot gallery](media/README.md)
- [Fala 1.2.0 · build 3](https://github.com/donrafau/Fala/releases/tag/v1.2.0) · [Verification and privacy](SECURITY.md) · [Report a problem](https://github.com/donrafau/Fala/issues/new/choose)
- This repository contains the documentation and screenshots. Get the finished application from **Releases → Assets → Fala-1.2.0-arm64.dmg**. GitHub’s automatic **Source code** archives contain the repository files only.

Fala is independent of Apple and Sony. [Credits](SECURITY.md#credits)
