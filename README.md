# Pulse Voice

A live AI interpreter for church services. The preacher speaks, your guests hear the translation in their headphones two to four seconds later. 24 languages.

Pulse Voice is in beta. This page holds the downloads.

## Download

[Pulse Voice for Mac](https://github.com/pulse-ministries/pulse-voice/releases/latest/download/Pulse-Voice-mac-arm64.zip) (Apple Silicon, M1 or newer)

The zip contains the app and four short pages: a quick start, the privacy notice, a feedback sheet and the list of languages.

## What you need

- A Mac with Apple Silicon (M1 or newer), macOS 11 or newer
- The preacher's voice as a USB audio device: a wireless microphone receiver with USB, or a USB audio interface fed from your mixing desk
- Whatever feeds your guests' headphones: a tour-guide or silent-disco transmitter on the Mac's headphone jack, or a USB audio interface
- Your church's own OpenAI account. OpenAI bills your church directly, about 3 US dollars per hour of translation (estimate, December 2026)
- One person who stays at the Mac during the service

## First start

Unzip the download, move Pulse Voice into the Applications folder and double-click it. Pulse Voice is not yet signed with an Apple developer certificate, so the first time macOS says it cannot verify the developer: open System Settings → Privacy & Security, scroll down, click Open Anyway. The quick start in the download takes you from there to your first service.

## Privacy

While Pulse Voice is on air, the sound of the speaker's microphone goes to OpenAI under your church's own account. Pulse receives nothing: no audio, no text, no usage data, not your key.

When it starts, Pulse Voice downloads the small file `latest.json` from this page to see whether a newer version exists. The request carries nothing about your church, and Settings → Check for updates switches it off.

Read the privacy notice in the download before your first service.

## Beta

This is a pilot version, provided as it is and without warranty. Tell us what works and what does not: andy@thepulse.org

Pulse is funded by donations. We provide technology and resources for the church. [Support Pulse](https://thepulse.org/en/give/)
