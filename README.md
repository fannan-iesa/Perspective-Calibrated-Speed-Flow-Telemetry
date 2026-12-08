# Highway Vehicle Speed Estimation & Traffic Telemetry

End-to-end computer vision pipeline that detects, tracks, and calculates real-world speeds of highway vehicles from 4K traffic footage using **YOLOv8x**, **ByteTrack**, and **homography-based perspective transformation**, exporting frame-by-frame telemetry for traffic analytics.

![Traffic Speed Estimation Demo](assets/demo.gif)

[![Open In Colab]([https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/01_detection_and_speed.ipynb)](https://colab.research.google.com/drive/11g_ep2_DDzCh4FL-K8eYt6an0YcL3w1m)

---

## Why Homography?

Measuring pixel displacement directly from a roadside camera produces inaccurate speeds because of perspective distortion: a vehicle traveling 100 km/h near the horizon moves only a few pixels per frame, while a vehicle at the same speed in the foreground crosses dozens of pixels.

To solve this, the pipeline maps a trapezoidal Region of Interest (ROI) on the highway onto a flat, top-down **25m × 250m** bird's-eye coordinate plane using OpenCV perspective transformation (`cv2.getPerspectiveTransform`), converting pixel coordinates into real-world meters before computing velocity.

| Input ROI (Camera Perspective) | Output (Tracked & Calibrated) |
| :---: | :---: |
| ![ROI Polygon](assets/roi_polygon.png) | ![Tracked Output](assets/demo.gif) |

---

## Pipeline Architecture

1. **Object Detection (`YOLOv8x`):** Runs inference at `1280px` resolution (`conf > 0.3`) to accurately catch distant vehicles near the top of the ROI.
2. **Spatial Filtering & NMS:** Filters detections to vehicles inside the highway polygon zone and applies Non-Maximum Suppression (`IoU = 0.5`).
3. **Multi-Object Tracking (`ByteTrack`):** Assigns persistent `tracker_id`s across frames and maintains a rolling coordinate history (`deque`) per vehicle.
4. **Bird's-Eye Projection & Speed Calculation:** Transforms each vehicle's bottom-center anchor point into meters and computes speed once at least `0.5s` (`12+` frames at `25 FPS`) of movement history is buffered:
   $$\text{Speed (km/h)} = \frac{\vert{}y_{\text{end}} - y_{\text{start}}\vert{}}{\Delta t} \times 3.6$$
5. **Telemetry Export:** Logs per-frame tracking and speed records to `data/vehicle_tracking_data.csv` for downstream statistical analysis.

---

## Exported Telemetry Schema

Running the CV pipeline generates `vehicle_tracking_data.csv` with the following fields:

| Column | Type | Description |
| :--- | :--- | :--- |
| `frame` | `int` | Video frame index (`0`–`537`) |
| `timestamp_sec` | `float` | Elapsed video time in seconds (`25 FPS`) |
| `tracker_id` | `int` | Unique vehicle ID assigned by ByteTrack |
| `class_id` | `int` | COCO class ID (e.g., `2`: car, `5`: bus, `7`: truck) |
| `confidence` | `float` | YOLOv8x detection confidence score |
| `x_meters` | `float` | Lateral position on the `25m`-wide road plane |
| `y_meters` | `float` | Longitudinal position along the `250m` stretch |
| `speed_kmh` | `float` | Estimated vehicle speed in km/h |

---

## Repository Structure

```text
├── assets/
│   ├── roi_polygon.png               # Highway ROI calibration visualization
│   └── demo.gif                      # Output preview with bounding boxes, traces & speeds
├── data/
│   └── vehicle_tracking_data.csv     # Exported frame-by-frame vehicle telemetry
├── notebooks/
│   ├── 01_detection_and_speed.ipynb  # YOLOv8x + ByteTrack + Homography pipeline
│   └── 02_traffic_analysis.ipynb     # Exploratory data analysis & traffic visualizations
├── .gitignore
├── requirements.txt
└── README.md
