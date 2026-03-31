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
 
## Fine-Tuning Workflow
 
### 1. Navigate to the fine-tuning folder
 
```bash
cd Annotation_and_fine-tuning
```
 
### 2. Create and activate a virtual environment
 
```bash
python3.12 -m venv venvTrain
source venvTrain/bin/activate
pip install -r requirements.txt
```
 
### 3. Download the Dataset
 
Download the dataset from the [GitHub Releases](https://github.com/Robots4Sustainability/perception/releases) page and place it in the `Annotation_and_fine-tuning/` folder.
 
### 4. Run `main.ipynb`
 
The notebook performs the following steps:
1. **File renaming** — normalises dataset filenames if needed
2. **Vision Transformer labelling assist** — uses a ViT to suggest bounding boxes
3. **YOLO-format annotation display** — verify labels visually
4. **YOLOv8 training** — trains on your custom dataset
 
The trained weights are saved to:
```
runs/detect/xxxx/weights/best.pt
```
 
### 5. Test with `Inference.ipynb`
 
Run `Inference.ipynb` to evaluate the trained model on test images before deploying it to the robot.
 
---
 
## Training Command (Tool Detection)
 
```bash
yolo task=detect mode=train \
  model=yolov8s.pt \
  data=datasets/tools/data.yaml \
  epochs=50 \
  imgsz=640
```
 
---
 
## Model Performance
 
### Tool Detection Model
 
| Metric | Value | Target |
|--------|-------|--------|
| mAP@0.5 | **0.9813** | > 0.95 ✅ |
| Precision | **0.9907** | — |
| Recall | **0.9755** | — |
 
---
 
## Deploying a Custom Model
 
After training, copy your `best.pt` to the models directory and either:
 
**Option A — Override via parameter:**
```bash
ros2 run perception action_yolo_node --ros-args \
  -p model_path:=/absolute/path/to/best.pt \
  -p conf_threshold:=0.6
```
 
**Option B — Set as default fine-tuned model:**
 
Replace the appropriate file in `r4s/src/perception/models/` and rebuild:
```bash
colcon build --symlink-install
```
 
---
 
## Model Selection Logic
 
Each YOLO node selects its model based on the `model_type` parameter:
 
| `model_type` value | Model loaded |
|--------------------|-------------|
| `fine_tuned` | Package's fine-tuned weights |
| `screw` | Screw-specific model weights |
| `default` / `unit` | YOLOv8n COCO pretrained weights |
| *(explicit path)* | Whichever `.pt` file is passed via `model_path` |
 
The dispatcher dynamically overrides `model_type` when a task is triggered, so the correct model is always loaded for the requested class.
 