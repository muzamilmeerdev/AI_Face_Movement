# AI Exam Proctoring System

A Python-based desktop application for real-time webcam face tracking, head-pose estimation, movement monitoring, gadget detection and audio alerts.

This application is an observation aid. Looking in a particular direction does **not** prove cheating. All alerts should be reviewed in context.

## Features

- Real-time face tracking
- Head movement and head-pose estimation
- Face position monitoring
- Phone and gadget detection
- Live camera dashboard
- Audio and voice alerts
- Movement snapshots
- Local processing and privacy-focused design

## System Requirements

Before installation, make sure you have:

- Windows 10/11 (64-bit)
- Python 3.10–3.12
- Git
- Webcam
- Internet connection for initial model download
- Working microphone/camera permissions are not required for basic camera detection; a webcam is required.

**Recommended:** Python 3.10.11

Python 3.14 is not currently supported with the pinned MediaPipe dependency.

## Technologies & Dependencies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Camera access and image processing |
| MediaPipe | Face and hand tracking |
| NumPy | Numerical operations |
| Tkinter | Desktop graphical interface |
| Windows Speech | Voice announcements |

All Python dependencies are listed in `requirements.txt`.

## Installation

### Step 1: Clone Repository

```bash
git clone https://github.com/muzamilmeerdev/AI_Face_Movement.git
```

### Step 2: Open Project Folder

```bash
cd AI_Face_Movement
```

### Step 3: Create Virtual Environment

```bash
py -3.10 -m venv .venv
```

### Step 4: Activate Virtual Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 5: Upgrade pip

```bash
python -m pip install --upgrade pip
```

### Step 6: Install Dependencies

```bash
pip install -r requirements.txt
```

## Run Application

Start the application:

```bash
python main.py
```

Keep your face steady during the initial camera calibration.

## Application Behavior

- The camera calibrates face position and head pose using its first 30 frames.
- Default head-turn thresholds are 10 degrees yaw and 8 degrees pitch.
- Movement is recorded after remaining stable for 0.4 seconds.
- Face shifts are detected relative to the face-box dimensions.
- Sound controls allow alerts to be muted or restored.
- Camera processing runs on a background thread.
- The first camera start downloads the local MediaPipe object-detection model.

## Privacy & Security

- Frames are processed locally.
- Video is not uploaded to a server.
- The application does not record video.
- Movement snapshots are stored locally in `captures/`.
- Movement history remains in memory until the application closes.

## Project Structure

```text
AI_Face_Movement/
│
├── tests/
│
├── main.py
├── dashboard.py
├── camera.py
├── face_detector.py
├── gadget_detector.py
├── head_pose.py
├── alert_system.py
├── sound_alerts.py
├── snapshot_store.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Troubleshooting

**MediaPipe installation error**

Make sure you are using Python 3.10–3.12.

Check your Python version:

```bash
python --version
```

**Camera not working**

- Check camera permissions.
- Close other applications using the webcam.
- Ensure a webcam is connected.

**Tkinter not available**

Install or repair Python with Tcl/Tk and IDLE enabled.

**Missing dependencies**

Run:

```bash
pip install -r requirements.txt
```

## Disclaimer

This project is developed for educational and experimental purposes.

Head direction, face movement and gadget detections are not proof of cheating or misconduct. False detections can occur due to lighting, camera positioning, accessibility needs and technical limitations.

## Developer

**Muzamil Ahmad Mir**

GitHub: [@muzamilmeerdev](https://github.com/muzamilmeerdev)

Project Repository: [AI_Face_Movement](https://github.com/muzamilmeerdev/AI_Face_Movement)