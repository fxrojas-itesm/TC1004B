# Connecting the Arduino Q to a remote server via WiFi and MQTT

This guide covers connecting the Arduino UNO Q's Qualcomm Dragonwing processor to a local or remote network via Wi-Fi, establishing OpenSSH access, and setting up bi-directional MQTT communication with an external broker/server.

---

## Part 1: Wireless IP Networking (Wi-Fi & SSH without App Lab)

The Dragonwing Debian OS uses standard **NetworkManager** (`nmcli`) and **OpenSSH**. You do not need the proprietary Arduino App Lab software.

### Step 1: Connect to Wi-Fi via `nmcli`

Run these commands from your PC/WSL terminal over your initial SSH connection (`arduino@192.168.7.1` via Ethernet-over-USB):

1. **Scan available Wi-Fi networks:**
   ```bash
   ssh arduino@192.168.7.1 "nmcli dev wifi"
   ```

2. **Connect to your Wi-Fi network:**
   ```bash
   ssh arduino@192.168.7.1 "sudo nmcli dev wifi connect 'YOUR_WIFI_SSID' password 'YOUR_WIFI_PASSWORD'"
   ```

3. **Verify the connection and inspect the board's IP address:**
   ```bash
   ssh arduino@192.168.7.1 "ip addr show wlan0"
   ```
   Look for the `inet` line (e.g., `inet 192.168.1.125/24`).

### Step 2: Update Password or Verify SSH Services Over SSH

If you need to update the `arduino` user password or verify that `ssh` and `avahi-daemon` (`uno-q.local`) are enabled:

1. **Set or update the password for the `arduino` user:**
   ```bash
   ssh arduino@192.168.7.1 "echo -e 'YOUR_CHOSEN_PASSWORD\nYOUR_CHOSEN_PASSWORD' | sudo /usr/local/bin/arduino-passwd"
   ```

2. **Ensure the SSH server is enabled and running:**
   ```bash
   ssh arduino@192.168.7.1 "sudo systemctl enable --now ssh"
   ```

3. **Ensure mDNS (Avahi) discovery is enabled:**
   ```bash
   ssh arduino@192.168.7.1 "sudo systemctl enable --now avahi-daemon"
   ```
   *(This allows addressing the board as `uno-q.local` over Wi-Fi instead of tracking dynamic IP addresses).*

### Standalone Hotspot Mode (No Router)

If you are away from a router, turn the Arduino UNO Q into its own standalone Wi-Fi Access Point:

```bash
ssh arduino@192.168.7.1 "sudo nmcli dev wifi hotspot ifname wlan0 ssid 'Arduino-Uno-Q' password 'arduino123'"
```
Join the `Arduino-Uno-Q` Wi-Fi network from your PC and connect via SSH to `arduino@10.42.0.1`.

---

## Part 2: Native Python Arduino Router Bridge Setup (Without Docker)

On the Arduino UNO Q's Debian OS, the official `arduino.app_utils` Python library (which provides `Bridge` and `App` to talk to `arduino-router` over `/var/run/arduino-router.sock`) ships inside the local **`ghcr.io/arduino/app-bricks/python-apps-base:0.10.1`** Docker image rather than in host `/usr/bin/python3`.

Because the host OS runs **Python 3.13.5** (the exact same Python 3.13 ARM64 ABI as the container), and `Bridge` + `App` only depend on `msgpack` plus Python's standard library, you can extract just those modules once into the host's `/usr/local/lib/python3.13/dist-packages/`. This works **100% offline**, eliminates Docker runtime RAM/startup overhead, and lets your MPU scripts run natively with plain `python3`.

### Step 1: Extract `msgpack` and Core `arduino.app_utils` Modules to Host Python

Open an SSH session on the board (`ssh arduino@192.168.7.1` or `ssh arduino@uno-q.local`) and run:

```bash
# 1. Create a temporary stopped container from the pre-installed image (does not start it)
docker create --name tmp_arduino_utils ghcr.io/arduino/app-bricks/python-apps-base:0.10.1

# 2. Copy msgpack and the core Bridge/App modules into host Python 3.13's dist-packages
sudo mkdir -p /usr/local/lib/python3.13/dist-packages/arduino/app_utils
sudo docker cp tmp_arduino_utils:/usr/local/lib/python3.13/site-packages/msgpack /usr/local/lib/python3.13/dist-packages/
for f in bridge.py app.py logger.py utils.py; do
  sudo docker cp "tmp_arduino_utils:/usr/local/lib/python3.13/site-packages/arduino/app_utils/${f}" \
    /usr/local/lib/python3.13/dist-packages/arduino/app_utils/
done

# 3. Create a minimal __init__.py (skips numpy/watchdog/requests needed only by audio/matrix/http)
sudo tee /usr/local/lib/python3.13/dist-packages/arduino/app_utils/__init__.py > /dev/null << 'EOF'
from .app import *
from .bridge import *
from .logger import *
EOF

# 4. Remove the temporary container
docker rm tmp_arduino_utils
```

### Step 2: Verify Native Host Python `Bridge`

