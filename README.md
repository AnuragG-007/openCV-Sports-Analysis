<div align="center">

# 🏎️⚽ SportVision AI

**Sports computer vision • YOLOv11 detection and instance segmentation • ONNX Runtime inference**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-Runtime-005CED)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

[Live demo](https://open-cv-sports-analysis.vercel.app/) · [Model results](#model-evaluation) · [Architecture](#system-architecture) · [Getting started](#getting-started)

</div>

## Overview

SportVision AI is a full-stack computer vision application that turns uploaded sports images and videos into annotated media and structured detections. It combines domain-specific YOLOv11 models, ONNX Runtime deployment, custom OpenCV/NumPy preprocessing and postprocessing, a FastAPI inference service and a responsive Next.js interface.

The central engineering challenge is moving beyond notebook inference: the application explicitly prepares model tensors, decodes predictions and mask prototypes, maps coordinates back to original media, and renders results for a remote frontend.

## Supported analysis modes

| Mode | Model | Task | Classes |
| --- | --- | --- | --- |
| Football | YOLOv11x-seg | Instance segmentation | Player, goalkeeper, referee, ball |
| Formula 1 | YOLOv11l | Object detection | Alpine, Aston Martin, Ferrari, Haas, McLaren, Mercedes, Racing Bulls, Red Bull, Sauber, Williams |

- Upload an image or video and choose the sport-specific mode.
- View annotated frames, confidence scores, bounding boxes, class counts, and football mask contours.
- Receive structured JSON and encoded media through an inference API.
- Use configurable confidence and IoU thresholds, with CPU/GPU execution-provider selection at model startup.

## Visual results

### Football — instance segmentation

| Input | Annotated output |
| --- | --- |
| ![Football test image 1](assets/football_t1.png) | ![Football result 1](assets/football_r1.jpg) |
| ![Football test image 2](assets/football_t2.png) | ![Football result 2](assets/football_r2.jpg) |

### Formula 1 — constructor detection

| Input | Annotated output |
| --- | --- |
| ![F1 test image 1](assets/f1_t1.png) | ![F1 result 1](assets/f1_r1.jpg) |
| ![F1 test image 2](assets/f1_t2.png) | ![F1 result 2](assets/f1_r2.jpg) |

## System architecture

```mermaid
flowchart TD
    UI["Next.js upload and analysis dashboard"] --> API["FastAPI multipart upload"]
    API --> Media["Media detection and size validation"]
    Media --> Image["Image decoding"]
    Media --> Video["OpenCV frame reader / worker pool"]
    Image --> Pre["Letterbox + RGB + NCHW normalization"]
    Video --> Pre
    Pre --> Models{"ONNX Runtime session"}
    Models --> Football["Football segmentation"]
    Models --> F1["F1 detection"]
    Football --> Post["Confidence filtering, NMS and coordinate recovery"]
    F1 --> Post
    Post --> Render["OpenCV boxes / mask contours / labels"]
    Render --> Response["Encoded media + Pydantic detection metadata"]
    Response --> UI
```

## Inference pipeline

### 1. Preprocessing

OpenCV decodes media, converts BGR to RGB and letterboxes a frame to the default 640 × 640 input while preserving aspect ratio. NumPy normalization and tensor transposition produce a float32 NCHW input. The scale and padding offsets are retained for inverse coordinate mapping.

### 2. Detection and segmentation

- ONNX Runtime sessions load once in the FastAPI lifespan and request CUDA then CPU execution providers; availability depends on the installed runtime and hardware.
- Raw prediction orientations are normalized, class/objectness scores interpreted, and low-confidence predictions filtered.
- Cross-class IoU NMS helps suppress duplicate boxes, including overlapping F1 detections.
- Boxes are transformed back to the source image and clipped to valid dimensions.
- Football masks are reconstructed from prototype tensors and coefficients, cropped, unpadded, resized, thresholded and converted into contour points.
- OpenCV renders bounding boxes, labels, confidence values and semi-transparent mask overlays.

### 3. Video processing

The API dispatches video processing to a shared two-worker thread pool. It performs inference on every second source frame by default and reuses the last annotated frame for skipped frames, with a 3,000-source-frame cap. Temporary video files are cleaned up and the encoded result is returned as a data URI.

Counts in video responses are **detections accumulated across sampled frames**, not tracked unique objects. This is uploaded-media analysis, not live-stream tracking.

## Model training and export

The [training notebook](sports-cv.ipynb) contains the Ultralytics training and ONNX export workflow.

| Training setting | Football segmentation | F1 detection |
| --- | ---: | ---: |
| Model initialization | YOLOv11x-seg | YOLOv11l |
| Configured epochs | 60 | 50 |
| Image size | 640 | 640 |
| Batch size | 8 | 16 |
| Optimizer | AdamW | AdamW |
| Learning rate (initial) | 0.001 | 0.01 |
| AMP / image cache | Enabled | Enabled |

The notebook exports the trained checkpoints to ONNX with dynamic input shapes. Model training is distinct from the deployed inference service, which loads exported artifacts rather than running Ultralytics training at request time.

## Model evaluation

The following validation results are reported in the notebook training logs and prior project documentation. They are not newly measured test results or real-world latency benchmarks.

| Validation output | Precision | Recall | mAP@50 | mAP@50:95 |
| --- | ---: | ---: | ---: | ---: |
| Football bounding boxes | 0.959 | 0.920 | **0.947** | 0.688 |
| Football segmentation masks | 0.835 | 0.803 | 0.802 | 0.456 |
| Formula 1 object detection | 0.884 | 0.884 | **0.935** | 0.773 |

Football validation logs cover 337 images and 4,887 instances; F1 validation logs cover 436 images and 687 instances. Box detection and mask segmentation metrics are reported separately, because precise boundaries are a harder requirement than coarse object localization.

The gap between mAP@50 and mAP@50:95 indicates room to improve localization under stricter IoU thresholds. The mask metrics also highlight the need for more precise segmentation boundaries.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | Service metadata |
| GET | `/health` | Check loaded football and F1 models |
| POST | `/analyze` | Analyze uploaded media |
| GET | `/docs` | Interactive Swagger UI |

### Analyze an image or video

```bash
curl -X POST http://localhost:8000/analyze \
  -F "file=@football.jpg" \
  -F "mode=football"
```

The same endpoint accepts `mode=f1`. The response includes:

- `detections`: class ID/name, confidence, bounding box, optional mask points and color.
- `class_counts`, `total_detections` and `inference_time_ms`.
- `processed_image_b64` or `processed_video_url` (video data URI).
- Original filename, media type, sport mode and model metadata.

The configurable default limits are 20 MB per image and 200 MB per video; unsupported media or oversized uploads return errors. A missing model returns HTTP 503.

## Technology stack

| Layer | Tools |
| --- | --- |
| Training | Ultralytics YOLO, PyTorch, annotated sports datasets |
| Inference | ONNX Runtime, NumPy |
| Computer vision | OpenCV — decoding, resizing, NMS support, masks, rendering |
| Backend | FastAPI, Pydantic, Uvicorn |
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Framer Motion |
| Deployment | Docker backend, Vercel frontend |

## Getting started

### Backend

```bash
git clone https://github.com/AnuragG-007/openCV-Sports-Analysis.git
cd openCV-Sports-Analysis/Backend-Sports-Analysis
python -m venv .venv
pip install -r requirements.txt
```

Activate the virtual environment before installing. Copy `.env.example` to `.env` and configure the model paths and allowed origin:

```dotenv
FOOTBALL_MODEL_PATH=./models/football_production_core.onnx
F1_MODEL_PATH=./models/f1_production_core.onnx
ALLOWED_ORIGINS=http://localhost:3000
CONF_THRESHOLD=0.25
IOU_THRESHOLD=0.45
MAX_IMAGE_SIZE_MB=20
MAX_VIDEO_SIZE_MB=200
```

The ONNX weights are not checked into this repository. Export them using the training notebook/checkpoints and place them at the configured paths.

```bash
uvicorn app.main:app --reload --port 8000
```

Check `http://localhost:8000/health` to confirm both models loaded.

### Frontend

In another terminal, from the repository root:

```bash
cd frontend-Sports-Analysis
npm ci
```

Copy `.env.local.example` to `.env.local` and set `NEXT_PUBLIC_API_URL=http://localhost:8000`, then run:

```bash
npm run dev
```

Open `http://localhost:3000`.

## Repository structure

```text
Backend-Sports-Analysis/
├── app/
│   ├── main.py              # FastAPI lifecycle and model loading
│   ├── core/config.py       # Settings
│   ├── models/schemas.py    # Structured response contracts
│   ├── routers/analyze.py   # Media validation and video worker
│   └── utils/inference.py   # OpenCV / ONNX inference pipeline
├── tests/test_api.py
├── Dockerfile
└── requirements.txt
frontend-Sports-Analysis/
├── src/app/                 # Home and sport-specific pages
├── src/components/analysis/ # Upload, processing and results UI
└── src/lib/api.ts
assets/                       # Example inputs and results
sports-cv.ipynb                # Training and export notebook
```

## Testing, scope and roadmap

Basic API smoke tests are included in [tests/test_api.py](Backend-Sports-Analysis/tests/test_api.py); run `pytest tests/` from the backend directory. Inference evaluation requires the exported models and representative fixtures.

Current limitations and future work:

- Add multi-object tracking, stable track IDs and temporal smoothing for video.
- Process skipped frames without repeating the prior annotated frame.
- Stream uploads and video outputs rather than holding large byte arrays and base64 in memory.
- Establish reproducible latency, throughput and resource benchmarks on CPU and GPU.
- Improve mask precision, small-object detection and evaluation on independent footage.
- Add production authentication, stronger upload validation and request/resource controls.

## License

Source code is released under the [MIT License](LICENSE). Sports footage, imagery, logos and other third-party assets remain the property of their respective owners. This educational project is not affiliated with Formula 1 or the depicted teams.

