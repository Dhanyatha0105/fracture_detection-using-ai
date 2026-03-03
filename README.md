# BoneScan AI — X-Ray Fracture Detection

> AI-powered fracture screening from X-ray images, with Grad-CAM heatmaps that
> show *where* the model sees a fracture. Full-stack: a React + TypeScript
> clinician dashboard backed by a Flask + TensorFlow inference server.

![React](https://img.shields.io/badge/Client-React%20%2B%20TS-61DAFB?logo=react)
![Flask](https://img.shields.io/badge/Server-Flask-000000?logo=flask)
![TensorFlow](https://img.shields.io/badge/Model-TensorFlow%2FKeras-FF6F00?logo=tensorflow)

## What it does

1. A clinician uploads an X-ray through the dashboard.
2. The Flask server preprocesses the image and runs a DenseNet121-based CNN to
   classify fracture vs. non-fracture (and severity where available).
3. **Grad-CAM** generates a heatmap highlighting the region driving the
   prediction — turning a black-box score into an explainable result.
4. Patients and their scan history are stored and browsable in the UI.

## Architecture

```
React + TS client (Vite)
        │  REST
        ▼
Flask server ── PreprocessingPipeline ──► AIEngine (DenseNet121 / Keras)
        │                                      │
        │                                      └► Grad-CAM heatmap
        ▼
SQLite (patients + scan history)   storage/{uploads,processed,heatmaps}
```

## Project Structure

```
client/                 React + TypeScript dashboard (Vite)
  src/components/        Dashboard, PatientList, XRayViewer, PatientEntryModal
  src/services/api.ts    API client
server/
  app.py                 Flask REST API
  services/              preprocessing + AI engine
  ai/                    training scripts + Grad-CAM
  models/                trained Keras models (.h5)
  database/              schema + DB utils (SQLite)
index.html              Marketing landing page (BoneScan AI)
```

## Models

Trained on public fracture datasets (FracAtlas + MURA). Three model variants are
included:

| Model | File | Use |
|-------|------|-----|
| Simple binary | `fracture_model_simple.h5` | Fracture / no-fracture |
| Multi-region  | `fracture_model_multi.h5`  | Region-aware classification |
| v2            | `fracture_model_v2.h5`     | Improved DenseNet121 backbone |

## Running locally

**Server**

```bash
cd server
pip install -r requirements.txt
python app.py        # serves the REST API on :5000
```

**Client**

```bash
cd client
npm install
npm run dev          # Vite dev server
```

## Disclaimer

Research and educational prototype only. **Not** a certified medical device and
must not be used for clinical diagnosis.
