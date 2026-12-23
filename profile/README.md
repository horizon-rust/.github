# Horizon

Minecraft: Java Edition 26.4.1, rewritten in Rust: a native game that reads the same worlds, follows the same rules and
generates the same terrain as the Java game, checked against it by differential harnesses. Free, open source and
unofficial.

## Core

| Repository | What it is |
| --- | --- |
| [horizon](https://github.com/horizon-rust/horizon) | The game, the launcher, the mod SDK and the tools |
| [horizon-server](https://github.com/horizon-rust/horizon-server) | Standalone Minecraft: Java Edition 26.3 server in Rust, built for Horizon players first |
| [horizon-plain](https://github.com/horizon-rust/horizon-plain) | Horizon built without its extras (best effort, unsigned) |
| [gpui-fast](https://github.com/horizon-rust/gpui-fast) | Standalone GPUI workspace with a reworked layout engine used by the launcher |

## Modding

| Repository | What it is |
| --- | --- |
| [horizon-mods](https://github.com/horizon-rust/horizon-mods) | The reviewed registry of mods, modpacks, resource packs and shader packs listed at [playhorizon.dev/mods](https://playhorizon.dev/mods) and in the launcher |
| [horizon-mod-template](https://github.com/horizon-rust/horizon-mod-template) | Official starter template (Veinminer) using `horizon-mod-api` and the exact-build Mod SDK (native and WebAssembly `.hmod`) |
| [horizon-mixins](https://github.com/horizon-rust/horizon-mixins) | Compile-time source mixins for Horizon native mods |

## Mods

| Repository | What it is |
| --- | --- |
| [horizon-atlas](https://github.com/horizon-rust/horizon-atlas) | Minimap, world map and waypoints mod |
| [horizon-worldmap](https://github.com/horizon-rust/horizon-worldmap) | Full-screen, self-writing world map with cave layers, waypoints, teleport and PNG export |
| [wayfarer-stones](https://github.com/horizon-rust/wayfarer-stones) | Place and activate stones around your world to travel between them |
| [big-nukes](https://github.com/horizon-rust/big-nukes) | Nuclear bombs, silos, missiles, bombers, hazmat gear and bunkers |
| [orbital-laser](https://github.com/horizon-rust/orbital-laser) | Terrestrial orbital laser strike with custom shader and synthesized sounds |

## Community & Web

| Repository | What it is |
| --- | --- |
| [horizon-site](https://github.com/horizon-rust/horizon-site) | [playhorizon.dev](https://playhorizon.dev), the Horizon website |
| [kira](https://github.com/horizon-rust/kira) | Horizon's Discord bot (moderation, council polls and elections, support answers, releases) |

[Website](https://playhorizon.dev) · [Mods](https://playhorizon.dev/mods) · [Discord](https://discord.gg/playhorizon) ·
[Modding Book](https://github.com/horizon-rust/horizon/tree/main/docs/modding/src) ·
[Contributing](https://github.com/horizon-rust/horizon/blob/main/CONTRIBUTING.md) ·
[Open Collective](https://opencollective.com/horizonrust)

> Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
