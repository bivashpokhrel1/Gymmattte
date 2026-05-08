# GymMate - Food & Gym Detector

Streamlit web app that detects **food items** and **gym equipment** from photos (camera or upload) using a **custom-trained YOLOv8 model**.

## Features

- Mobile camera capture with `st.camera_input()`
- Image upload with `st.file_uploader()`
- Custom YOLOv8 inference on CPU
- Bounding boxes, labels, and confidence scores
- Calorie estimation for food items
- Equipment description for gym items
- Object count statistics (total/food/gym)

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── models/
│   └── best.pt                # place your custom-trained model here
└── data/
    ├── nutrition_db.json
    └── equipment_db.json
```

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
streamlit run app.py
```

## Model Setup

1. Train YOLOv8 with your custom food + gym dataset.
2. Download the trained weights file (usually `best.pt`).
3. Put it at:

```text
models/best.pt
```

If the model file is missing, the app shows a setup error message.

## Expected Class Examples

- **Food**: `pizza`, `burger`, `ramen`, `banana`, `apple`, `salad`, `rice`, `chicken`
- **Gym**: `dumbbell`, `barbell`, `kettlebell`, `yoga mat`, `treadmill`

Class names from the model should match keys in:

- `data/nutrition_db.json` (food calories)
- `data/equipment_db.json` (gym descriptions)

## Training Command (Colab Example)

```bash
yolo train data=dataset.yaml model=yolov8n.pt epochs=50 imgsz=640
```

## Notes for Submission

- Include screenshots in your report/README.
- Share model link (Google Drive) if repository size is constrained.
- Ensure the app runs locally with `streamlit run app.py`.
