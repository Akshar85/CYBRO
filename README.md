# CYBRO - Gesture-Controlled Rover System

A web-based application for controlling a Raspberry Pi-powered rover using gesture recognition. This system combines computer vision, real-time video streaming, and WebSocket communication to enable intuitive hand gesture control of a multi-motor rover platform.

## 📋 Project Overview

CYBRO is an integrated system that uses **MediaPipe** for hand gesture detection and sends commands to a **Raspberry Pi-based rover** via WebSocket connections. The system features a modern web interface for monitoring, manual control, and gesture-based autonomous operation.

### Key Features
- **Real-time Gesture Recognition**: Detects 14+ different hand gestures for rover control
- **Live Video Streaming**: Direct video feed from the rover's camera
- **Dual Control Modes**: Manual keyboard control + gesture-based control
- **Raspberry Pi Integration**: Direct communication with Raspberry Pi for motor control
- **Motor Control**: PWM-based speed adjustment and multi-directional movement
- **Web Interface**: Modern, responsive UI with multiple operational modes
- **Cross-Platform**: CORS-enabled backend for cross-origin requests

---

## 🏗️ Project Structure

```
CYBRO/
├── main.py                      # Flask web server & gesture recognition engine
├── cybrobackend.py              # Alternative backend with enhanced features
├── integrated_rover.py          # Raspberry Pi motor control interface
│
├── templates/                   # HTML templates
│   ├── index.html              # Main landing page
│   ├── gesture.html            # Gesture control interface
│   ├── gesture_main.html       # Alternative gesture interface
│   ├── manual.html             # Manual rover control
│   ├── 3dindex.html            # 3D visualization interface
│   ├── about.html              # About page
│   ├── services.html           # Services page
│   ├── contact.html            # Contact page
│   └── text_js.txt             # JavaScript configuration
│
├── static/                      # Static assets
│   ├── style.css               # Main stylesheet
│   ├── keyDetection.css        # Keyboard control styling
│   ├── script.js               # Main JavaScript logic
│   ├── keyDetection.js         # Keyboard event handling
│   ├── 3dindexscript.js        # 3D visualization script
│   └── README.md               # Documentation

└── test.txt                     # Test data/configuration
```

---

## 🎮 Supported Gestures

The system recognizes the following hand gestures for rover control:

| Gesture | Finger State | Action |
|---------|-------------|--------|
| Open Palm (All Down) | (0,0,0,0,0) | **Forward** |
| Index + Middle Up | (0,1,1,0,0) | **Backward** |
| Index + Middle + Ring Up | (0,1,1,1,0) | **Tank Left** |
| Index + Middle + Ring + Pinky Up | (0,1,1,1,1) | **Tank Right** |
| All Fingers Up | (1,1,1,1,1) | **Stop** |
| Thumb + Pinky Up | (1,0,0,0,1) | **Crab Right** |
| Index + Pinky Up | (0,1,0,0,1) | **Rotate Clockwise** |
| Index + Middle + Pinky Up | (0,1,1,0,1) | **Rotate Counter-Clockwise** |
| Index + Ring Up | (0,1,0,1,0) | **Forward Left** |
| Index + Ring + Pinky Up | (0,1,0,1,1) | **Forward Right** |
| Index + Middle Up | (0,1,1,0,0) | **Backward Left** |
| Index + Middle + Pinky Up | (0,1,1,0,1) | **Backward Right** |
| Thumb + Index + Middle Up | (1,1,0,0,0) | **Soft Left** |
| Thumb + Index + Middle + Ring Up | (1,1,1,0,0) | **Soft Right** |

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.7+
- Raspberry Pi 4 (or compatible) running Raspbian
- Webcam/Camera module (for gesture recognition)
- GPIO-controlled motors and motor drivers on Raspberry Pi

### Required Python Packages

```bash
pip install flask
pip install flask-cors
pip install opencv-python
pip install mediapipe
pip install adafruit-pca9685
pip install RPi.GPIO
```

### Raspberry Pi Setup

1. **Enable I2C and GPIO**:
   ```bash
   sudo raspi-config
   # Enable I2C, SPI, and GPIO interfaces
   ```

2. **Install dependencies**:
   ```bash
   sudo apt-get update
   sudo apt-get install python3-pip
   pip3 install RPi.GPIO adafruit-pca9685 websockets asyncio
   ```

3. **Hardware Connections**:
   - **Motors**: Connect to GPIO pins as specified in `integrated_rover.py`
     - IN1=17, IN2=27, IN3=22, IN4=23 (Direction control)
     - ENA=18, ENB=24 (PWM speed control)

---

## 📡 API Endpoints

### Web Interface Routes
- `GET /` - Main homepage
- `GET /about.html` - About page
- `GET /services.html` - Services page
- `GET /contact.html` - Contact page
- `GET /manual.html` - Manual control interface
- `GET /gesture.html` - Gesture control interface
- `GET /video_feed` - Live video stream (MJPEG)

### Rover Control APIs
- `POST /api/rpi/status` - Get Raspberry Pi connection status
- `POST /api/rpi/check-connection` - Test Raspberry Pi connectivity
- `POST /api/execute-script` - Execute a script on Raspberry Pi
- `POST /api/rover/command` - Send rover movement command
- `POST /key-pressed` - Handle keyboard input for rover control

