<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Vision Pipeline Tasks</h1>
<p>The pipeline exposes <strong>6 tasks</strong>, each triggered by name via the Brain Client or directly via the ROS 2 action interface. Below is a detailed description of each.</p>
<hr>
<h2>Task Overview</h2>

Task Name | Description | Output Topic | Source File
-- | -- | -- | --
car_objects | YOLO detection + 3D pose of car parts | /car/pose | action_yolo_object_detection.py + action_pose_pca.py
place_object | Finds a safe empty zone on the table to place an object | /perception/target_place_pose | place_object.py
subdoor_pose | Estimates 3D corner poses of a subdoor panel | /body_markers | subdoor_pose_estimator.py
detect_screws | YOLO detection + 3D pose of screws | /screw/pose | action_yolo_object_detection.py + action_pose_pca.py
detect_screwdriver | OBB detection + 6D pose of screwdriver | /object_pose_screwdriver | action_obb_object_detection.py + action_obb_pose.py
table_height | RANSAC-based table surface height estimation | /perception/table_pose | table_height_ransac.py


<p><strong>Key parameters:</strong></p>
<ul>
<li><code>mode</code>: <code>test</code> or <code>actual</code></li>
<li><code>test_radius</code>: float (metres), default <code>0.07</code></li>
<li><code>safety_margin</code>: float (metres), default <code>0.02</code></li>
<li><code>debug_viz</code>: bool — publishes debug point clouds and markers to RViz</li>
</ul>
<p><strong>Outputs:</strong></p>
<ul>
<li><code>/perception/target_place_pose</code> — <code>PoseStamped</code> of the safe placement point</li>
</ul>
<p><strong>Trigger:</strong></p>
<pre><code class="language-bash">ros2 run perception brain_client place_object
</code></pre>
<hr>
<h2>3. Subdoor Poses</h2>
<p><strong>Task name:</strong> <code>subdoor_pose</code></p>
<p>Uses YOLOv8-Pose to detect human body keypoints repurposed for subdoor panel corner estimation. Returns up to 4 corner <code>PoseStamped</code> markers.</p>
<p><strong>Node activated:</strong> <code>subdoor_pose_estimator</code></p>
<p><strong>Inputs:</strong> Aligned RGB image + point cloud</p>
<p><strong>Outputs:</strong></p>
<ul>
<li><code>/body_markers</code> — <code>MarkerArray</code> (namespace <code>corners</code>) with one marker per detected corner</li>
</ul>
<p><strong>Result message format:</strong></p>
<pre><code>Subdoor estimated successfully with 4 corner markers.
Pose 0: x=0.512, y=-0.034, z=0.891
...
</code></pre>
<p><strong>Trigger:</strong></p>
<pre><code class="language-bash">ros2 run perception brain_client subdoor_pose
</code></pre>
<hr>
<h2>4. Screw Detection</h2>
<p><strong>Task name:</strong> <code>detect_screws</code></p>
<p>Detects screws using a dedicated fine-tuned YOLOv8 model (low confidence threshold: 0.3) and estimates their 3D positions via point cloud cropping and PCA.</p>
<p><strong>Nodes activated:</strong> <code>yolo_screw_node</code> → <code>cropper_screw_node</code></p>
<p><strong>Model:</strong> Screw-specific fine-tuned weights, <code>conf_threshold: 0.3</code></p>
<p><strong>Outputs:</strong></p>
<ul>
<li><code>/screw/pose</code> — <code>PoseStamped</code> centroid of detected screw</li>
<li><code>/screw/radius</code> — <code>Float32</code> bounding sphere radius</li>
</ul>
<p><strong>Trigger:</strong></p>
<pre><code class="language-bash">ros2 run perception brain_client detect_screws
</code></pre>
<hr>
<h2>5. Screwdriver Detection</h2>
<p><strong>Task name:</strong> <code>detect_screwdriver</code></p>
<p>Uses <strong>YOLOv8-OBB</strong> (Oriented Bounding Box) to detect the screwdriver's precise orientation. The point cloud is then cropped to the OBB region and a 6D pose (position + quaternion) is estimated.</p>
<p><strong>Nodes activated:</strong> <code>obb_detector_node</code> → <code>point_obb_cloud_cropper_node</code></p>
<p><strong>Why OBB?</strong> Standard axis-aligned bounding boxes cannot capture tool orientation. OBB gives a rotated box that aligns with the object's principal axis, enabling accurate 6D pose estimation.</p>
<p><strong>Outputs:</strong></p>
<ul>
<li><code>/object_pose_screwdriver</code> — <code>PoseStamped</code> with full 6D pose (position + quaternion orientation)</li>
</ul>
<p><strong>Result message format:</strong></p>
<pre><code>Screwdriver detected at [x: 0.312, y: -0.045, z: 0.723]
Orientation: [qx: 0.012, qy: 0.034, qz: 0.707, qw: 0.706]
</code></pre>
<p><strong>Trigger:</strong></p>
<pre><code class="language-bash">ros2 run perception brain_client detect_screwdriver
</code></pre>
<hr>
<h2>6. Table Height</h2>
<p><strong>Task name:</strong> <code>table_height</code></p>
<p>Estimates the height of the table surface using RANSAC plane fitting on the 3D point cloud. The result is transformed into the robot's base frame (<code>eddie_base_footprint</code>) via TF2.</p>
<p><strong>Node activated:</strong> <code>table_height_estimator</code></p>
<p><strong>Method:</strong> RANSAC plane segmentation with Open3D, followed by TF2 transform to the robot base frame.</p>
<p><strong>Accuracy:</strong> ±5 cm. A safety margin should be applied by the robot controller.</p>
<p><strong>Outputs:</strong></p>
<ul>
<li><code>/table_height_value</code> — <code>Float32</code> height in metres</li>
<li><code>/perception/table_pose</code> — <code>PoseStamped</code> of the table plane origin in base frame</li>
</ul>
<p><strong>Result message format:</strong></p>
<pre><code>Table Pose Found: [x: 0.000, y: 0.000, z: 0.583 (Height)]
</code></pre>
<p><strong>Trigger:</strong></p>
<pre><code class="language-bash">ros2 run perception brain_client table_height
</code></pre>
<hr>
<h2>Timeout Behaviour</h2>
<p>All tasks poll for results with a <strong>15-second timeout</strong> (150 × 100 ms polls). If no data arrives within this window, the task returns <code>success: false</code> with a timeout message. The dispatcher then deactivates all nodes it activated for that task.</p></body></html><!--EndFragment-->
</body>
</html>