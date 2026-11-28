# Portrait Assistant — AI-planned, locally-executed blemish repair for PhotoCraft

A feature I added to **[PhotoCraft](https://github.com/storytold/photocraft)**, an open-source Photoshop-style image editor written in Rust. You select a blemish and describe the fix in plain English. An LLM agent (OpenAI's Codex) plans the edit, but **the photo never leaves your computer**: the repair runs locally with an inpainting model, and is applied only after you approve a before/after preview, as an undoable layer.

<p align="center"><img src="media/portrait-assistant.png" width="900" alt="Portrait Assistant panel showing a local MI-GAN before/after preview of a selected cheek blemish"></p>

<sub>Test image: NASA astronaut portrait (public domain, via scikit-image), with one synthetic blemish added for testing.</sub>

**What makes it interesting:**
- An LLM is used as a **planner with almost no authority**. It sees only text, can call exactly one argument-less tool once per turn, and never receives pixels.
- The neural model runs in an isolated subprocess that is integrity-checked on every call.
- Edits stay non-destructive and are protected against stale previews.

**Tech:** Rust (egui UI, PhotoCraft engine commands) · Codex app-server over JSON-RPC stdio · ONNX Runtime (CPU or DirectML) · MI-GAN inpainting · Python worker over a binary pipe protocol

## How it works

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Portrait Assistant (Rust / egui)
    participant CX as Codex app-server (sandboxed)
    participant W as Worker thread
    participant M as MI-GAN worker (Python, ONNX Runtime)
    participant E as PhotoCraft engine

    U->>UI: marquee/lasso selection + "remove this blemish"
    UI->>CX: text only: instruction + "selection exists: true"
    CX->>UI: tool call preview_selected_blemish (no arguments)
    UI->>W: Event::Preview (target ≤ 96×96 px)
    W->>M: binary header + RGB crop (≤512²) + mask
    M-->>W: RGB for mask bounding box only
    W-->>UI: before/after textures
    UI-->>CX: text status only ("preview ready")
    U->>UI: Apply repair
    UI->>E: portrait.applyLocalPatch (re-checks doc id, revision, bounds, size)
    E->>E: new "Blemish repair" layer via Session::edit (undoable)
```

**Locking down the agent** (`portrait_assistant/transport.rs`):
- Codex is launched as `codex app-server --stdio` with apps, plugins, hooks, the shell tool, multi-agent, web search and every MCP server disabled.
- Each thread is ephemeral and read-only-sandboxed, and the session aborts if any unexpected tool is advertised.
- The single dynamic tool takes no arguments and returns only a text status, so prompt injection can't steer *what* gets edited. Only the user's own selection is ever touched.

**Repair backends** (`portrait.rs`, `neural.rs`):
- *Nearby texture:* reuses PhotoCraft's spot-heal (`spot_heal_surface` with proximity match).
- *MI-GAN:* a Python worker started with `python -I -B` verifies the model's size and SHA-256, runs ONNX Runtime, and returns pixels only for the mask's bounding box. The result is composited through the feathered selection.

**Safety of the edit:**
- The preview is invalidated if the document or selection changes; the assistant holds a `Weak<Document>` and checks the revision.
- Apply re-validates the document id, revision, bounds and payload size.
- The result is a new layer, so undo restores the original exactly.

## Results (from my verification runs on Windows, 20 Nov 2026)

| Check | Result |
|---|---|
| End-to-end desktop run (Codex planner + local MI-GAN) | 80 px changed, **0 px outside the selection**, undo exact, original file hash unchanged |
| Defect error vs clean reference (mean absolute error) | 16.6 → 9.2 |
| MI-GAN on CPU | 0.54 s per repair, ~484 MiB peak memory |
| MI-GAN on GPU (DirectML, RTX 5060) | ~80 ms warm, ~640 MiB VRAM |
| Engine tests I added (`cargo test -p photocraft-engine --lib portrait_`) | **3 / 3 pass** (re-run 28 Nov 2026) |
| PSD save/reopen with repair layer, redo/undo, oversized/missing selection rejection | pass |

The raw evidence is in [`verification/`](verification/).

## Also fixed: a Windows accessibility crash

Opening menus on Windows could panic inside `accesskit_consumer` 0.39.2, because egui emitted `controls` relations pointing at popup nodes that were no longer in the accessibility tree. I added a small egui plugin (`accessible_controls.rs`) that drops relations to nodes that aren't live, reproduced the original panic in a replay, and verified the fix with Windows UI Automation menu counts.

## What's in this repository

PhotoCraft itself is ~840k lines of Rust by the ArtCraft team and contributors. My work is a **~1,150-line change** across the engine and UI crates:

| File (in PhotoCraft) | Purpose |
|---|---|
| `crates/ui-egui/src/portrait_assistant.rs` | panel, chat, preview state, apply/discard |
| `crates/ui-egui/src/portrait_assistant/transport.rs` | sandboxed Codex app-server client |
| `crates/ui-egui/src/portrait_assistant/neural.rs` + `migan_worker.py` | MI-GAN bridge |
| `crates/engine/src/cmd/retouch_cmds/portrait.rs` + tests | `portrait.healSelection`, `portrait.applyLocalPatch` |
| `crates/ui-egui/src/accessible_controls.rs` | Windows AccessKit fix |

- [`patches/portrait-assistant.patch`](patches/portrait-assistant.patch): the full diff against upstream commit `856f865`.
- [`docs/portrait-assistant.md`](docs/portrait-assistant.md): the feature's design notes.

To try it, apply the patch to a PhotoCraft checkout at that commit, then:
1. Install the Codex CLI and sign in.
2. Download the MI-GAN ONNX model (`migan_pipeline_v2.onnx`, MIT licence, Picsart AI Research).
3. Build with `cargo run --release`.

## Status and next steps

- One blemish at a time, up to 96×96 px.
- In progress: a texture-preserving discoloration correction (`portrait.correctDiscoloration`). It's not included here because it doesn't compile yet.
- Possible next step: offer the AccessKit fix upstream as a standalone PR.

## Credits and licences

- PhotoCraft © ArtCraft Team and PhotoCraft contributors (MIT OR Apache-2.0). The licence texts are in [`third_party/photocraft/`](third_party/photocraft/) because the patch modifies their files.
- ArtCraft's name and logos are not covered by those licences and aren't used here.
- MI-GAN by Picsart AI Research (MIT). Codex is a product of OpenAI; this project isn't affiliated with or endorsed by OpenAI or ArtCraft.
