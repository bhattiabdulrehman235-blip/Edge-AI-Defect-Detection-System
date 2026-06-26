# Edge-AI Defect Detection System

Industrial-grade, edge-deployable computer-vision inspection platform.
Captures images of products (PCBs, parts, produce), runs a YOLOv8 model
(optimized with ONNX Runtime + INT8 quantization) to detect defects, makes a
pass/fail decision, drives hardware outputs (LED / buzzer / relay / motor),
logs every inspection to SQLite, and exposes a REST API + live dashboard.

This repository follows the **Layered Architecture + Pipeline + Event-Driven**
design documented in `docs/ARCHITECTURE.md` (see the design document you were
given). It is written to run in two modes:

- **Simulation mode** (default): runs on any laptop with no camera, no GPIO,
  and no trained model. Camera frames are synthetically generated, GPIO calls
  are mocked and logged, and the detector falls back to a dummy inference
  engine. This lets you demo, test, and grade the *architecture* without
  hardware.
- **Hardware mode**: on a Raspberry Pi with a camera and `RPi.GPIO`/`gpiozero`
  installed, and a real `models/best.onnx` YOLOv8 export present, the same
  code drives real hardware.

The system automatically detects what's available and degrades gracefully —
no code changes needed to move from a laptop demo to a Raspberry Pi
deployment.

## Quick start

```bash
python -m venv venv
source venv/bin/activate        # venv\Scripts\activate on Windows
pip install -r requirements.txt

# Run the full pipeline (simulation mode if no camera/model found)
python app.py

# Run the REST API (in another terminal)
uvicorn api.server:app --reload --port 8000

# Run the live dashboard (in another terminal)
streamlit run ui/dashboard.py
```

## Project layout

```
EdgeAI_Defect_Detection/
├── app.py                 # Main orchestrator / pipeline runner
├── requirements.txt
├── config/                # Centralized configuration (YAML + loader)
├── models/                # Place best.pt / best.onnx here (not included)
├── camera/                # Camera acquisition layer
├── inference/             # Preprocess -> YOLOv8/ONNX inference -> postprocess
├── decision/              # Pass/Fail business logic (Decision Engine)
├── hardware/              # GPIO / LED / buzzer / motor / relay control
├── database/              # SQLite schema + DB access layer
├── logger/                # Centralized structured logging
├── ui/                    # Streamlit operator dashboard
├── api/                   # FastAPI REST endpoints for Industry 4.0 integration
├── utils/                 # Shared helpers (timestamps, image I/O, metrics)
├── images/                # Captured defect images get saved here
├── logs/                  # Rotating log files
└── tests/                 # Unit tests (pytest)
```

## Bringing your own model

1. Train/export a YOLOv8 model: `yolo export model=best.pt format=onnx int8=True`
2. Copy the resulting `best.onnx` into `models/`.
3. Update `config/config.yaml` -> `model.path` and `model.class_names` /
   `model.defect_classes`.
4. Restart `app.py`. The detector will automatically switch from simulated
   detections to real ONNX Runtime inference.

## Running on Raspberry Pi

1. `pip install -r requirements.txt` (this installs `RPi.GPIO`/`gpiozero`
   only if `platform.machine()` indicates an ARM board — see
   `requirements.txt` comments).
2. Set `hardware.simulate: false` and `camera.simulate: false` in
   `config/config.yaml`.
3. Wire LED/buzzer/relay/motor driver to the GPIO pins defined in
   `config/config.yaml` -> `hardware.pins`.
4. `python app.py`

## Tests

```bash
pytest tests/ -v
```
"# Edge-AI-Defect-Detection-System" 
