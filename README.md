# 🌾 Agri-Brain: AI-Orchestrated Rural Grid (A-ORG)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Platform: Arduino UNO Q](https://img.shields.io/badge/Platform-Arduino%20UNO%20Q-00979D?style=for-the-badge&logo=arduino)](https://store.arduino.cc/)
[![Hardware: Snapdragon NPU](https://img.shields.io/badge/Hardware-Snapdragon%20X%20NPU-D4101D?style=for-the-badge&logo=qualcomm)](https://www.qualcomm.com/products/mobile/snapdragon/snapdragon-x-series)
[![Protocol: MQTT](https://img.shields.io/badge/Protocol-Local%20MQTT-purple?style=for-the-badge)](https://mqtt.org/)

---

# Application Description

**Agri-Brain: AI-Orchestrated Rural Grid (A-ORG)** is a next-generation, local-first Edge AI ecosystem engineered specifically for precision farming in remote and off-grid rural regions. Designed to bridge the digital divide in Indian agriculture, the system provides zero-cloud dependency for core farming operations. It addresses three critical challenges faced by rural farmers: the "Kilometer Gap" (walking miles to manually control valves), motor dry-run burnout (resulting in expensive pump repairs due to sudden water source dry-outs), and unstable or non-existent cloud connectivity. By running all intelligence locally, A-ORG guarantees real-time valve control and millisecond-level motor protection without sending a single byte to the public internet.

The core innovation of A-ORG lies in its **Multi-Device Orchestration**, which harmonizes an AI PC, a Linux-capable edge gateway, and a mobile device to run complex offline operations:

*   **Arduino UNO Q (Edge Gateway)**: Positioned directly in the field, this Linux-capable edge gateway manages a 10-grid remote irrigation matrix. It actively drives solenoid valves and aggregates soil and environment telemetry. Additionally, it runs localized acoustic frequency processing; by sampling motor sounds, it performs real-time acoustic motor protection to immediately shutdown the pump if friction anomalies, cavitation, or dry-running frequencies are detected.
*   **Mobile Phone**: Acts as the natural language control terminal. The farmer speaks commands (e.g., in local languages like Kannada, Hindi, or Telugu) into the mobile app. The mobile device captures the audio and sends the voice commands locally over MQTT to the central AI PC for transcription and action dispatching, eliminating the need for complex, screen-heavy UIs.
*   **Snapdragon X Series NPU (AI PC)**: The central offline hub of the local network. Equipped with the powerful Snapdragon Hexagon NPU, it runs localized AI models compiled via ONNX Runtime (using Qualcomm QNN/QDSPET execution providers). It executes:
    1.  *Speech-to-Text (STT)*: Transcribes voice commands from the mobile app to update a local SQL-based voice ledger and output actionable MQTT control commands.
    2.  *Rain & Telemetry Forecasting*: Analyzes humidity, temperature, and pressure telemetry from the 10-grid network to predict rain.
    3.  *NPK Recommendations*: Processes soil test data locally using an optimized small language model (SLM) to recommend precise fertilizer application rates.

### 🏗️ Orchestration & Network Topology

```mermaid
graph TD
    subgraph FIELD ["🌾 The Field (Physical Grid Nodes)"]
        UNO[Arduino UNO Q Gateway]
        GRID1[Grid Zone 1 Sensors]
        GRID10[Grid Zone 10 Sensors]
        SOL1[Solenoid Valve 1]
        SOL10[Solenoid Valve 10]
        MIC[Acoustic Mic Sensor]
        PUMP[Main Pump Relay]
        
        GRID1 -->|Analog/Digital| UNO
        GRID10 -->|Analog/Digital| UNO
        MIC -->|Acoustic Stream| UNO
        UNO -->|Drive Relay| PUMP
        UNO -->|Control| SOL1
        UNO -->|Control| SOL10
    end

    subgraph NETWORK ["🌐 Local Network (Offline Router)"]
        MQTT[Mosquitto MQTT Broker]
    end

    subgraph BRAIN ["💻 Central AI Hub (Copilot+ PC)"]
        NPU[Snapdragon X Series NPU]
        ONNX[ONNX Runtime / QNN EP]
        GATEWAY[Python Core Service]
        DB[(SQLite Voice Ledger)]
        
        GATEWAY -->|Query Local NPU| ONNX
        GATEWAY -->|Log Events| DB
    end

    subgraph CONTROL ["📱 Mobile Terminal"]
        MOB[Mobile App UI]
        VOICE[Audio Voice Recorder]
        MOB -->|Record Audio| VOICE
    end

    UNO <-->|Local Telemetry & Safe Shutoff| MQTT
    MOB <-->|Voice Stream & Manual Override| MQTT
    MQTT <-->|Telemetry, Audio & Command Dispatch| GATEWAY
```

---

# Developer Names and Emails

*   Shravana H S (shravana.hs@[insert_email_here])
*   [Teammate 2 Name] ([Teammate 2 Email])
*   [Teammate 3 Name] ([Teammate 3 Email])
*   [Teammate 4 Name] ([Teammate 4 Email])
*   [Teammate 5 Name] ([Teammate 5 Email])

---

# Setup Instructions (From Scratch)

This section details how to set up the entire ecosystem on a Windows-based Copilot+ PC powered by Snapdragon X Series, prepare the Arduino UNO Q environment, and configure the local network.

### 📋 Prerequisites

Ensure you have the following installed on your Snapdragon AI PC and developement system:
1.  **Python 3.10+** (Ensure it is added to your Windows Environment variables).
2.  **ONNX Runtime** with Qualcomm QNN Execution Provider (EP) compatibility.
3.  **Mosquitto MQTT Broker** (Download and install from [mosquitto.org](https://mosquitto.org/download/)).
4.  **Arduino IDE 2.x** or **Arduino CLI** (For flashing the Arduino UNO Q).
5.  **Git** (For cloning the repository).

---

### 📂 Step 1: Clone the Repository

Open Command Prompt or PowerShell on your Snapdragon AI PC and execute:

```bash
git clone https://github.com/ShravanaHS/Agri-Brain-AI-Orchestrated-Rural-Grid-A-ORG-.git
cd Agri-Brain-AI-Orchestrated-Rural-Grid-A-ORG-
```

---

### 🐍 Step 2: Set Up Python Virtual Environment & Install Dependencies

Create a local isolated Python environment on the Snapdragon AI PC to manage ONNX inference and MQTT scripts.

```bash
# Create the virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows PowerShell:
.\venv\Scripts\Activate.ps1
# On Windows Command Prompt:
.\venv\Scripts\activate.bat

# Upgrade pip
python -m pip install --upgrade pip

# Install project dependencies
pip install -r requirements.txt
```

> [!NOTE]
> The `requirements.txt` file installs core packages including `onnxruntime`, `paho-mqtt`, `numpy`, `librosa` (for acoustic analysis), and `opencv-python` (if using optional IP Webcam feeds).
> Ensure you install the **ONNX Runtime (with QNN/Hexagon backend)** to utilize the Snapdragon X Series NPU.

---

### 🔌 Step 3: Flash the Arduino UNO Q Gateway

The Arduino UNO Q functions as the physical gateway to control the 10-grid array and run the acoustic safety diagnostics.

1.  Connect the **Arduino UNO Q** to your laptop using a USB-C cable.
2.  Open the Arduino IDE.
3.  Go to **Tools > Board > Boards Manager...**, search for `Arduino UNO Q`, and install the official board library.
4.  Open the firmware code file: [main.cpp](file:///c:/Users/shravana%20HS/Desktop/qualcomm/firmware/src/main.cpp) (or `firmware.ino` located in the `firmware/` folder).
5.  Configure your local offline WiFi credentials and the local MQTT broker IP Address in the configuration section:
    ```cpp
    const char* ssid = "YOUR_OFFLINE_ROUTER_SSID";
    const char* password = "YOUR_OFFLINE_ROUTER_PASSWORD";
    const char* mqtt_server = "192.168.1.100"; // Replace with your Snapdragon PC's Local IP
    ```
6.  Select the appropriate COM port under **Tools > Port**.
7.  Click **Upload** to compile and flash the firmware.

---

# Run and Usage Instructions

Follow these instructions in order to start up and operate the offline A-ORG system.

### 🌐 Step 1: Start the Local MQTT Broker

A-ORG relies on a local broker to distribute messages. Open a terminal on your Snapdragon PC and start Mosquitto:

```powershell
# Navigate to the Mosquitto installation directory (usually C:\Program Files\mosquitto)
cd "C:\Program Files\mosquitto"

# Start the Mosquitto broker using default local configurations
.\mosquitto.exe -v
```
*The `-v` flag enables verbose logging so you can see connections from the PC, Mobile, and Arduino in real-time.*

---

### 📟 Step 2: Boot the Arduino UNO Q Node

1.  Disconnect the Arduino UNO Q from your PC and power it using an external 9V/12V DC power source, or leave it powered over USB.
2.  Once powered, the Arduino UNO Q will:
    *   Boot up its local Linux/microcontroller subsystem.
    *   Connect to the local offline WiFi Router.
    *   Establish a persistent client socket connection to the Mosquitto broker running on your Snapdragon PC.
    *   Start subscribing to `agribrain/control/#` and publishing telemetry to `agribrain/telemetry/#`.

---

### 🧠 Step 3: Run the Main Execution Script on the Snapdragon AI PC

With the broker running and the Arduino connected, start the central Python coordinator to handle local NPU inference:

```bash
# Ensure your virtual environment is active
# Run the local gateway orchestration engine
python gateway/verify_mqtt.py
```

This Python service runs a continuous loop that:
*   Subscribes to telemetry coming from the Arduino.
*   Intercepts voice audio payloads arriving on `agribrain/voice_input`.
*   Passes audio to the local Speech-to-Text ONNX model, executing inference on the **Snapdragon X Series NPU** using the QNN Execution Provider.
*   Parses commands and publishes toggle instructions to `agribrain/control/grid/N` to open or close the specific solenoid valve.
*   Periodically feeds humidity and temperature profiles into the local ONNX rain-forecasting model to decide if upcoming scheduled irrigation should be postponed.

---

### 📱 Step 4: Interface via Mobile Application & IP Webcam

1.  **Mobile Interface**: Connect your mobile phone to the same offline WiFi network. Open the A-ORG mobile application. Configure the app settings to point to the Snapdragon PC's Local IP address.
2.  **Voice Dispatch**: Hold the microphone icon inside the mobile app to record a voice instruction (e.g. *"Irrigate Grid 5 for ten minutes"*). The app compresses the audio and publishes it directly to the local topic `agribrain/voice_input`.
3.  **IP Webcam Integration**: Place an Android mobile device running an IP Webcam app over the main pump assembly or the visual crop container. The python script on the AI PC will capture the local HTTP MJPEG stream, running low-latency OpenCV evaluations to visually check pump status and crop health indicators.

---

# Tests and Verification (Optional but highly recommended)

Judges can verify the local setup and NPU model execution using these verification commands.

### 🧪 1. Local NPU Model Execution Test
Verify that the ONNX Runtime is correctly targeting the Snapdragon NPU (QNN/Hexagon EP) by running our mock diagnostic test:

```bash
python scripts/test_npu_inference.py
```
*This script runs a single dry-run inference on the Rain Forecasting ONNX model and prints the execution provider. Look for `QNNExecutionProvider` or `CPUExecutionProvider` (fallback verification) in the stdout log.*

---

### 📡 2. Mock MQTT Telemetry Publish Test
Verify that the Snapdragon AI PC receives, parses, and logs telemetry correctly. In a separate terminal window, execute a mock telemetry publish using Mosquitto CLI:

```bash
# Publish mock telemetry for Grid 3 simulating low humidity (32%)
mosquitto_pub -h localhost -t "agribrain/telemetry/region/3" -m "{\"region\":3,\"humidity\":32.0,\"temp\":31.5,\"valve\":false}"
```

**Expected Gateway Terminal Output:**
```text
[MQTT TELEMETRY] Received payload on topic: agribrain/telemetry/region/3
[GATEWAY] Parsed: Region 3 | Humidity: 32.0% | Temp: 31.5C | Valve: Closed
[NPU DECISION ENGINE] Humidity 32.0% is below threshold (50.0%). Rain prediction run.
[NPU ONNX PREDICT] Rain Probability: 12% (No rain expected).
[DECISION] Queueing local command: OPEN Grid 3 Valve.
[MQTT PUBLISH] Sent command 'ON' to agribrain/control/grid/3
[DATABASE] Telemetry logged to local farm_ledger.db
```

---

### 🔊 3. Acoustic Motor Protection Mock Verification
To simulate an anomaly shutoff:
```bash
# Publish a mock acoustic frequency profile representing motor cavitation (high frequency spike)
mosquitto_pub -h localhost -t "agribrain/telemetry/motor" -m "{\"state\":\"ON\",\"stage\":\"OK\",\"pressure_psi\":15,\"acoustic_frequency_hz\":4800}"
```
**Expected Output:**
```text
[GATEWAY] Motor telemetry parsed: 15 PSI, Frequency: 4800 Hz
[SAFETY VALVE] High frequency spike detected! Cavitation/Dry-Run Risk.
[GATEWAY EMERGENCY] Dispatched 'OFF' to agribrain/control/motor and agribrain/control/grid/all
```

---

# Notes

*   **Zero-Cloud Architecture**: This system is built to operate in deep rural environments. No external cloud platform (AWS, Azure, or Firebase) is utilized. The local MQTT broker serves as the message bus, and all telemetry is stored locally in an SQLite instance (`farm_ledger.db`).
*   **Snapdragon X Series NPU Advantages**: Traditional local AI execution on a CPU or GPU is highly power-intensive, which is a major constraint in remote agricultural settings relying on solar power and micro-grids. Leveraging Qualcomm's Hexagon NPU via the ONNX QNN Execution Provider permits continuous AI monitoring (STT, acoustic safety, and telemetry prediction) at a fraction of the power draw (often under 5W), ensuring long battery life and optimal energy efficiency.
*   **Acoustic Motor Safety**: The acoustic processing takes sound waves captured by the Arduino Uno Q gateway, extracts Mel-Frequency Cepstral Coefficients (MFCCs) locally, and classifies them to identify mechanical friction before motor coils melt.

---

# References

*   **Qualcomm AI Hub**: [https://aihub.qualcomm.com](https://aihub.qualcomm.com)
*   **ONNX Runtime QNN Execution Provider Docs**: [https://onnxruntime.ai/docs/execution-providers/QNN-Execution-Provider.html](https://onnxruntime.ai/docs/execution-providers/QNN-Execution-Provider.html)
*   **Arduino UNO Q Official Product Page**: [https://store.arduino.cc/](https://store.arduino.cc/)
*   **Paho-MQTT Documentation**: [https://eclipse.dev/paho/files/jsdoc/index.html](https://eclipse.dev/paho/files/jsdoc/index.html)
*   **Librosa Library**: [https://librosa.org/doc/latest/index.html](https://librosa.org/doc/latest/index.html)

---

# License

```text
MIT License

Copyright (c) 2026 Shravana H S

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---
<div align="center">

**Developed for the Snapdragon Multiverse Hackathon - Bangalore**

</div>
