# Fabric Inspection Pipeline Wiki

Welcome to the **Fabric Inspection Pipeline (`v2`)** documentation — an offline automated textile defect inspection system with shared ONNX PatchCore inference, two-stage hysteresis + per-box ProtoNet classification, ASTM D5430 4-point grading, Docker support, and standalone Windows/Linux desktop bundles.

## Pages

### Getting Started
- [Quick Start](Quick-Start) — Run via Desktop Bundle, Docker Compose, or local `.venv`
- [Installation Guide](Installation-Guide) — Prerequisites, `uv` setup, model placement, and troubleshooting

### Architecture & Models
- [Model Architecture](Model-Architecture) — Shared `wide_resnet50_2` ONNX backbone, `float16` `.npz` 9-NN banks, hysteresis, and ProtoNet
- [Few-Shot Learning](Few-Shot-Learning) — WinCLIP unknown-pattern mode and HITL support crop management

### Usage & API
- [Web Interface](Web-Interface) — Offline ISA-101 HMI (`Inspect`, `Dashboard`, `Admin`), Auto-Stride, and presets
- [API Reference](API-Reference) — HTTP endpoints for inspection, camera streaming, profiles, history, and health checks

### Operations
- [Troubleshooting](Troubleshooting) — Offline cache, camera, Docker volumes, and desktop bundle issues

---

**Last Updated**: December 2026
