<p align="center">
  <img src="icon.png" alt="Elvenide's Elevator QoL" width="128" height="128" />
</p>

# Elvenide's Elevator QoL

**Elvenide's Elevator QoL** is an elevator quality-of-life mod for **Main Sequence** adding number-key floor hotkeys (1-9, 0 for Floor 10) and 3D world-space item icons on elevator ports, built with UE4SS Lua.

It is designed to feel native to the base game—matching its exact UI style—and is **100% save-safe and removable** without adding custom items, machines, or save dependencies.

## Getting Started

- **[Getting Started & Installation Guide](docs/get-started.md)**

## Elevator Floor Hotkeys

Press number keys **`1`–`9`** (or **`0`** for Floor 10) while inside an elevator pod -- with or without the elevator UI open -- to immediately send the elevator to that floor.

### Usage

- Stand inside any station elevator pod (or have the elevator floor selection menu open).
- Press **`1`–`9`** (top number row or numpad) to travel to Floors 1–9, or **`0`** for Floor 10.
- Automatically suppresses the hotbar build-mode trigger when pressing number keys inside an elevator, and ignores keypresses while typing in chat or rebinding keys.
- Uses the game's native pathways so floor travel stays deterministic and multiplayer-safe.

## Item Elevator Port Icons

See what items are currently routed through nearby item elevator ports without opening each port.

![3D item elevator port icons](docs/images/elevator-port-labels.png)
*World-space item icons displayed above populated item elevator ports on the station floor.*

### Features

- Displays a 3D world-space item icon directly on the blank gray panel above each populated conveyor port on an elevator.
- Projects the matching port icon across **every stacked elevator floor** in the shaft (both above and below the feeder floor).
- Automatically culls icons beyond **`30m`** from the viewing camera for smooth performance.

## Credits

**Elvenide's Elevator QoL** is created and maintained by Elvenide. This is an unofficial mod and I'm not affiliated with Main Sequence.

> If you have questions or run into issues, feel free to reach out in #modding-guides within the [official Main Sequence Discord server](https://discord.com/invite/uy8w2pTcQE).
