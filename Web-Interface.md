# Web Interface (Offline ISA-101 HMI)

Fabric Inspection Pipeline `v2` uses a single-page offline ISA-101 HMI (`app/templates/index.html`, `app/static/css/hmi.css`) with zero external CDNs (vendored Alpine.js and Tailwind assets live under `app/static/vendor/`).

## Workspaces

1. **Inspect (`app/static/js/inspection.js`):**
   - **Source Selection:** Upload image or stream from `CameraWorker` (MJPEG) / browser `getUserMedia` fallback.
   - **Auto-Stride:** Computes capture interval from `FOV / Roll Speed` and pauses/stops cleanly on errors or source switches.
   - **Roll Lock:** Optional `roll_id` / `order_id` locking via `RollLockStore` so fabric/pattern predictions stay consistent across a roll.
   - **Sensitivity Presets:**
     - `Strict` (`0.40 / 0.45`)
     - `Balanced` (`0.50 / 0.55`)
     - `Lenient` (`0.65 / 0.70`)
     - Or any custom `FabricProfile`.
   - **Results & Overlays:** Displays original, heatmap, blended (`alpha` slider), and bounding-box overlays (`<class> <conf>%`), `detected_classes[]`, ASTM D5430 4-point penalty, and `PASS` / `HOLD` / `REJECT` decision.
   - **HITL Support Capture:** Submit defect crops directly to `/api/support/add` to update `OnnxProtoClassifier` prototypes.

2. **Dashboard (`app/static/js/dashboard.js`):**
   - Live KPIs (pass/hold/reject counts), roll-filtered inspection history from SQLite, defect breakdown, and one-click CSV export (`/api/export_csv`).

3. **Admin (`app/static/js/admin.js`):**
   - PIN-gated (`ADMIN_PIN`, default `1234` via `/api/admin/unlock`) CRUD for custom `FabricProfile` thresholds and sensitivity presets.

---

**Last Updated**: December 2026