---

## 🔧 Core Components

### main.py - Web Server & Gesture Recognition
- Flask application serving the web interface
- Real-time hand gesture detection using MediaPipe
- Video stream generation with gesture overlay
- Keyboard input handling for manual control
- WebSocket client for communication with Raspberry Pi

**Key Functions**:
- `check_rpi_connection()` - Tests connectivity to Raspberry Pi
- `execute_script()` - Executes commands on Raspberry Pi
- `recognize_gesture()` - Detects hand gestures from video frames
- `generate_frames()` - Processes video and applies gesture detection

**Configuration**:
```python
WS_URI = "ws://172.20.10.195:8765"  # WebSocket server
RPI_HOST = '172.20.10.195'          # Raspberry Pi IP
RPI_PORT = 22                        # SSH port for connection check
```

### cybrobackend.py - Alternative Backend
- Similar to `main.py` with additional API endpoints
- Enhanced Raspberry Pi integration
- Script execution capabilities
- Rover command routing

### integrated_rover.py - Motor Control (Raspberry Pi)
- Direct GPIO control for motor direction and speed
- PWM-based speed regulation
- 8-direction movement support
- Motor initialization and safety shutdown

**Motor Functions**:
- `move_forward()` / `move_backward()` - Linear movement
- `left_forward_right_backward()` / `left_backward_right_forward()` - Rotation
- `stop_motors()` - Emergency stop
- `update_motor_speed()` - Dynamic speed adjustment

**Default Motor Speed**: 70% PWM duty cycle

---

## 🎯 Usage

### Starting the Server

**Option 1 - Using main.py**:
```bash
python main.py
```

**Option 2 - Using cybrobackend.py**:
```bash
python cybrobackend.py
```

The server will start at `http://localhost:5000`

### Controlling the Rover

#### Gesture Control
1. Navigate to `http://localhost:5000/gesture.html`
2. Position your hand in front of the webcam
3. Perform gestures to control the rover
4. System requires 2 consecutive valid gestures (0.5s apart) to execute command

#### Manual Control
1. Navigate to `http://localhost:5000/manual.html`
2. Use keyboard:
   - **W** - Forward
   - **S** - Backward
   - **A** - Left
   - **D** - Right
   - **SPACEBAR** - Stop

#### Video Monitoring
- Access live camera feed at `/video_feed`
- Frame rate: Controlled by OpenCV capture
- Format: MJPEG (Motion JPEG) streaming

---

## ⚙️ Configuration

### Raspberry Pi Connection
Edit the IP address in `main.py` or `cybrobackend.py`:
```python
RPI_HOST = '172.20.10.195'  # Change to your Pi's IP
WS_URI = "ws://172.20.10.195:8765"
```

### Gesture Detection Sensitivity
In `main.py` or `cybrobackend.py`:
```python
hands = mp_hands.Hands(
    max_num_hands=2,              # Max hands to detect
    min_detection_confidence=0.7  # Increase for stricter detection
)
```

### Motor Speed
In `integrated_rover.py`:
```python
motor_speed = 70  # Percentage (0-100)
```

---

## 🔐 Security Considerations

- **CORS Enabled**: All origins allowed (adjust as needed for production)
- **No Authentication**: Implement authentication for production
- **Local Network Only**: Designed for local LAN use
- **WebSocket**: Unencrypted connections (use WSS for production)

---

## 🐛 Troubleshooting

### Raspberry Pi Connection Failed
- Verify Pi is on the same network
- Check IP address configuration
- Test with `ping <RPI_IP>`
- Ensure SSH service is running on Pi

### No Hand Detection
- Ensure adequate lighting
- Check camera calibration
- Increase `min_detection_confidence` for cleaner detection
- Verify camera is not blocked

### Motor Not Moving
- Check GPIO pin connections
- Verify motor power supply
- Test GPIO with simple script
- Check PWM frequency (set to 1000Hz)

### Video Feed Lagging
- Reduce video resolution in OpenCV
- Increase frame skip rate
- Close other applications
- Check network bandwidth

---

## 📊 Technical Specifications

| Component | Specification |
|-----------|----------------|
| **Backend** | Flask (Python) |
| **CV Library** | OpenCV, MediaPipe |
| **Communication** | WebSocket, HTTP |
| **Motor Control** | PWM via GPIO (Raspberry Pi) |
| **Video Codec** | MJPEG |
| **Gesture FPS** | ~30 FPS |
| **Motor Speed** | 0-100% PWM |
| **Max Hands Detected** | 2 |
| **Network** | Local LAN (192.168.x.x, 172.x.x.x) |

---

## 📝 License

Not specified - Modify as needed for your project

---

## 👥 Contributors

Project developed for robotics/IoT applications

---

## 📧 Contact & Support

For issues, questions, or improvements, refer to the contact page at `/contact.html`

---

## 🔮 Future Enhancements

- [ ] Web-based 3D rover visualization
- [ ] Advanced gesture training/customization
- [ ] Performance metrics dashboard
- [ ] Multi-rover network support
- [ ] Cloud-based remote control
- [ ] ML model optimization for gesture recognition
- [ ] Mobile app integration
- [ ] Recording and playback capabilities

---

**Last Updated**: April 15, 2026
