# Custom IoT System

This project is a custom IoT system that enables communication and control between an Android app, a PC, and an ESP32 device using WebSockets. The system allows remote control of devices (such as turning a PC on/off, launching TeamViewer or Jupyter Notebook) via a mobile app interface.

## Project Structure

- **Access_Point/**: Android app source code for controlling and monitoring devices.
- **Server_side/**: Node.js WebSocket server that manages device connections and message routing.
- **ESP_side/**: ESP32 firmware for connecting to the server and controlling hardware (relay, photoresistor).
- **pysocket/**: Python client for PC-side automation (launching applications via WebSocket commands).

## Components

### 1. Android App (`Access_Point`)
- Connects to the WebSocket server.
- Displays device connection status (Mobile, PC, ESP).
- Allows sending commands to ESP (e.g., turn PC on/off) and PC (e.g., launch TeamViewer/Jupyter Notebook).

### 2. WebSocket Server (`Server_side`)
- Handles WebSocket connections from all devices.
- Maintains device status and broadcasts updates.
- Routes commands between devices.

### 3. ESP32 Firmware (`ESP_side/WebSocketConnection`)
- Connects to the WebSocket server.
- Listens for commands to control relays and sensors.

### 4. PC Python Client (`pysocket`)
- Connects to the WebSocket server.
- Executes commands received from the server (e.g., launches TeamViewer or Jupyter Notebook).

## Getting Started

### Prerequisites

- Node.js (for the server)
- Android Studio (for the app)
- ESP32 board and Arduino IDE (for firmware)
- Python 3.9+ (for PC client)
- Required dependencies (see each component's respective files)

### Setup

#### 1. Start the WebSocket Server

```sh
cd Server_side
npm install
node server.js
```

#### 2. Flash ESP32

- Open `ESP_side/WebSocketConnection/WebSocketConnection.ino` in Arduino IDE.
- Set your WiFi credentials.
- Flash to your ESP32.

#### 3. Run the PC Python Client

```sh
cd pysocket
pip install websockets
python main.py
```

#### 4. Build and Run the Android App

- Open `Access_Point` in Android Studio.
- Build and install the app on your device.

## Usage

- Launch the server, ESP32, PC client, and Android app.
- Use the app to monitor device status and send commands.
- The PC client will execute commands like launching TeamViewer or Jupyter Notebook.
- The ESP32 will control relays based on received commands.

## Notes

- Update IP addresses in the code as per your network setup.
- Ensure all devices are on the same network for connectivity.

## License

This project is for educational purposes.