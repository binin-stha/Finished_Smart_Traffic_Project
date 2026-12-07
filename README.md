# Smart Signal — Adaptive Traffic Intersection System

Smart Signal is an interactive traffic operations dashboard for detecting, tracking, and prioritizing vehicles and pedestrians across a four-way intersection. It combines aerial object detection, configurable road-region annotations, live or recorded video feeds, and a rule-based adaptive signal controller.

Built with **Python, Streamlit, OpenCV, Ultralytics YOLO, and PyTorch**, the application provides:

- Live object detection and tracking for north, south, east, and west approaches
- Lane, zebra-crossing, stop-line, and count-line annotation tools
- Still-image, video-file, and webcam/camera input
- Adaptive green, yellow, all-red, and minimum-green transitions
- Manual, night, and power-outage signal modes
- Exportable and importable intersection layout configurations
- Traffic and pedestrian telemetry in a control-room-style interface

## Features

### Intersection setup

Configure each direction independently from the **Setup** view:

- Upload an image or video for each approach
- Select and disable active directions
- Rotate a feed in 90-degree increments
- Draw lanes, zebra crossings, stop lines, and count lines
- Use model-assisted lane suggestions
- Edit or remove existing shape vertices
- Export a JSON layout and re-import it for compatible footage

### Detection and tracking

The detection pipeline supports vehicles and pedestrians:

- Vehicle classes include cars, motorcycles, buses, trucks, and bicycles
- Pedestrians are tracked separately for crossing detection
- BoT-SORT tracking maintains persistent object identities
- Detection confidence and inference resolution are adjustable
- Four included `.pt` model configurations provide different speed and precision profiles

### Adaptive signal control

The rule-based decision engine evaluates demand from all active approaches. Signal changes can be triggered by:

- The longest waiting direction
- Maximum green-time rotation
- Low-traffic fast tracking
- The direction with the lowest vehicle demand
- A pedestrian crossing hold

Safety timing includes a 15-second minimum green, a 3-second yellow phase, and a 3-second all-red clearance phase. The interface also provides a 90-second starvation guard and congestion alerts.

## Project Structure

```text
Finished_Smart_Traffic_Project/
├── README.md
└── smart_signal/
    ├── app.py                 # Streamlit entry point
    ├── requirements.txt       # Python dependencies
    ├── AUTA_*.pt              # Detection model weights
    ├── config/                # Directions and project constants
    ├── engine/                # Rule-based adaptive signal decisions
    ├── geometry/              # Lane filtering and shape assignment
    ├── models/                # YOLO loading and object tracking
    ├── state/                 # Streamlit session state
    ├── theme/                 # Interface styling and tokens
    ├── tracking/              # Pedestrian waiting logic
    ├── ui/                    # Setup and control-room components
    ├── video/                 # Image, video, and camera sources
    └── visualization/         # Detection annotations
```

## Requirements

- Python 3.10 or newer
- A working webcam or local video/image files
- Enough memory and compute for YOLO inference
- A modern browser

GPU acceleration is optional. PyTorch and Ultralytics will use an available compatible GPU where configured.

## Installation

Clone the repository:

```bash
git clone https://github.com/binin-stha/Finished_Smart_Traffic_Project.git
cd Finished_Smart_Traffic_Project
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate it with:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r smart_signal/requirements.txt
```

## Running the Application

From the repository root:

```bash
cd smart_signal
streamlit run app.py
```

Streamlit will open the dashboard in your browser, typically at `http://localhost:8501`.

## Using Smart Signal

1. Open the **Setup** view.
2. Enable or disable the north, south, east, and west approaches.
3. Upload a still image or video for each active approach.
4. Select a direction and open its annotation panel.
5. Draw the required lane polygons, zebra crossing, stop line, and count line.
6. If useful, use **Auto-Draft Lanes** to generate an initial lane suggestion.
7. Export the layout JSON so it can be reused.
8. Switch to **Control Room**.
9. Select the origin mode:
   - **Image** for a repeated still frame
   - **Video** for uploaded video files
   - **Live** for camera indices
10. Choose a detection model and inference resolution.
11. Select **Auto**, **Night**, **Power Outage**, or **Manual** signal mode.
12. Start the system with **Initiate**.

For live cameras, enter the camera index for each active direction in the control rail. Typical webcams use index `0`; additional cameras may use `1`, `2`, and so on.

## Layout Import and Export

The setup view exports shapes for all four directions to `auta_intersection_layout.json`.

The JSON stores the annotated:

- Lane polygons
- Zebra-crossing polygons
- Stop lines
- Count lines
- Cardinal direction, routing, and focus metadata

Import this file before running footage with the same camera position and image dimensions.
