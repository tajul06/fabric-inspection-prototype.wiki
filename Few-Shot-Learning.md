# Few-Shot Learning (WinCLIP & HITL ProtoNet)

Fabric Inspection Pipeline `v2` combines two few-shot mechanisms so operators can inspect unseen fabric patterns and refine defect class boundaries without retraining:

## 1. WinCLIP (`unknown` Pattern Mode)

- **When Used:** Select `pattern_mode="unknown"` when inspecting a fabric pattern not covered by `models/banks/<pattern_id>.npz`.
- **Support Shots:** Provide `3`, `5`, or `10` normal (defect-free) reference images.
- **Lazy Offline Loading:** `WinClipFewShotRunner` loads CLIP/WinCLIP lazily from `models/cache/` (`HF_HUB_OFFLINE=1` and `TRANSFORMERS_OFFLINE=1` are enforced by default).
- **Pre-warming Cache:** Run once with internet access before offline deployment:
  ```powershell
  .venv\Scripts\python.exe scripts/warm_winclip_cache.py
  ```

## 2. Per-Box Prototypical Networks (`OnnxProtoClassifier`)

- **Inference:** Each bounding box from `build_hysteresis_mask()` is cropped with 18% padding, resized to `224×224`, and embedded via `models/onnx/proto_{woven,knitted}_backbone.onnx`.
- **Prototype Matching:** Embeddings are compared via cosine similarity against `models/onnx/prototypes_{woven,knitted}.npz` merged with any user-added HITL crops.
- **HITL Support Updates (`SupportLibraryManager`):**
  - Add crops via the Inspect/Admin UI (`POST /api/support/add`) or place reference images under `models/support/{woven,knitted}/<defect_class>/`.
  - Prototypes reload dynamically without restarting the server.

---

**Last Updated**: December 2026
