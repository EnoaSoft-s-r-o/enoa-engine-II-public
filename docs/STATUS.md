# Development status / Stav projektu

**Public snapshot — December 2026.** Current engine version **4.1.0** (23 December 2026).

| Area | What has been shown / reported | Important qualification |
| --- | --- | --- |
| Renderer | Vulkan / Direct3D 12 renderer since 4.0.0, Direct3D 11 as an option | Development builds, not a production-readiness claim |
| Story tools | Campaign, mission, dialogue, cutscene, character and schedule editors in 4.1.0 | Tools are ready; campaign content is still in development |
| Automated tests | 64 of 64 PC tests passed on 22 December 2026, including GPU tests on AMD Radeon RX 6600 | One test run, not a hardware certification |
| Performance | One city test scene: frame time 36.6 ms → 13.7 ms, draw calls 8,031 → 3,908 | One scene; not the same speedup everywhere |
| AI navigation | AI walks over bridges, stairs and platforms | Still being tuned |
| Multiplayer | Network-layer foundation and dedicated server | The game does not connect to the server yet |
| Silent Patrol: Vietnam | Mission 01 "Arrival" in progress, Czech voice acting begun (8 of 108 lines recorded) | No release date set |

## Important boundaries

- **Engine ≠ game:** Enoa-Engine II is the technology; Silent Patrol: Vietnam is the game.
- **Private development:** this repository does not publish engine source or binaries.
- **No release date announced:** do not infer one from internal experiments.
- **Development material:** screenshots and models are from development builds and may change.

For authoritative new public milestones, this page can be updated after they are verified by the team.
