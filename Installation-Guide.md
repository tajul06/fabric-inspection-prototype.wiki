# Installation Guide

## Prerequisites

- **Desktop Bundle:** Windows 10/11 (WebView2 or default browser) or Linux x64 (`libgl1`, `libglib2.0-0`, optional WebKit2GTK or default browser).
- **Docker:** Docker Engine + Docker Compose v2.
- **Local Development:** Python 3.12 (for `torch==2.6.0` / `anomalib==2.0.0` compatibility) and [`uv`](https://docs.astral.sh/uv/).

## Local `.venv` Setup

```powershell
git clone -b v2 https://github.com/tajul06/fabric-inspection-prototype.git
cd fabric-inspection-prototype
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

## Model Weights & Memory Banks

`.onnx` weights and `.npz` banks are not stored in Git. Download `FabricQC-models.zip` from the GitHub Release and extract it at the repository root (or inside `FabricQC/` for desktop bundles):

- `models/onnx/` — Shared WRN50 backbone (`patchcore_backbone_wrn50.onnx`), fabric/pattern classifiers, and ProtoNet backbones + `*_classes.json`.
- `models/banks/` — Extracted `float16` `.npz` per-pattern 9-NN memory banks (`<pattern_id>.npz`).
- `models/support/` — Optional HITL defect crops (`woven/` and `knitted/`).
- `models/cache/` — Optional pre-warmed WinCLIP cache (`python scripts/warm_winclip_cache.py`).

## Environment Variables (`app/config.py`)

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `5000` | Waitress listening port (`7860` on HF Spaces) |
| `DATA_DIR` | Repo root (or exe dir) | Directory holding `fabric_inspection.db` (`/app/data` in Docker) |
| `DATABASE_URL` | `sqlite:///<DATA_DIR>/fabric_inspection.db` | Override SQLAlchemy database URI |
| `FLASK_SECRET_KEY` | `dev-secret-change-me` | Flask session secret (override in production) |
| `ADMIN_PIN` | `1234` | PIN for Admin profile CRUD & calibration (override in production) |
| `PREWARM_MODELS` | `1` | Set `1` to prewarm ONNX sessions at startup |
| `ONLINE_CACHE_WARMUP` | unset (`0`) | Set `1` only when warming `models/cache/` online |

## Building Desktop Bundles Locally

```powershell
# Windows -> dist/FabricQC-win64.zip
pwsh scripts/build_windows.ps1
```

```bash
# Linux -> dist/FabricQC-linux-x64.tar.gz
bash scripts/build_linux.sh
```

---

**Last Updated**: December 2026
