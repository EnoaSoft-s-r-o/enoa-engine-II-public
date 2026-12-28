# Enoa-Engine II

**A proprietary C++ game engine and Windows editor by EnoaSoft.**
**Independent technology for story-driven first-person games — under active development.**

> **Public information repository.** This repository documents the project and provides selected development images. The engine source code, game source, build tools, binaries and private assets are **not published here**.

[Website](https://enoasoft.cz) · [Česky](docs/README_CS.md) · [Development status](docs/STATUS.md) · [FAQ](docs/FAQ.md) · [Wiki draft / documentation](wiki-source/Home.md)

![Enoa-Engine II — editor development screenshot](media/screenshots/editor-scene.jpg)

## Overview

Enoa-Engine II is EnoaSoft's in-house engine for story-driven single-player FPS games. It has its own Windows editor and a renderer built on **Vulkan and Direct3D 12**, with Direct3D 11 available as an option.

The technology is being developed alongside **Silent Patrol: Vietnam**, a story-driven tactical FPS set in Vietnam in 1967 and built in Enoa-Engine II. The engine provides the general systems; the game provides the content — characters, weapons and missions.

## Current version

**4.1.0** (23 December 2026) added story-campaign tools: editors for campaigns, missions, dialogue, cutscenes, characters and schedules. The tools are ready; the Silent Patrol campaign content itself is still in development.

**4.0.0** (3 December 2026) introduced the new Vulkan / Direct3D 12 renderer. Direct3D 11 remains available as an option.

## Technology in development builds

| Area | Current scope |
| --- | --- |
| Engine & editor | C++ core, Windows editor, Vulkan / Direct3D 12 renderer with Direct3D 11 option |
| Story tools | Campaign, mission, dialogue, cutscene, character and schedule editors |
| Rendering | PBR materials, dynamic shadows, fog and atmosphere, water, weather and lights |
| World building | Terrain, vegetation, GLB/glTF asset import, Blender workflow |
| Gameplay systems | First-person controller, physics and collision, Lua scripting, AI perception, navigation over bridges, stairs and platforms |
| Presentation | Audio, menus, camera paths and cutscenes |

These describe features present in development builds, **not a claim of production readiness**. Multiplayer currently has only a network-layer foundation and a dedicated server; the game does not connect to it yet, and multiplayer work continues after single-player.

## Testing

The engine can run headless for automated testing. On 22 December 2026 all **64 of 64** automated PC tests passed, including GPU tests on an AMD Radeon RX 6600. In one city test scene, frame time fell from 36.6 ms to 13.7 ms and draw calls from 8,031 to 3,908; that is one scene, not a promise of the same speedup everywhere.

## Development images

| LOD comparison | Standalone game UI |
| --- | --- |
| ![Development LOD comparison](media/screenshots/lod-comparison.jpg) | ![In-game main menu](media/screenshots/game-main-menu.png) |

![Sky and atmosphere development comparison](media/screenshots/sky-comparison.jpg)

*Development screenshots. The visuals, test scenes and UI are subject to change.*

## Availability and licensing

- **Stage:** active development; no public SDK, engine source release or public release date is announced here.
- **Source code:** private, proprietary.
- **Downloads:** none distributed through this repository.
- **Images:** supplied for project presentation; do not redistribute or reuse without permission from the rights holder.
- **Contributions:** this is an information-only repository. Public issues are not a commitment to accept code contributions to the private engine.

This repository deliberately **does not contain a permissive open-source license**. Its existence does not authorize use, modification or redistribution of Enoa-Engine II source code or media. See [NOTICE](NOTICE.md).

## Related project

**Silent Patrol: Vietnam** — a story-driven tactical FPS set in Vietnam in 1967, in development in Enoa-Engine II. Mission 01 "Arrival" is in progress and Czech voice acting has begun. No release date is set.
