# RViz Visualization
 
The package includes pre-built RViz 2 configuration files for visualizing each task's output. All debug topics are published as standard RViz-compatible message types.
 
---
 
## Launching RViz
 
```bash
rviz2
```
 
To load a pre-configured layout, open RViz and load one of the `.rviz` files from the package:
 
```
r4s/src/perception/perception/rviz/
├── final.rviz           # Combined view — all tasks
├── place_object.rviz    # Table segmentation and placement zone
└── pose_estimation.rviz # Object detection and pose markers
```
 
Or load directly from the command line:
 
```bash
rviz2 -d $(ros2 pkg prefix perception)/share/perception/rviz/final.rviz
```
 
---
 
## Debug Topics by Task
 
### Car Object Detection & Screw Detection
 
| Topic | Type | Description |
|-------|------|-------------|
| `/annotated_images` | `sensor_msgs/Image` | YOLO bounding box overlay |
| `/car/pose` | `geometry_msgs/PoseStamped` | Detected car object 3D pose |
| `/screw/pose` | `geometry_msgs/PoseStamped` | Detected screw 3D pose |
| `/cropped_pointcloud` | `sensor_msgs/PointCloud2` | Point cloud cropped to detection region |
 
### Place Object
 
| Topic | Type | Description |
|-------|------|-------------|
| `/perception/target_place_pose` | `geometry_msgs/PoseStamped` | Safe placement target pose |
| `/perception/debug/table_plane` | `sensor_msgs/PointCloud2` | Segmented table surface |
| `/perception/debug/objects` | `sensor_msgs/PointCloud2` | Detected occupied regions |
| `/perception/debug/viz_sphere` | `visualization_msgs/Marker` | Sphere showing placement zone size |
| `/perception/debug/viz_arrow` | `visualization_msgs/Marker` | Arrow pointing to placement pose |
 
### Subdoor Pose
 
| Topic | Type | Description |
|-------|------|-------------|
| `/body_markers` | `visualization_msgs/MarkerArray` | Corner markers of subdoor panel |
 
### Table Height
 
| Topic | Type | Description |
|-------|------|-------------|
| `/table_height_value` | `std_msgs/Float32` | Estimated height in metres |
| `/perception/table_pose` | `geometry_msgs/PoseStamped` | Table surface pose in robot base frame |
| `/perception/debug/table_height_plane` | `sensor_msgs/PointCloud2` | Segmented table plane |
| `/perception/debug/table_height_viz` | `visualization_msgs/MarkerArray` | Height visualisation markers |
 
### Screwdriver (OBB)
 
| Topic | Type | Description |
|-------|------|-------------|
| `/object_pose_screwdriver` | `geometry_msgs/PoseStamped` | 6D pose of screwdriver |
 
---
 
## Suggested RViz Display Setup
 
For a general perception view, add these displays in RViz:
 
1. **Image** → `/annotated_images` — see YOLO detections overlaid on RGB
2. **PointCloud2** → `/cropped_pointcloud` — cropped 3D region around detection
3. **Axes / PoseStamped** → `/car/pose` or `/screw/pose` — 3D pose arrow
4. **MarkerArray** → `/body_markers` — subdoor corner points
5. **PointCloud2** → `/perception/debug/table_plane` — table surface
6. **Marker** → `/perception/debug/viz_sphere` — placement sphere
 
Set the **Fixed Frame** to `eddie_base_footprint` when working with robot-frame poses, or `camera_color_optical_frame` for camera-frame visualizations.
 