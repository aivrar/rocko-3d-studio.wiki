[![Rocko 3D Studio](https://raw.githubusercontent.com/aivrar/rocko-3d-studio/main/docs/assets/hero.png)](https://agentrocko.com/)

# Rocko 3D Studio Wiki

**Rocko 3D Studio** is a community **Rocko App** (`agent-rocko-app`) wrapping [`microsoft/TRELLIS.2`](https://github.com/microsoft/TRELLIS.2) (MIT) for single-image to textured 3D asset (`.glb` with PBR materials) generation with a built-in interactive Canvas 3D turntable preview.

---

## What's New in `v0.2.0` (3D Asset Factory)
- **5 New Co-Driven Tools (`12` total):** `procedural_3d_generate`, `rig_plan`, `mesh_repair`, `splat_inspect`, and `backend_catalog`.
- **Offline CPU Procedural Meshes:** Generate watertight OBJ or self-contained glTF assets (`cube`, `pyramid`, etc.) offline with zero GPU required.
- **UniRig Skeleton Planning & Mesh/Splat QA:** Plan humanoid/creature rigs for TRELLIS.2 assets (`rig_plan`), inspect/repair local STL/OBJ/PLY meshes (`mesh_repair`), inspect Gaussian splats (`splat_inspect`), and probe 11 optional local 3D backends read-only (`backend_catalog`).
- **Verified Live:** `10/10` Linux Python 3.14 tests (`0` `ResourceWarning`s), `12` tools, [`docs/SKILL.md`](https://github.com/aivrar/rocko-3d-studio/blob/main/docs/SKILL.md).

---

## Install in Agent Rocko
1. Open **Apps** in Agent Rocko (or **Rocko App Manager**).
2. Search GitHub for `rocko-3d-studio` or paste `https://github.com/aivrar/rocko-3d-studio`.
3. Review permissions (`data.read`, `data.write`, `gpu.use`) and click **Install**.

---

## Setting Up the Optional TRELLIS.2 GPU Runtime
Nothing downloads automatically. When ready to run GPU 3D generation (24 GB VRAM recommended for full TRELLIS.2):
1. Set up the isolated TRELLIS.2 Python environment and checkout under `<app_dir>/data/runtime/`.
2. Stage local TRELLIS.2 weights under `<app_dir>/data/models/` (runs strictly offline).
3. Click **TRELLIS.2 Setup** in the app header to check exact missing files via `runtime_status`.

---

## Workflow
1. Stage a source image in `data/inbox/` and create an asset record with its `sha256:...` reference, seed, steps (`1..50`), PBR texture size (`512` / `1024` / `2048` / `4096`), and target face count.
2. Run **Preflight** to verify the image hash, VRAM warning, and runtime readiness.
3. Run `generate_3d` as a GPU-leased background job to produce `model.glb` plus a compact preview mesh (`positions.f32` / `indices.u32`).
4. Click **Load Preview Mesh** to orbit and inspect the geometry directly inside Rocko Canvas (zero external CDNs, strict CSP), and **Export GLB** to get the verified path and SHA-256 hash.

---

## Tool Reference
`asset_list`, `asset_save`, `preflight`, `generate_3d`, `mesh_preview`, `asset_export`, `runtime_status`, `procedural_3d_generate`, `rig_plan`, `mesh_repair`, `splat_inspect`, `backend_catalog`.

---

## Agent Rocko Ecosystem

- **Core Workspace:** [Agent Rocko](https://github.com/aivrar/AgentRocko) · [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [Windows `.exe` Releases](https://github.com/aivrar/AgentRocko/releases/latest)
- **All 11 Official MIT Rocko Apps:** [Rocko App Manager](https://github.com/aivrar/rocko-app-manager) · [Rocko DAW](https://github.com/aivrar/rocko-daw) · [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko Game Studio](https://github.com/aivrar/rocko-game-studio) · [Rocko CAD Studio](https://github.com/aivrar/rocko-cad-studio) · [Rocko Motion Studio](https://github.com/aivrar/rocko-motion-studio) · [Rocko Code IDE](https://github.com/aivrar/rocko-code-ide) · [Rocko LoRA Studio](https://github.com/aivrar/rocko-lora-studio) · [Rocko Talking Studio](https://github.com/aivrar/rocko-talking-studio) · [Rocko Torrent](https://github.com/aivrar/rocko-torrent) · [Rocko Train Studio](https://github.com/aivrar/rocko-train-studio)
- **5 Official Curated MIT Skill Packs ([`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill)):** [Rocko GameDev Skills](https://github.com/aivrar/rocko-gamedev-skills) · [Rocko 3D Blender Skills](https://github.com/aivrar/rocko-3d-blender-skills) · [Rocko Motion Video Skills](https://github.com/aivrar/rocko-motion-video-skills) · [Rocko UI Craft Skills](https://github.com/aivrar/rocko-ui-craft-skills) · [Rocko Gemini Dev Skills](https://github.com/aivrar/rocko-gemini-dev-skills)
