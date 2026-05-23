TAT Third Person Camera

Unlocks the hidden third-person camera mode in Thick As Thieves (UE5).

What it does

While reverse-engineering the game's `PlayerController`, I discovered that the
developers had already implemented a complete TPS mode (`SetPlayerCameraMode(2)`)
 - full body mesh, animations, smooth transitions - but never exposed it in the
options menu.

This mod adds a single hotkey to toggle it on/off, with a built-in camera
collision fix to reduce wall/floor clipping.

Install

1. Download the latest release zip
2. Steam → right-click the game → Manage → Browse local files
3. Go to `TAT\Binaries\Win64`
4. Copy `dwmapi.dll` and the `ue4ss` folder into it
5. Launch the game

 Usage

- V — toggle between first-person and third-person
- Key configurable in `ue4ss/Mods/ThirdPersonCamera/Scripts/config.lua`

Optional add-on

**Ultrawide Fix** — for 21:9 / 32:9 displays (removes the 16:9 aspect ratio
constraint in TPS mode). Available on the [Nexus page](https://www.nexusmods.com/thickasthieves/mods/4).

Limitations

The camera collision fix (v1.2) reduces but does not fully eliminate clipping.
When continuously rotating the view against a surface, the camera may still
pass through in some cases — this is a limitation of the game's custom camera
Blueprint, outside what a Lua mod can fully fix.

 Compatibility

Compatible with other UE4SS mods (FOV, sensitivity, etc.).
If you already have UE4SS installed, just merge the `ue4ss/Mods/` folders.

Built on

[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)  - MIT licensed.

Changelog

- v1.2 - Camera collision fix integrated (greatly reduces wall/floor clipping).
- v1.1 - Default key changed F11 → V (works on every keyboard, avoids Windows fullscreen conflict). Key configurable.
- v1.0 - Initial release.
