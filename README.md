# Detail Armor Bar Reconstructed for Horizon

An armor bar that shows what each piece is made of, its enchantments, trims and wear.

This is an unofficial port of the Fabric mod **[Detail Armor Bar Reconstructed](https://modrinth.com/mod/detail-armor-bar-reconstructed)** by **coredex-source** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-detail-armor-bar-reconstructed/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/detail-armor-bar-reconstructed> |
| Source code | <https://github.com/coredex-source/DetailArmorBarReconstructed> |

![Turtle, diamond, gold and netherite, enchanted](screenshots/mixed.jpg)

## What it does

- **Every icon shows its material**: leather, copper, iron, gold, diamond, netherite, turtle and more.
- **Enchantments** show as outlines: protection types, thorns and mending.
- **Armor trims, elytra and carved heads** get their own look.
- **Low durability warning**, and an optional durability list in the corner.
- **Five tabs of settings** for looks, animation and position.

## How to use it

Open **Options > Mods > Detail Armor Bar Reconstructed > Config**.

## Screenshots

All taken in game with this port.

| ![Netherite, elytra, iron and copper](screenshots/mixed2.jpg) |
| --- |
| Netherite, elytra, iron and copper |
| ![The settings screen](screenshots/config.jpg) |
| The settings screen |

## Good to know

- Support for the OverflowingBars mod isn't included, as it doesn't exist on Horizon.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `detailabreconst-5.3.2-horizon.4.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-detail-armor-bar-reconstructed/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-detail-armor-bar-reconstructed`

## Credits and licence

- **Detail Armor Bar Reconstructed** by coredex-source, MIT. It continues [Detail Armor Bar](https://github.com/RedLime/DetailArmorBar) by RedLime.
- **EclipseUI** by coredex-source ([MIT](https://github.com/coredex-source)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MIT**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-eclipseui](LICENSE-eclipseui). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
