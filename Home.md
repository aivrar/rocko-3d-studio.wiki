[![Rocko 3D Studio](https://raw.githubusercontent.com/aivrar/rocko-3d-studio/main/docs/assets/hero.png)](https://agentrocko.com/)

# Rocko 3D Studio Wiki

**Rocko 3D Studio** is a community **Rocko App** (`agent-rocko-app`) wrapping [`microsoft/TRELLIS.2`](https://github.com/microsoft/TRELLIS.2) (MIT) for single-image to textured 3D asset (`.glb` with PBR materials) generation with a built-in interactive Canvas 3D turntable preview.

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
`asset_list`, `asset_save`, `preflight`, `generate_3d`, `mesh_preview`, `asset_export`, `runtime_status`.

---

## Agent Rocko Ecosystem

- **Core Workspace:** [Agent Rocko](https://github.com/aivrar/AgentRocko) · [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [Windows `.exe` Releases](https://github.com/aivrar/AgentRocko/releases/latest)
- **All 7 Official Rocko Apps:** [Rocko App Manager](https://github.com/aivrar/rocko-app-manager) · [Rocko DAW](https://github.com/aivrar/rocko-daw) · [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko LoRA Studio](https://github.com/aivrar/rocko-lora-studio) · [Rocko Talking Studio](https://github.com/aivrar/rocko-talking-studio) · [Rocko Torrent](https://github.com/aivrar/rocko-torrent) · [Rocko Train Studio](https://github.com/aivrar/rocko-train-studio)
