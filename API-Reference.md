# API Reference

All routes are served by Flask + Waitress (`run.py` / `desktop_app.py`).

## Views & Health

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check returning `{"status": "ok"}` (`200`) |
| `GET`, `POST` | `/` | Unified offline ISA-101 HMI (`Inspect`, `Dashboard`, `Admin`) |
| `GET` | `/results/<path:filename>` | Serve generated overlay/heatmap/bbox images from `processed/` |

## Inspection & Preview

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/inspect` | Run full inspection on uploaded image (`file`, `fabric_type`, `pattern_mode`, `sensitivity_preset`, `roll_id`, `order_id`, `profile_id`, `fabric_width_cm`, `fabric_height_cm`) |
| `POST` | `/api/inspect_latest` | Inspect latest frame from `CameraWorker` |
| `POST` | `/api/blend` | Re-blend heatmap overlay for a `result_id` with custom `alpha` |
| `POST` | `/api/local-score` | Query local anomaly score and defect class at `(x, y)` |
| `POST` | `/api/pipeline-preview` | Generate intermediate preprocessing/anomaly map previews |

> **Auto-Purge:** Frames scoring `0` points (`PASS`) automatically purge temporary artifacts from `processed/` while preserving the SQLite `InspectionRecord`.

## Camera Streaming (`CameraWorker`)

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/camera/start` | Start background OpenCV capture (`source`, `width`, `height`) |
| `POST` | `/api/camera/stop` | Stop active `CameraWorker` |
| `GET` | `/api/camera/stream` | Live MJPEG stream |
| `GET` | `/api/camera/frame` | Single latest JPEG frame |

## Support Library, History & Admin

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/support/add` | Add HITL defect crop to `models/support/{woven,knitted}/<class>/` and reload prototypes |
| `GET` | `/api/history` | Query recent `InspectionRecord` entries (filterable by `roll_id`, `decision`) |
| `GET` | `/api/export_csv` | Export inspection history as CSV |
| `GET`, `POST` | `/api/profiles` | List or create custom `FabricProfile` thresholds |
| `DELETE` | `/api/profiles/<int:profile_id>` | Delete custom `FabricProfile` |
| `POST` | `/api/admin/unlock` | Verify `ADMIN_PIN` for Admin workspace actions |

---

**Last Updated**: December 2026
