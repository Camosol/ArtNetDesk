# ArtNet Desk Companion module

Control [ArtNet Desk](https://github.com/Camosol/ArtNetDesk) from Bitfocus Companion. Select scenes by name, drag ready-made buttons onto your Stream Deck layout and see live scene status.

## Install and connect

1. Download the `camosol-artnetdesk-*.tgz` package from [GitHub Releases](https://github.com/Camosol/ArtNetDesk/releases/tag/companion-v1.0.0).
2. Open **Modules** in Companion and load the package. Add a **Camosol ArtNet Desk** connection.
3. Run ArtNet Desk and Companion on the same Mac. Set the connection port to match **ArtNet Desk → Settings → Companion**. The default is `8765`.
4. Open the active show in ArtNet Desk. In Companion, drag a scene preset onto the button grid.

Use a Companion version that supports the Node 22 module runtime and module API 2.1.3.

## Use scene buttons

Presets toggle scenes and turn green while their scene is active, including when you toggle it in ArtNet Desk. To configure your own button, add **Control scene** and choose **Toggle**, **On** or **Off**. Add **Scene is on** for live feedback.

If presets are missing, confirm the connection is online, both port settings match and the active show contains scenes. With ArtNet Desk 1.0.0, newly added scenes may take up to 30 seconds to appear.

For module issues, [open an issue](https://github.com/Camosol/ArtNetDesk/issues) with your Companion, module and ArtNet Desk versions.
