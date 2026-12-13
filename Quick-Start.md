# Quick Start

Get **Fabric Inspection Pipeline (`v2`)** running using the standalone desktop bundle, Docker Compose, or a local `.venv`.

## 1. Download & Run (Standalone Desktop Bundle)

Prebuilt `--onedir` bundles (`pywebview` with automatic system-browser fallback) are attached to GitHub Releases:

- **Windows:** Download `FabricQC-win64.zip` and `FabricQC-models.zip`, extract `FabricQC-models.zip` into `FabricQC/`, and run `FabricQC\FabricQC.exe`.
- **Linux:**
  ```bash
  tar -xzf FabricQC-linux-x64.tar.gz
  unzip FabricQC-models.zip -d FabricQC/
  cd FabricQC && ./run.sh
  ```

## 2. Docker Compose

```bash
git clone -b v2 https://github.com/tajul06/fabric-inspection-prototype.git
cd fabric-inspection-prototype
# Place .onnx weights in models/onnx/ and .npz banks in models/banks/
docker compose up --build
```

Open `http://127.0.0.1:5000`. Inspection outputs and SQLite history persist in `./processed` and `./data`.

For Hugging Face Spaces or a custom port:
```bash
docker run -p 7860:7860 -e PORT=7860 fabric-qc
```

## 3. Local `.venv` (`uv`)

```powershell
git clone -b v2 https://github.com/tajul06/fabric-inspection-prototype.git
cd fabric-inspection-prototype
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
.venv\Scripts\python.exe run.py
```

Serves on `http://0.0.0.0:5000` (configurable via `PORT`).

## Verify

- Open `http://127.0.0.1:5000` for the ISA-101 HMI.
- Check `GET http://127.0.0.1:5000/health` → `{"status": "ok"}`.
- Run tests locally:
  ```powershell
  .venv\Scripts\python.exe -m pytest
  ```

---

**Last Updated**: December 2026
