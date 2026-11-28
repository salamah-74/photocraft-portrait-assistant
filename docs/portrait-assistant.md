# Portrait Assistant

Open a portrait, zoom in, and use the Elliptical Marquee or Lasso tool to select one temporary blemish. Include the spot and its immediate edge. Open **Window → Portrait Assistant**. Enter “Remove the pimple I selected and keep the surrounding skin texture natural” or use the example in the panel.

Compare the two enlarged crops. **Apply repair** adds one **Blemish repair** layer at the original document resolution. Reduce its opacity to soften the result. **Discard preview** closes the proposal. **Edit → Undo** reverses an applied repair. Choose **File → Save As** with a new filename to keep an editable layered copy, or export a separate image.

## What runs where

- PhotoCraft keeps the photograph, coordinates, selection, crop, preview and repair pixels on the computer. The signed-in Codex service receives the typed instruction, whether a suitable selection exists, and the success or failure of the preview. The model can request one preview and has no file or image-upload tool in this panel.
- The native panel starts the installed Codex CLI through its stdio app-server. Replies stream into a session that stays open across turns. **Stop** cancels a running request. **Clear chat** starts over. Closing PhotoCraft ends the session.
- For an opaque 8-bit RGB area, the optional MI-GAN backend renders up to 512 × 512 surrounding pixels and passes a binary mask to a separate, local ONNX Runtime process. It returns RGB values for the marked area. PhotoCraft composites them through the original selection, including feathering. The panel uses the CPU provider to keep GPU memory available to the editor.
- **Use native nearby texture** selects PhotoCraft’s spot-healing algorithm. This also works on higher-bit-depth documents. Both backends limit the selection to 96 × 96 pixels. Changing the document or selection invalidates its preview.

The first editing tool handles one manually marked blemish. Automatic facial-feature localization, dry-lip corrections and multi-region portrait instructions are subsequent development work.

## Development setup on Windows

Build the native editor and CLI from this checkout using the upstream Windows prerequisites. Install and sign in to the official Codex CLI with its normal login flow. This integration was exercised with Codex CLI 0.167.1. If the executable is outside PATH or the usual x64 npm install, set `PHOTOCRAFT_CODEX_BIN` to the absolute path of the native executable.

```powershell
cargo build --locked -p photocraft -p photocraft-cli
cargo test --locked -p photocraft-engine --lib portrait_
cargo test --locked -p photocraft-ui-egui --lib portrait_assistant
```

For neural inpainting, use a dedicated Python 3.13 environment and the authors' **MI-GAN 512 Places2 ONNX pipeline v2**. The tested CPU packages were NumPy 2.5.5 and ONNX Runtime 1.32.0. The model file is 28,079,181 bytes with SHA-256 `6f1f3530a1a2324b19752018ce756088b07973cda8d7d890034ace5c8a48c40b`. The worker checks it before inference. [Model and download](https://github.com/Picsart-AI-Research/MI-GAN#for-developers)

```powershell
python -m venv .portrait-inference
& .\.portrait-inference\Scripts\python.exe -m pip install numpy==2.5.5 onnxruntime==1.32.0
$env:PHOTOCRAFT_INPAINT_PYTHON = (Resolve-Path .\.portrait-inference\Scripts\python.exe).Path
$env:PHOTOCRAFT_MIGAN_MODEL = (Resolve-Path .\migan_pipeline_v2.onnx).Path
```

Set `PHOTOCRAFT_CONFIG_DIR`, `CRAFT_MCP_DIR` and `CRAFT_FLAGS_FILE` to dedicated development paths and start `photocraft.exe --new-instance`. The Windows development launcher supplied with this checkout sets those paths and the local inference paths automatically.

The following opt-in test sends a short, synthetic text instruction to the signed-in Codex service and verifies preview, apply and undo on a generated document. With the inference paths set, it also exercises the separate model process.

```powershell
cargo test --locked -p photocraft-ui-egui --lib live_codex_proposes_a_real_local_preview_before_any_edit -- --ignored
```
