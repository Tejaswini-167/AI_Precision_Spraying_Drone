
# AI-Powered Precision Spraying Drone for Smart Agriculture

An AI-assisted precision agriculture prototype that uses a YOLOv8 model to identify crop-health conditions from camera frames and exposes detection and monitoring information through a Flask application.

> **Project status:** Prototype. The repository contains trained model weights, webcam inference scripts and a Flask monitoring backend. Physical pesticide-pump control, autonomous flight and full Raspberry Pi/flight-controller integration are not implemented in the current code.

## Overview

Conventional pesticide spraying can expose farmers to chemicals and may apply pesticide across areas that do not need treatment. This project explores a camera-based approach: detect selected crop conditions with computer vision, then use the detection result as an input to a targeted-spraying workflow.

The project was developed for the **CHIP TO CROP – 24-Hour Agritech Hackathon**, organized by Build Club at Presidency University in collaboration with ICAR-IIHR.

The current repository focuses on the AI inference and monitoring prototype. The hardware and end-to-end spraying workflow are documented as the intended system design, not as fully working autonomous-drone functionality.

## How the Prototype Works

1. A webcam or camera provides image frames.
2. OpenCV reads the frames.
3. The YOLOv8n model (`AI_model/best.pt`) runs object detection.
4. The model returns detected class names, confidence scores and bounding boxes.
5. The Flask backend checks whether the configured target class, `Bell_Pepper_Bacterial_Spot`, is detected at the configured confidence threshold.
6. The backend exposes the annotated video stream and a spray-status flag through HTTP routes.

The standalone `testing/yolo_live_spray.py` script prints a spray message when the target class is detected. This is a **software simulation**; it does not switch on a physical pump or relay.

### Prototype Flow

```text
Camera / Webcam
      |
      v
OpenCV Frame Capture
      |
      v
YOLOv8n Inference
      |
      v
Class + Confidence + Bounding Box
      |
      v
Target-Class Check
      |
      +----------------------+
      |                      |
      v                      v
Flask Detection Status   Annotated Video
      |
      v
Spray Decision Flag
(simulated status only)
```

## Disease Classes in the Model

The model metadata lists the following 10 classes:

| # | Class |
|---:|---|
| 1 | Bell_Pepper_Bacterial_Spot |
| 2 | Black_rot |
| 3 | Esca |
| 4 | Grape_leaf_Blight |
| 5 | Healthy_Bell_Pepper |
| 6 | Healthy_Corn_Leaf |
| 7 | Healthy_Grape_Leaf |
| 8 | Healthy_Potato_Leaf |
| 9 | Potato_Early_Blight |
| 10 | Potato_Late_Blight |

The current Flask spray-status logic is configured specifically for `bell_pepper_bacterial_spot`. Although the model contains the other classes, the current spray decision code does not treat every detected class as a spray target.

## Model Information

| Property | Configuration |
|---|---|
| Model | YOLOv8n |
| Framework | Ultralytics / PyTorch |
| Task | Object detection |
| Input size in model notes | 256 × 256 RGB |
| Confidence threshold in Flask app | 0.7 |
| Output | Class, confidence score and bounding box |
| Model file | `AI_model/best.pt` |

The model weights and class list are included in this repository. The training dataset, annotation project and training notebook are not included here. No model accuracy or benchmark result is claimed in this README.

## Technology Stack

- **Language:** Python
- **Object detection:** YOLOv8, Ultralytics, PyTorch
- **Computer vision:** OpenCV
- **Numerical processing:** NumPy
- **Backend:** Flask
- **Frontend:** HTML, CSS and JavaScript
- **Deployment target described in the project:** Raspberry Pi
- **Dataset/annotation tool described in the project:** Roboflow
- **Development tools:** Google Colab, VS Code and Git

## Repository Structure

```text
AI_Precision_Spraying_Drone/
│
├── AI_model/
│   ├── best.pt
│   ├── disease_classes.txt
│   └── model_info.md
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   ├── ReadMe.md
│   └── templates/
│       └── index.html
│
├── docs/
│   ├── hardware_requirements.txt
│   ├── software_requirements.txt
│   └── workflow.md
│
├── images/
│   └── architecture.png
│
├── testing/
│   ├── webcam_test.py
│   ├── yolo_live.py
│   └── yolo_live_spray.py
│
├── Presentation/
│   └── Drone_Idea.pptx
│
└── README.md
```

