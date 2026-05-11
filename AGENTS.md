# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

NotaGen is a symbolic music generation model producing classical sheet music in ABC notation. It uses a three-stage LLM training paradigm: pre-training, fine-tuning, and reinforcement learning (CLaMP-DPO). See `README.md` for full documentation.

### Environment

- **Python 3.10** is required (installed via deadsnakes PPA; the VM default is 3.12).
- A virtualenv lives at `/workspace/.venv`. Always activate it: `source /workspace/.venv/bin/activate`.
- PyTorch is installed as **CPU-only** (`torch==2.3.0+cpu`) since Cloud Agent VMs have no GPU. Training scripts require GPU but inference and the Gradio demo work on CPU (slowly).
- The `torch.autocast(device_type='cuda')` call in `gradio/inference.py` is safe on CPU — it emits a warning but does not error.

### Running the Gradio demo

1. Download NotaGen-X weights (once, ~5.8 GB) into `gradio/`:
   ```
   source /workspace/.venv/bin/activate
   python -c "from huggingface_hub import hf_hub_download; hf_hub_download(repo_id='ElectricAlexis/NotaGen', filename='weights_notagenx_p_size_16_p_length_1024_p_layers_20_h_size_1280.pth', local_dir='gradio')"
   ```
2. Start the demo:
   ```
   cd gradio && python demo.py
   ```
   The app serves on `http://0.0.0.0:7861`. On CPU, a single generation can take several minutes.

### Linting

```
source /workspace/.venv/bin/activate
flake8 --max-line-length=150 --exclude=.venv,__pycache__ .
```

The codebase has pre-existing style warnings; no lint config file is committed.

### Key gotchas

- Each sub-directory (`pretrain/`, `finetune/`, `inference/`, `RL/`, `clamp2/`, `gradio/`) uses `from config import *` and `from utils import *`, so scripts must be run from within their own directory (e.g. `cd gradio && python demo.py`).
- Training scripts (`pretrain/train-gen.py`, `finetune/train-gen.py`, `RL/train.py`) require CUDA GPUs and are not runnable in the Cloud Agent VM.
- The `inference/inference.py` module creates output directories at import time and depends on star-imported config — import it only from within `inference/`.
- Model weights (`.pth` files) are not committed; they must be downloaded from HuggingFace (`ElectricAlexis/NotaGen`).
