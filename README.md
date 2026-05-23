TAT Third Person Camera

Unlocks the hidden third-person camera mode in **Thick As Thieves** (UE5).

What it does

While reverse-engineering the game's `PlayerController`, I discovered that the
developers had already implemented a complete TPS mode (`SetPlayerCameraMode(2)`)
— full body mesh, animations, smooth transitions — but never exposed it in the
options menu.

This mod adds a single hotkey to toggle it on/off.

#Install

1. Download the latest release zip
2. Steam → right-click the game → Manage → Browse local files
3. Go to `TAT\Binaries\Win64`
4. Copy `dwmapi.dll` and the `ue4ss` folder into it
5. Launch the game

Usage

- **F11** — toggle between first-person and third-person

Compatibility

Compatible with other UE4SS mods (FOV, sensitivity, etc.).
If you already have UE4SS installed, just merge the `ue4ss/Mods/` folders.

Built on

[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) — MIT licensed.
```