## Getting Started

### Prerequisites

- Python installed on your system
- A webcam or camera accessible to OpenCV as camera device `0`
- Git
- A working environment capable of running the Ultralytics YOLO model

### 1. Clone the Repository

```bash
git clone https://github.com/Tejaswini-167/AI_Precision_Spraying_Drone.git
cd AI_Precision_Spraying_Drone
```

### 2. Set Up the Flask Application

The Flask application uses a relative path (`../AI_model/best.pt`) for the model. Run it from inside the `app` directory so that this path resolves correctly.

**Windows PowerShell:**

```powershell
cd app
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

**Linux / Raspberry Pi OS:**

```bash
cd app
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

When the server starts, open:

```text
http://127.0.0.1:5000
```

Make sure the camera is connected and available. The application currently opens camera device `0` through OpenCV.

### 3. Test the Webcam

From the repository root:

```bash
python testing/webcam_test.py
```

Press `q` to close the webcam window.

### 4. Run the Standalone YOLO Tests

The standalone scripts currently use `MODEL_PATH = "best.pt"`. The model in this repository is stored at `AI_model/best.pt`, so update the `MODEL_PATH` value in the script to `AI_model/best.pt` when running the commands from the repository root.

Run either test from the repository root:

```bash
python testing/yolo_live.py
```

```bash
python testing/yolo_live_spray.py
```

The second script prints a simulated spraying message when the configured target class is detected. It does not control physical spraying hardware.

## Flask Backend Routes

The Flask application defines these routes:

| Route | Purpose |
|---|---|
| `/` | Serves the monitoring dashboard page |
| `/video_feed` | Provides an annotated MJPEG video stream |
| `/spray_status` | Returns the current target-detection flag as JSON |
| `/plant_data` | Returns sample plant-health data |

Example response from `/spray_status`:

```json
{
  "spray": false
}
```

The `/plant_data` route currently returns hard-coded demonstration records. It is not connected to measured field data or to a live plant-health database.

## Hardware Considerations

The proposed hardware is documented in [docs/hardware_requirements.txt](docs/hardware_requirements.txt). It includes:

- Raspberry Pi 4 and Raspberry Pi Camera Module
- Drone frame, brushless motors, ESCs and propellers
- Flight controller, power distribution board and LiPo battery
- GPS module
- Relay module, spraying pump and liquid tank

These are the intended system components. The current repository does not contain the code required to control the flight controller, GPS, relay or physical spraying pump.

## Current Limitations

The repository is an implementation prototype and has some integration work remaining:

- The Flask backend has a video-feed route, but the current dashboard template still needs to be connected to that route.
- The dashboard contains placeholder controls; ARM, DISARM, TAKEOFF, LAND and manual movement buttons do not send commands to a drone.
- The spray flag is a software status derived from object detection. No GPIO or relay command activates a physical pump.
- The plant-health records and spray-amount display are demonstration data, not live measurements from the model.
- The standalone YOLO test scripts need their model path configured to point to `AI_model/best.pt`.
- The repository includes model weights but not the original dataset or model-training notebook.
- Raspberry Pi camera configuration and full hardware integration still need to be completed and tested.

## Future Improvements

- Connect the dashboard to the Flask MJPEG video-feed endpoint.
- Complete the dashboard's live detection and status updates.
- Integrate a relay and pump controller with appropriate hardware safeguards.
- Establish communication with a compatible flight controller.
- Add GPS-based navigation and field-level monitoring.
- Add data logging for detections, timestamps and spraying events.
- Validate detection performance on representative field images and report measured evaluation metrics.
- Test the integrated system in a controlled environment before any field deployment.

## Documentation

- [Project workflow](docs/workflow.md)
- [Hardware requirements](docs/hardware_requirements.txt)
- [Software requirements](docs/software_requirements.txt)
- [Model information](AI_model/model_info.md)
- [Project presentation](Presentation/Drone_Idea.pptx)

## Team and Hackathon

**CHIP TO CROP – 24-Hour Agritech Hackathon**

Organized by Build Club, Presidency University, in collaboration with ICAR-IIHR.

### Team Members

- P. Tejaswini
- Inchara K R
- Sahana Haragapure
- Bharath R K
- K. Sai Krishna
- Varadharajula Nishant

---

This project is an academic/hackathon prototype exploring AI-assisted precision agriculture. The current code should not be treated as a field-ready autonomous drone or pesticide application system.
```
