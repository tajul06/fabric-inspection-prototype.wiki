# Troubleshooting

## 1. Missing ONNX Models or `.npz` Memory Banks
- **Symptom:** Startup logs `ONNX model file not found` or `SharedPatchCoreRunner` falls back / fails.
- **Fix:** Extract `FabricQC-models.zip` from the GitHub Release so `models/onnx/*.onnx` and `models/banks/*.npz` exist at the repo root (or inside `FabricQC/` for desktop bundles). You can also re-export/extract them with:
  ```powershell
  .venv\Scripts\python.exe scripts/export_anomalib_wrn50_backbone.py
  .venv\Scripts\python.exe scripts/extract_ckpt_banks.py --ckpt path\to\model.ckpt --pattern woven_new --output-dir models/banks
  ```

## 2. WinCLIP Offline Cache Miss
- **Symptom:** `RuntimeError` mentioning `warm_winclip_cache.py` or `ONLINE_CACHE_WARMUP=1`.
- **Fix:** Run once with internet access to populate `models/cache/`:
  ```powershell
  .venv\Scripts\python.exe scripts/warm_winclip_cache.py
  ```

## 3. Camera Access Blocked or Green Noise
- **Browser `getUserMedia`:** Requires `http://127.0.0.1` / `localhost` or HTTPS.
- **DroidCam / USB Camera:** If frames show green noise, switch to MJPEG mode or use the backend `CameraWorker` (`/api/camera/start`).

## 4. Docker SQLite Persistence
- **Symptom:** Inspection history resets on container restart or SQLite fails to open `fabric_inspection.db`.
- **Fix:** Mount a directory (`./data:/app/data` with `DATA_DIR=/app/data`, as configured in `docker-compose.yml`) rather than mounting a single `.db` file directly.

## 5. Desktop Bundle (`pywebview`) Falls Back to Browser
- **Symptom:** `FabricQC.exe` or `./run.sh` opens your default web browser instead of a native window.
- **Cause:** Missing Microsoft Edge WebView2 Runtime (Windows) or GTK/WebKit2GTK (Linux). The app automatically falls back to `webbrowser.open()` and continues serving normally.

---

**Last Updated**: December 2026
