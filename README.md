# ArtNet Desk

A native macOS lighting controller for Art-Net networks. Control fixtures, recall scenes, run colour chases and trigger scenes from Bitfocus Companion.

## Install

1. Download the latest `ArtNetDesk-<version>.zip` from [Releases](https://github.com/Camosol/ArtNetDesk/releases/latest).
2. Extract it and move **ArtNet Desk.app** to Applications.
3. Open the app. Use the Fresnel icon in the menu bar to open the controller.

Current releases are ad-hoc signed and are not notarised by Apple. macOS may block the first launch. If you trust the download, use **System Settings → Privacy & Security → Open Anyway** after attempting to open it. Allow local network access when prompted so Art-Net discovery can work.

## Updates

Choose **Check for Updates…** from the app or menu bar menu. Sparkle verifies the update archive using the app's embedded public key. Installation is user-initiated. Finish live lighting work before installing because the app will restart.

## Getting started

- Connect the Mac to the lighting network. Open **Settings → Art-Net** to select the universe and inspect discovered nodes. Automatic output routes to online subscribers. Use direct IP or broadcast if your setup requires it.
- Open **Fixture Settings → Fixture Patch** to add fixtures with their DMX starting addresses and profiles. Drag tiles to reorder the display without changing addresses.
- Use **Fixture Controls** to set a look. In **Fixture Settings → Scenes**, record the current look, edit scene values, or rename and reorder scenes. Click a scene on the main window to toggle it. Scenes store active channels.
- Open **Effects** to choose a colour chase, select fixtures and set tempo, fade and phase spread. Stop the effect to restore the underlying look.
- Use **New Show**, **Open Show**, **Save Show** or **Save Show As** in the Show menu. Shows are human-readable JSON files containing fixtures and scenes. Recent Shows provides quick access to previous files.

## Bitfocus Companion

Open **Companion** from the menu bar for the built-in guide and button exporter. Export a `.companionconfig` file, then import its buttons into unused Companion pages. The buttons include toggle actions and live image feedback.

The local HTTP listener defaults to port 8765 and can be changed in Settings. A scene's hex ID stays stable when renamed or reordered. Example routes include

- `http://127.0.0.1:8765/scene/hex/A7/toggle`
- `http://127.0.0.1:8765/scene/name/Blue-Wash/toggle`
- `http://127.0.0.1:8765/scene/hex/A7/feedback.png`

Replace `A7` with the scene ID. Use `/on` or `/off` to set a scene explicitly and `/state` for JSON feedback. The in-app guide includes copyable URLs for the configured port.

## Files and background operation

Show edits are saved automatically. The default show is at `~/Library/Application Support/ArtNet Desk/Untitled Show.json`. Quit the app before editing JSON externally. Closing the main window leaves Art-Net and Companion running. Use **Quit ArtNet Desk** from the menu bar to stop them. Settings → General offers Dock visibility and launch at login.

## Project

This repository hosts public downloads, release notes and the [Sparkle update feed](https://camosol.github.io/ArtNetDesk/appcast.xml).