Verify that host `python3` can import `App` and `Bridge` and register a method with `arduino-router.service` over `/var/run/arduino-router.sock`:

```bash
python3 -c 'from arduino.app_utils import App, Bridge; Bridge.provide("on_message", print); print("Native host Python Bridge OK!")'
```

Expected output:
```text
Native host Python Bridge OK!
```

### Step 3: Minimal MCU $\rightarrow$ MPU Bridge Test

1. **STM32U585 Sketch (`bridge_hello/bridge_hello.ino`):**
   Compile and flash this sketch from WSL using `arduino-cli` and OpenOCD:
   ```cpp
   #include <Arduino.h>
   #include <Arduino_RouterBridge.h>

   unsigned long counter = 0;

   void setup() {
     Bridge.begin();
   }

   void loop() {
     String msg = "Hello from STM32U585! Count: " + String(counter++);
     Bridge.notify("on_message", msg);
     delay(1000);
   }
   ```

2. **MPU Native Python Receiver (`read_mcu.py`):**
   Save on the board and run directly with `python3 read_mcu.py`:
   ```python
   from arduino.app_utils import App, Bridge


   def on_message(msg: str):
       print(f"[MCU] {msg}", flush=True)


   def main():
       Bridge.provide("on_message", on_message)
       print("Waiting for messages from STM32U585 (Ctrl+C to stop)...", flush=True)
       App.run()


   if __name__ == "__main__":
       main()
   ```

#### How `read_mcu.py` Works

```text
STM32U585 (C++)                         Dragonwing Linux (MPU)
┌─────────────────────────────┐         ┌────────────────────────┐         ┌─────────────────────────────┐
│ Bridge.notify(              │  UART   │ arduino-router daemon  │  Unix   │ read_mcu.py (Python 3.13)   │
│   "on_message", msg)        │────────▶│ /dev/ttyHS1            │────────▶│ /var/run/arduino-router.sock│
│ (MsgPack-RPC frame)         │ 115200  │ routes "on_message"    │ socket  │ _read_loop() -> on_message()│
└─────────────────────────────┘         └────────────────────────┘         └─────────────────────────────┘
```

1. **`from arduino.app_utils import App, Bridge`**: Imports two singletons from `/usr/local/lib/python3.13/dist-packages/arduino/app_utils/`:
   * **`Bridge`**: Manages a persistent MessagePack-RPC connection to `arduino-router` over `/var/run/arduino-router.sock` using a background reader thread.
   * **`App`**: Keeps the script alive on the main thread and handles clean shutdown on `Ctrl + C` (`SIGINT`) or `SIGTERM`.
2. **`def on_message(msg: str):`**: Defines the Python callback invoked whenever the STM32 sends a message. `flush=True` flushes `stdout` immediately so each line appears live in your SSH or VSCode terminal instead of being buffered.
3. **`Bridge.provide("on_message", on_message)`**:
   * Connects to `/var/run/arduino-router.sock` and starts a background thread (`_read_loop`) that continuously reads and unpacks MessagePack-RPC frames.
   * Registers the route name `"on_message"` with `arduino-router` and maps `"on_message"` $\rightarrow$ `on_message` in its local handler table.
   * > [!NOTE]
     > **Route Name vs. Function Name:** The RPC route string (1st argument, `"on_message"`) and the local Python callback function name (2nd argument, `on_message`) do **not** have to be the same—for example, `Bridge.provide("sensor_data", handle_msg)` is completely valid. They are matched here simply for readability; the only strict requirement is that the string passed to `Bridge.notify("...")` on the STM32 matches the 1st argument of `Bridge.provide("...", ...)` in Python.
4. **Message Flow from STM32U585 $\rightarrow$ `on_message()`**:
   * The STM32 packs a MessagePack-RPC **notification** (`[2, "on_message", [msg]]`) and transmits it over the internal PCB UART (`USART3` $\rightarrow$ `/dev/ttyHS1`).
   * `arduino-router` reads `/dev/ttyHS1`, matches `"on_message"`, and forwards the frame over `/var/run/arduino-router.sock`.
   * `read_mcu.py`'s background thread unpacks the frame and calls `on_message(msg)`, printing `[MCU] Hello from STM32U585! Count: ...`.
   * *(Note: `Bridge.notify` is fire-and-forget. If the STM32 uses `Bridge.call("on_message", msg)` instead, `Bridge` automatically sends whatever `on_message` returns back to the STM32 as an RPC response.)*
5. **`App.run()`**: Blocks the main thread in a low-CPU sleep loop while the `Bridge` background thread listens for incoming messages. When you press **`Ctrl + C`**, `App.run()` catches `KeyboardInterrupt`, exits cleanly, and closing the Unix socket causes `arduino-router` to automatically unregister `"on_message"`.

*(Note: Once the extraction in Step 1 is complete, Docker is no longer needed at runtime for `Bridge` or MQTT scripts. If you want to reclaim extra RAM in headless mode, you can optionally disable Docker with `sudo systemctl disable --now docker.socket docker.service containerd.service`.)*

