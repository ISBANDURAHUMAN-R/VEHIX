## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/VEHIX/actions"><img src="https://github.com/ISBANDURAHUMAN-R/VEHIX/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>   <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">   <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white" alt="FastAPI">   <img src="https://img.shields.io/badge/YOLOv8-Ultralytics-111F68" alt="YOLOv8">   <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⌘ REST API

*Document endpoints.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
flowchart TD
    Video["Traffic\nCamera\nFeed<br/>/\nSu\nrveillance Frames"] --> Ingest["FastAPI\nIngestion<br\n/>Endpoint\n"]
    Ingest --> Pre["Image\nPreprocessing<\nbr/>(Ope\nnCV Resize)"]
    Pre --> YOLO["Ultralytics\nYOLOv8<b\nr/>Neural\nInference"]
    YOLO --> BBox["Bounding\nBox\n&<br/>Confidence\\nnScores"]
    BBox --> Class["Multi-Class\nVehicle<\nbr/>(Cars,\nTrucks,\nBus)"]
    Class --> Density["Traffic\nDensity\n&<br/>Flow\nCounter\nEngine"]
    Density --> API["FastAPI\nTelemetry<br\n/>+\nAnnotated Frames"]
    API --> UI["React 18\n&\nRecharts<br/>Analyt\nics\nDashboard"]
```

```mermaid
flowchart LR
    Upload["Upload\nImage\nor<br/>Video\nFrame"] --> Detect["Run\nYOLOv8\nNano<br/>Objec\nt\nDetection"]
    Detect --> Count["Tally\nPer-Class<br/>\nVehicle\nCounts"]
    Count --> Annotate["Draw\nBounding\nBoxes<br/>&\\nnConfidence %"]
    Annotate --> Dashboard["Display\nMetrics\n&<br/>Donut\nCharts"]
```

```mermaid
flowchart TD
    Video["Traffic Camera\nFeed<br/>/\nSurveillance Frames"] --> Ingest["FastAPI\nIngestion<br/>Endpoint\n"]
    Ingest --> Pre["Image\nPreprocessing<br/>(Ope\nnCV Resize)"]
    Pre --> YOLO["Ultralytics\nYOLOv8<br/>Neural\nInference"]
    YOLO --> BBox["Bounding Box\n&<br/>Confidence\nScores"]
    BBox --> Class["Multi-Class\nVehicle<br/>(Cars,\nTrucks, Bus)"]
    Class --> Density["Traffic Density\n&<br/>Flow Counter\nEngine"]
    Density --> API["FastAPI\nTelemetry<br/>+\nAnnotated Frames"]
    API --> UI["React 18 &\nRecharts<br/>Analytics\nDashboard"]
```

```mermaid
flowchart LR
    Upload["Upload Image\nor<br/>Video Frame"] --> Detect["Run YOLOv8\nNano<br/>Object\nDetection"]
    Detect --> Count["Tally\nPer-Class<br/>Vehicle\nCounts"]
    Count --> Annotate["Draw Bounding\nBoxes<br/>&\nConfidence %"]
    Annotate --> Dashboard["Display Metrics\n&<br/>Donut Charts"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

VEHIX is a computer vision platform designed for traffic monitoring, road surveillance, and vehicle classification. It pairs a high-performance FastAPI backend executing Ultralytics YOLOv8 inference with a modern React dashboard to process images, identify vehicle categories, and compute traffic metrics.

## System Architecture

```mermaid
flowchart TD
    Video["Traffic Camera Feed<br/>/ Surveillance Frames"] --> Ingest["FastAPI Ingestion<br/>Endpoint"]
    Ingest --> Pre["Image Preprocessing<br/>(OpenCV Resize)"]
    Pre --> YOLO["Ultralytics YOLOv8<br/>Neural Inference"]
    YOLO --> BBox["Bounding Box &<br/>Confidence Scores"]
    BBox --> Class["Multi-Class Vehicle<br/>(Cars, Trucks, Bus)"]
    Class --> Density["Traffic Density &<br/>Flow Counter Engine"]
    Density --> API["FastAPI Telemetry<br/>+ Annotated Frames"]
    API --> UI["React 18 & Recharts<br/>Analytics Dashboard"]
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Upload["Upload Image or<br/>Video Frame"] --> Detect["Run YOLOv8 Nano<br/>Object Detection"]
    Detect --> Count["Tally Per-Class<br/>Vehicle Counts"]
    Count --> Annotate["Draw Bounding Boxes<br/>& Confidence %"]
    Annotate --> Dashboard["Display Metrics &<br/>Donut Charts"]
```

## Setup

```bash

## 1. Backend Setup

python -m venv backend/.venv
source backend/.venv/bin/activate  # On Windows: backend\.venv\Scripts\activate
pip install -r backend/requirements.txt

## 2. Frontend Setup

cd frontend
npm install
```

## Usage

```bash

## 1. Start Backend (From Repository Root)

uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload

## 2. Start Frontend (From Frontend/)

npm run dev
```

Open the local Vite dev server URL (typically `http://localhost:5173`) to upload frames and view analytics.

## Testing

```bash

## Verify Python Backend Compilation (Matches Ci)

python -m compileall backend

## Verify Frontend Typescript & Production Build

cd frontend
npm run build
```

## Future Improvements

- Real-time RTSP video stream ingestion and tracking across frames.
- Speed estimation and lane-occupancy analytics.
- Exportable CSV/JSON traffic reports.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, commit your changes, and open a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

