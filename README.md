# AI Animal Collision Detector

An AI-assisted wildlife collision prevention prototype that combines animal detection, vehicle-risk monitoring, roadside wildlife analysis, and driver-facing visualisation.

The project explores how computer vision and Advanced Driver Assistance Systems (ADAS) concepts can help drivers identify wildlife near roads and respond before a potential collision. It includes a desktop detection application and a separate interactive cockpit/map simulation.

> **Note:** This repository is a prototype and simulation. Its alerts and braking behaviour are not a certified vehicle safety system and must not be used to control a real vehicle.

## Key Features

### 1. AI-based animal detection
- Detects supported animal classes in webcam streams or uploaded video.
- Uses Ultralytics YOLO object detection.
- Displays detection results and confidence information.
- Provides configurable confidence and risk-zone settings.

### 2. Collision-risk monitoring
- Estimates an object's distance and monitors its position relative to a configurable danger zone.
- Simulates vehicle speed, stopping distance, and Autonomous Emergency Braking (AEB) behaviour.
- Supports visual and optional audio alerts.
- Offers controls for cruise speed, wet-road conditions, night/low-light enhancement, and automatic incident snapshots.

### 3. Detection history and evidence
- Records detection events in `detection_history.csv`.
- Stores alert snapshots in an `alert_snapshots/` directory.
- Includes a roadside analysis dataset in `road_analysis_proof_5spots.csv`.

### 4. 3D cockpit and map simulation
- Provides a browser-based 3D vehicle cockpit and a real map panel.
- Includes multiple vehicle viewing angles and camera-pole visualisations.
- Displays wildlife monitoring locations, risk indicators, and incident information.
- Simulates driver controls, warnings, and braking responses.

## Project Structure

```text
AI-Animal-Collision-Detector/
│
├── ai_animal_collision_detector.py   # Browser-based cockpit, map and simulation server
├── animal_detection.py               # Desktop AI animal detection and AEB application
├── cockpit_3d_map.py                  # Desktop cockpit and wildlife corridor simulation
│
├── detection_history.csv              # Detection event history
├── road_analysis_proof_5spots.csv     # Five-location roadside analysis data
│
├── yolo11n.pt                         # YOLO model weights
├── yolo26n.pt                         # Additional model weights
│
├── uploaded_videos.zip                # Sample video assets
└── README.md
```

Generated files and folders, such as `alert_snapshots/`, may appear after running the application.

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Object detection | Ultralytics YOLO |
| Image/video processing | OpenCV |
| Numerical operations | NumPy |
| Desktop interface | Tkinter |
| Image display | Pillow |
| Browser-based 3D visualisation | Three.js |
| Interactive map | Leaflet |
| Front-end | HTML, CSS, JavaScript |
| Local web server | Python standard library (`http.server`) |
| Event records | CSV |

The browser cockpit loads Three.js and Leaflet from public CDNs, so an internet connection is required for those external assets and map tiles.

## Getting Started

### Prerequisites

- Python 3.9 or later recommended.
- A webcam for live camera detection, or a video file for offline testing.
- Internet access for the browser-based 3D/map interface.
- A machine capable of running the selected YOLO model. A compatible GPU is optional; CPU inference may be slower.

### 1. Clone the repository

```bash
git clone https://github.com/mahatvakm/AI-Animal-Collision-Detector.git
cd AI-Animal-Collision-Detector
```

### 2. Create a virtual environment

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

For the AI detection application:

```bash
python -m pip install --upgrade pip
pip install ultralytics opencv-python numpy Pillow
```

Tkinter is included with many standard Python installations. On some Linux distributions, it may need to be installed separately through the operating system's package manager.

The browser cockpit uses Python's standard library for its local server and does not require the computer-vision packages.

## Running the Applications

The repository contains separate application entry points. Run the one that matches the experience you want.

### Option A: AI animal detection application

```bash
python animal_detection.py
```

The desktop interface starts with the webcam as its video source. Use **Upload Video** to select a recorded clip, or **Live Webcam** to return to camera input.

Available controls include:
- Pause/resume video processing.
- Adjust cruising speed and AI confidence threshold.
- Configure the risk-zone dimensions.
- Enable or disable AEB and audio alerts.
- Toggle low-light enhancement and automatic snapshots.
- Review detection and intervention events.

