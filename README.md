# ArtNet Desk

ArtNet Desk is a macOS lighting controller for a single Art-Net universe. Patch fixtures, build scenes, run colour chases and recall looks from Bitfocus Companion.

## Install

1. Download the versioned ZIP from [GitHub Releases](https://github.com/Camosol/ArtNetDesk/releases/latest).
2. Unzip it and move **ArtNet Desk.app** to Applications.
3. Open the app and choose **Open ArtNet Desk** from the stage-light icon in the menu bar. Allow local network access when prompted.

Current builds are ad-hoc signed and unnotarised. If macOS blocks the first launch and you trust the download, look for **Open Anyway** in **System Settings → Privacy & Security** after attempting to open it.

## Set up your first show

1. Connect the Mac to your lighting network. In **Settings → Art-Net**, select the universe. Automatic routing sends output to discovered nodes advertising that universe. Direct IP and broadcast are also available.
2. Open **Fixture Settings → Fixture Patch**. Add each fixture with its profile and DMX start address.
3. Use **Fixture Controls** to set a look. Open **Fixture Settings → Scenes** to record it. Click the scene in the main window to toggle it.
4. Use **Show → Save Show As…** to save a reusable copy. Shows store the fixture patch and scenes in a readable JSON file. Use **Recent Shows** to reopen it.
5. Open **Effects** for colour chases with fixture selection, tempo, fade and phase controls.

Closing the window leaves the controller running. To stop it, choose **Quit ArtNet Desk** from the menu bar.

## Stream Deck control

Install the dedicated [Bitfocus Companion module](https://github.com/Camosol/ArtNetDesk-companion-module) for scene selection, ready-made buttons and live feedback. Run both apps on the same Mac and match their Companion port settings. The default is `8765`.

The app’s **Companion** window also includes a Generic HTTP button exporter and manual setup guide.

## Updates and support

Choose **Check for Updates…** from the app menu or the stage-light menu. Install updates between shows because installation restarts the controller.

For a problem with the Mac app, [open an issue](https://github.com/Camosol/ArtNetDesk/issues). Include the app and macOS versions, the steps to reproduce it and, for output problems, the selected Art-Net mode and universe.