---

## Part 3: MQTT Architecture & Broker Setup

In this dual-processor architecture:
* **Microcontroller (STM32U585):** Handles physical hardware pins, sensors, and actuators via C++.
* **Application Processor (Dragonwing QRB2210 Linux):** Connects to the local network over Wi-Fi and handles MQTT pub/sub messaging via native host Python (`paho-mqtt`).
* **RPC Bridge (`arduino.app_utils.Bridge` / `Arduino_RouterBridge`):** Connects the Python process to the C++ sketch over the internal UART bridge (`/dev/ttyHS1` $\leftrightarrow$ `/var/run/arduino-router.sock`).

### 1. Broker Setup (Remote Server or PC)

1. **Install Mosquitto Broker:**
   - On Linux/Debian: `sudo apt install mosquitto mosquitto-clients`
   - On Windows: Install Eclipse Mosquitto or run via Docker.
2. **Configure `mosquitto.conf`:**
   ```text
   listener 1883 0.0.0.0
   allow_anonymous true
   ```
3. Ensure port `1883` is open in the server firewall.

### 2. Client Setup on the Arduino UNO Q

SSH into the board (`ssh arduino@uno-q.local` or `ssh arduino@<BOARD_IP>`) and install the Debian Python MQTT client package:

```bash
sudo apt update && sudo apt install -y python3-paho-mqtt
```

### 3. Unified MCU + MPU MQTT Project (`/workspace/arduino-uno-q/mqtt_bridge/`)

Using the unified WSL workspace setup (`/workspace/arduino-uno-q/`), keep the STM32 sketch and the native MPU Python MQTT bridge side-by-side in the same folder:

```text
/workspace/arduino-uno-q/mqtt_bridge/
├── mqtt_bridge.ino   # STM32U585 C++ sketch (same as Part 2)
└── mqtt_bridge.py    # Dragonwing MPU Python script (Part 2 + MQTT publish)
```

#### A. STM32U585 Sketch (`mqtt_bridge/mqtt_bridge.ino`)

Identical to Part 2—sends a string every second from the STM32 to the MPU over the Bridge via `Bridge.notify("on_message", msg)`:

```cpp
#include <Arduino.h>
#include <Arduino_RouterBridge.h>

unsigned long counter = 0;

void setup() {
  Bridge.begin();
}

void loop() {
  String msg = "Hello from STM32U585! Count: " + String(counter++);
  Bridge.notify("on_message", msg);
  delay(1000);
}
```

#### B. Python MQTT Bridge Script (`mqtt_bridge/mqtt_bridge.py`)

Builds directly on `read_mcu.py` from Part 2 by forwarding each string received in `on_message` to the remote MQTT broker:

```python
import paho.mqtt.client as mqtt
from arduino.app_utils import App, Bridge

BROKER_IP = "192.168.1.50"  # Remote Server or PC IP
BROKER_PORT = 1883
TOPIC_TELEMETRY = "uno_q/telemetry"

mqtt_client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)


def on_connect(client, userdata, flags, reason_code, properties):
    print(f"[MQTT] Connected to {BROKER_IP}:{BROKER_PORT} (rc={reason_code})", flush=True)


def on_message(msg: str):
    """Triggered by the STM32 MCU via Bridge.notify('on_message', msg)"""
    print(f"[MCU -> MQTT] {msg}", flush=True)
    mqtt_client.publish(TOPIC_TELEMETRY, msg)


def main():
    mqtt_client.on_connect = on_connect
    mqtt_client.connect(BROKER_IP, BROKER_PORT, 60)
    mqtt_client.loop_start()

    Bridge.provide("on_message", on_message)
    print("Forwarding STM32U585 messages to MQTT (Ctrl+C to stop)...", flush=True)

    try:
        App.run()
    finally:
        mqtt_client.loop_stop()
        mqtt_client.disconnect()


if __name__ == "__main__":
    main()
```

#### C. Deploy and Run from VSCode

1. **Flash the STM32 Sketch:** Open `mqtt_bridge/mqtt_bridge.ino` in VSCode $\rightarrow$ `Ctrl + Shift + P` $\rightarrow$ **Tasks: Run Task** $\rightarrow$ **`Arduino UNO Q: Upload via SSH (Dynamic)`**.
2. **Run the MPU Python Script:** Open `mqtt_bridge/mqtt_bridge.py` in VSCode $\rightarrow$ `Ctrl + Shift + P` $\rightarrow$ **Tasks: Run Task** $\rightarrow$ **`Arduino UNO Q: Run Current Python Script via SSH`**.
   *(Or run directly inside an SSH session on the board with `python3 ~/unoq_scripts/mqtt_bridge.py`.)*
3. **Verify on Your Remote Broker/PC:**
   ```bash
   mosquitto_sub -h 192.168.1.50 -t "uno_q/telemetry"
   ```
   Expected output:
   ```text
   Hello from STM32U585! Count: 0
   Hello from STM32U585! Count: 1
   Hello from STM32U585! Count: 2
   ```