### Option B: Browser-based 3D cockpit and real map

```bash
python ai_animal_collision_detector.py
```

The script starts a local HTTP server on port `8765` and opens the interface in a browser.

If it does not open automatically, visit:

```text
http://localhost:8765
```

Make sure port `8765` is available before starting the application.

### Option C: Desktop cockpit and wildlife corridor simulation

```bash
python cockpit_3d_map.py
```

This launches the Tkinter-based cockpit and corridor simulation. It visualises the vehicle's progress, wildlife risk locations, and configurable warning behaviour.

## How It Works

At a high level, the prototype follows this workflow:

1. **Input:** A webcam feed or uploaded video is supplied to the animal-detection application.
2. **Detection:** The YOLO model processes video frames and identifies supported animal classes.
3. **Risk assessment:** Detection position and configured risk-zone parameters are used to evaluate potential proximity to the vehicle's path.
4. **Driver warning:** The interface communicates the current risk state through visual indicators and optional audio alerts.
5. **AEB simulation:** When enabled, the application simulates braking or vehicle intervention according to its configured logic.
6. **Logging:** Detection and intervention information is recorded for later review.
7. **Spatial visualisation:** The cockpit/map modules display a simulated vehicle, wildlife monitoring points, and corridor risk information.

## Data and Configuration

- `detection_history.csv` stores event records, including timestamp, source, animal, estimated distance, vehicle speed, and action taken.
- `road_analysis_proof_5spots.csv` contains roadside analysis information for five monitoring locations.
- Model weights are loaded from the repository directory when available. The desktop detector checks for `yolo11n.pt` and then `yolov8n.pt`; if neither is present, Ultralytics is asked to load `yolo11n.pt`.
- Detection thresholds, vehicle speed, risk-zone dimensions, and alert settings can be adjusted through the desktop interface.

The five-location corridor information is a demonstration dataset. Its values should not be interpreted as independently verified live wildlife or road-safety data.

## Troubleshooting

**The webcam does not start**
- Check that the camera is connected and available.
- Close other applications that may be using it.
- Check camera permissions in your operating system.

**The YOLO model cannot be loaded**
- Confirm that the required `.pt` model file is present in the project directory.
- Check that the Ultralytics package installed successfully.
- Ensure the model file is valid and compatible with your installed package.

**The browser cockpit does not load**
- Confirm that the Python server started successfully.
- Open `http://localhost:8765` manually.
- Check whether another process is using port `8765`.
- Ensure your browser can access the external CDN assets and map tiles.

**Processing is slow**
- Reduce video resolution or use shorter clips.
- Close other resource-intensive applications.
- Use a supported GPU configuration if available.

## Limitations and Safety

- This is a research/demo prototype, not a production ADAS implementation.
- Distance and collision-risk estimates depend on the application's assumptions and camera geometry; they are not equivalent to calibrated automotive sensing.
- The cockpit and braking interfaces simulate vehicle behaviour. They do not communicate with or actuate a real vehicle.
- Detection performance depends on lighting, camera placement, video quality, animal size, occlusion, and model training data.
- The map and five-location corridor scenario are illustrative and should be validated against reliable field data before any operational use.

## Future Enhancements

- Integrate calibrated depth estimation or dedicated ranging sensors for more reliable distance measurement.
- Improve detection using a wildlife-specific dataset and model evaluation.
- Add multi-camera tracking and temporal risk prediction.
- Connect roadside units and vehicles through a V2X communication layer.
- Add geofenced warning zones using validated location data.
- Evaluate detection latency, precision, recall, and false-alarm rates in real-world conditions.
- Develop a hardware-in-the-loop test environment before considering any vehicle integration.

## Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Submit a pull request describing the change.

## License

No license file is currently identified in the repository. Unless the project owner adds a license, reuse and redistribution permissions are not explicitly granted. Add a suitable `LICENSE` file before publishing the project for reuse.

## Acknowledgements

- [Ultralytics](https://github.com/ultralytics/ultralytics) for YOLO.
- [OpenCV](https://opencv.org/) for computer-vision utilities.
- [Three.js](https://threejs.org/) for 3D visualisation.
- [Leaflet](https://leafletjs.com/) for interactive maps.
