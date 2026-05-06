# NotaGen Development Guide

## Cursor Cloud specific instructions

### Overview
NotaGen is a symbolic music generation model using a hierarchical GPT2-based architecture. It produces classical sheet music in ABC notation format. The codebase has no formal test suite, linter, or build system — it is a pure Python ML research project.

### Running the Gradio Demo (primary dev verification)
```bash
cd gradio/
python demo.py
```
- Serves on `http://0.0.0.0:7861`
- Requires model weights file `gradio/weights_notagenx_p_size_16_p_length_1024_p_layers_20_h_size_1280.pth` (downloaded from HuggingFace: `ElectricAlexis/NotaGen`)
- Works on CPU (no GPU required), but generation takes ~5-6 minutes per piece on CPU vs seconds on GPU
- The `torch.autocast(device_type='cuda')` in `gradio/inference.py` acts as a no-op on CPU — no code changes needed

### Important caveats
- **No automated tests exist.** Verification is done by running the Gradio demo or executing scripts directly.
- **No linter is configured.** Use `python3 -c "import py_compile; py_compile.compile('file.py', doraise=True)"` for basic syntax checking.
- **Python symlink:** The system uses `python3`; a symlink at `/usr/local/bin/python` points to `python3`. Some scripts use `python` directly.
- **Model weights are NOT in the repo** — they must be downloaded from HuggingFace (`ElectricAlexis/NotaGen`). The Gradio demo needs the NotaGen-X weights (~5.8GB).
- **Data files for training/RL** are not included in the repo. Sample Schubert dataset must be downloaded from Google Drive (see `README.md`).
- **`pyparsing` conflict:** The system-installed `pyparsing` may conflict with pip install. Use `pip install --ignore-installed pyparsing==3.2.1` if needed.

### Module structure
Each subdirectory (`pretrain/`, `finetune/`, `RL/`, `inference/`, `clamp2/`, `gradio/`) has its own `config.py` and `utils.py`. Scripts are run from within their respective directories (relative imports/paths).

### Key commands reference
See `README.md` for full training/inference pipeline commands. The main development workflow entry point is the Gradio demo described above.
