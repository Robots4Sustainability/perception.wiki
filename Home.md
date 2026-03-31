<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Perception Pipeline — Wiki</h1>
<p>Welcome to the <strong>Robots4Sustainability Perception</strong> wiki. This repository provides a complete ROS 2 vision pipeline for robotic object detection, pose estimation, and scene understanding — built on top of YOLOv8 and Open3D, designed for the Kinova robotic arm platform.</p>
<hr>
<h2>📋 Pages</h2>

Page | Description
-- | --
Architecture Overview | System design, nodes, and the action-server pattern
Setup & Installation | Prerequisites, environment setup, and building
Camera Configuration | RealSense and Kinova camera launch instructions
Vision Pipeline Tasks | All 6 tasks: what they do, how to trigger them
Action Server & Brain Client | How the dispatcher and client work
Lifecycle Node System | Lazy vs eager loading, VRAM management
RViz Visualization | Pre-built configs and topic guide
ROS 2 Topics Reference | Full topic listing with types
Fine-Tuning Models | Dataset, training, and evaluation workflow

</body></html><!--EndFragment-->
</body>
</html># Perception Pipeline — Wiki

Welcome to the **Robots4Sustainability Perception** wiki. This repository provides a complete ROS 2 vision pipeline for robotic object detection, pose estimation, and scene understanding — built on top of YOLOv8 and Open3D, designed for the Kinova robotic arm platform.

---

## 📋 Pages

| Page | Description |
|------|-------------|
| [[Architecture Overview](https://claude.ai/chat/Architecture-Overview)](Architecture-Overview) | System design, nodes, and the action-server pattern |
| [[Setup & Installation](https://claude.ai/chat/Setup-and-Installation)](Setup-and-Installation) | Prerequisites, environment setup, and building |
| [[Camera Configuration](https://claude.ai/chat/Camera-Configuration)](Camera-Configuration) | RealSense and Kinova camera launch instructions |
| [[Vision Pipeline Tasks](https://claude.ai/chat/Vision-Pipeline-Tasks)](Vision-Pipeline-Tasks) | All 6 tasks: what they do, how to trigger them |
| [[Action Server & Brain Client](https://claude.ai/chat/Action-Server-and-Brain-Client)](Action-Server-and-Brain-Client) | How the dispatcher and client work |
| [[Lifecycle Node System](https://claude.ai/chat/Lifecycle-Node-System)](Lifecycle-Node-System) | Lazy vs eager loading, VRAM management |
| [[RViz Visualization](https://claude.ai/chat/RViz-Visualization)](RViz-Visualization) | Pre-built configs and topic guide |
| [[ROS 2 Topics Reference](https://claude.ai/chat/Topics-Reference)](Topics-Reference) | Full topic listing with types |
| [[Fine-Tuning Models](https://claude.ai/chat/Fine-Tuning-Models)](Fine-Tuning-Models) | Dataset, training, and evaluation workflow |

---

## 🤖 Quick Start

```bash
# Terminal 1 — Launch all nodes
ros2 launch perception action_launch.py input_source:=robot

# Terminal 2 — Trigger a task
ros2 run perception brain_client <task_name>
```

Available tasks: `table_height` · `detect_screws` · `car_objects` · `subdoor_pose` · `detect_screwdriver` · `place_object`

---

## 🧰 Tech Stack

| Component | Technology |
|-----------|-----------|
| Framework | ROS 2 Jazzy |
| Language | Python 3.12 |
| Object Detection | YOLOv8 (Ultralytics) |
| OBB Detection | YOLOv8-OBB |
| 3D Processing | Open3D |
| Camera | Intel RealSense / Kinova Vision |
| Node Pattern | ROS 2 Lifecycle Nodes |