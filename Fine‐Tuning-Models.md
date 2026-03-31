# Fine-Tuning Models (Fix this Page)
 
The pipeline uses several fine-tuned YOLOv8 models. This page describes how to train or retrain them on custom datasets.
 
---
 
## Model Overview
 
| Model | Task | Architecture | Notes |
|-------|------|-------------|-------|
| Fine-tuned YOLO | Car objects (motors) | YOLOv8-small | Custom dataset |
| Screw YOLO | Screw detection | YOLOv8-small | Low conf threshold (0.3) |
| OBB YOLO | Screwdriver detection | YOLOv8-OBB | Oriented bounding boxes |
| Pose YOLO | Subdoor corners | YOLOv8-Pose | Keypoint-based |
 
Trained model weights are stored in `r4s/src/perception/models/`.
 
---
 
| `model_type` value | Model loaded |
|--------------------|-------------|
| `fine_tuned` | Package's fine-tuned weights |
| `screw` | Screw-specific model weights |
| `default` / `unit` | YOLOv8n COCO pretrained weights |
| *(explicit path)* | Whichever `.pt` file is passed via `model_path` |
 
The dispatcher dynamically overrides `model_type` when a task is triggered, so the correct model is always loaded for the requested class.
 