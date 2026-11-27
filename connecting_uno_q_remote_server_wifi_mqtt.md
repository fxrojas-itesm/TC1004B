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

   > [!TIP]
   > **If you get `Error: 802-11-wireless-security.key-mgmt: property is missing`:**
   > This happens when a stale/incomplete profile with the same name already exists, when the network is hidden, or when `nmcli` cannot auto-detect the security type from the scan cache. Remove any existing profile and create it explicitly with `wifi-sec.key-mgmt wpa-psk`:
   > ```bash
   > ssh arduino@192.168.7.1 "sudo nmcli connection delete 'YOUR_WIFI_SSID' 2>/dev/null || true; \
   > sudo nmcli connection add type wifi ifname wlan0 con-name 'YOUR_WIFI_SSID' ssid 'YOUR_WIFI_SSID' \
   >   wifi-sec.key-mgmt wpa-psk wifi-sec.psk 'YOUR_WIFI_PASSWORD' && \
   > sudo nmcli connection up 'YOUR_WIFI_SSID'"
   > ```
   > *(For a **hidden SSID**, also append `802-11-wireless.hidden yes` to `nmcli connection add`. For a **WPA3-only** network, replace `wpa-psk` with `sae`.)*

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

### Step 4: Reading Two Digital Switches (MCU $\rightarrow$ MPU)

Building on Step 3, this pair reads two digital switches wired to Arduino header pins **`D2`** (`PB3`) and **`D3`** (`PB0`) on the STM32U585 and sends both boolean states directly to the MPU whenever either switch changes state.

* **Wiring (`INPUT_PULLUP`):** Connect Switch 1 between **`D2`** and **`GND`**, and Switch 2 between **`D3`** and **`GND`** (no external resistors needed; `LOW` = switch closed/`ON`, `HIGH` = switch open/`OFF`).
  *(If you use external pull-down resistors instead, change `INPUT_PULLUP` to `INPUT` and check `== HIGH`.)*

1. **STM32U585 Sketch (`switches_bridge/switches_bridge.ino`):**
   Compile and flash from VSCode (**`Arduino UNO Q: Upload via SSH (Dynamic)`**):
   ```cpp
   #include <Arduino.h>
   #include <Arduino_RouterBridge.h>

   const int SWITCH_1_PIN = 2;  // D2 (PB3) -> switch to GND
   const int SWITCH_2_PIN = 3;  // D3 (PB0) -> switch to GND

   bool lastSw1 = false;
   bool lastSw2 = false;
   bool initialized = false;

   void setup() {
     pinMode(SWITCH_1_PIN, INPUT_PULLUP);
     pinMode(SWITCH_2_PIN, INPUT_PULLUP);
     Bridge.begin();
   }

   void loop() {
     // With INPUT_PULLUP, LOW means the switch is closed/pressed
     bool sw1 = (digitalRead(SWITCH_1_PIN) == LOW);
     bool sw2 = (digitalRead(SWITCH_2_PIN) == LOW);

     if (!initialized || sw1 != lastSw1 || sw2 != lastSw2) {
       lastSw1 = sw1;
       lastSw2 = sw2;
       initialized = true;
       Bridge.notify("on_switches", sw1, sw2);
     }

     delay(50);  // Simple software debounce
   }
   ```

2. **MPU Native Python Receiver (`switches_bridge/read_switches.py`):**
   Run from VSCode (**`Arduino UNO Q: Run Current Python Script via SSH`**) or directly on the board with `python3 read_switches.py`:
   ```python
   from arduino.app_utils import App, Bridge


   def on_switches(sw1: bool, sw2: bool):
       state1 = "ON " if sw1 else "OFF"
       state2 = "ON " if sw2 else "OFF"
       print(f"[MCU] Switch 1 (D2): {state1} | Switch 2 (D3): {state2}", flush=True)


   def main():
       Bridge.provide("on_switches", on_switches)
       print("Listening for D2/D3 switch changes from STM32U585 (Ctrl+C to stop)...", flush=True)
       App.run()


   if __name__ == "__main__":
       main()
   ```

   Expected output as you toggle the switches:
   ```text
   Listening for D2/D3 switch changes from STM32U585 (Ctrl+C to stop)...
   [MCU] Switch 1 (D2): OFF | Switch 2 (D3): OFF
   [MCU] Switch 1 (D2): ON  | Switch 2 (D3): OFF
   [MCU] Switch 1 (D2): ON  | Switch 2 (D3): ON
   ```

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
├── mqtt_bridge.ino   # STM32U585 C++ sketch (same as Part 2 Step 4)
└── mqtt_bridge.py    # Dragonwing MPU Python script (Part 2 Step 4 + MQTT publish)
```

#### A. STM32U585 Sketch (`mqtt_bridge/mqtt_bridge.ino`)

Based on Part 2 Step 4—reads the two digital switches on **`D2`** (`switch0`) and **`D3`** (`switch1`) using `INPUT_PULLUP` and notifies the MPU via `Bridge.notify("on_switches", sw0, sw1)` whenever either switch changes state:

```cpp
#include <Arduino.h>
#include <Arduino_RouterBridge.h>

const int SWITCH_0_PIN = 2;  // D2 (PB3) -> switch0 to GND
const int SWITCH_1_PIN = 3;  // D3 (PB0) -> switch1 to GND

bool lastSw0 = false;
bool lastSw1 = false;
bool initialized = false;

void setup() {
  pinMode(SWITCH_0_PIN, INPUT_PULLUP);
  pinMode(SWITCH_1_PIN, INPUT_PULLUP);
  Bridge.begin();
}

void loop() {
  // With INPUT_PULLUP, LOW means the switch is closed/pressed
  bool sw0 = (digitalRead(SWITCH_0_PIN) == LOW);
  bool sw1 = (digitalRead(SWITCH_1_PIN) == LOW);

  if (!initialized || sw0 != lastSw0 || sw1 != lastSw1) {
    lastSw0 = sw0;
    lastSw1 = sw1;
    initialized = true;
    Bridge.notify("on_switches", sw0, sw1);
  }

  delay(50);  // Simple software debounce
}
```

#### B. Python MQTT Bridge Script (`mqtt_bridge/mqtt_bridge.py`)

Builds on `read_switches.py` from Part 2 Step 4 by publishing raw numeric `1.0` or `0.0` payloads to the separate MQTT topics **`switch0`** and **`switch1`** whenever `on_switches` is triggered:

```python
import paho.mqtt.client as mqtt
from arduino.app_utils import App, Bridge

BROKER_IP = "192.168.137.1"  # Remote Server or PC IP
BROKER_PORT = 1883
TOPIC_SWITCH_0 = "switch0"
TOPIC_SWITCH_1 = "switch1"

mqtt_client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)


def on_connect(client, userdata, flags, reason_code, properties):
    print(f"[MQTT] Connected to {BROKER_IP}:{BROKER_PORT} (rc={reason_code})", flush=True)


def on_switches(sw0: bool, sw1: bool):
    """Triggered by the STM32 MCU via Bridge.notify('on_switches', sw0, sw1)"""
    val0 = 1.0 if sw0 else 0.0
    val1 = 1.0 if sw1 else 0.0
    state0 = "ON " if sw0 else "OFF"
    state1 = "ON " if sw1 else "OFF"

    print(f"[MCU] switch0 (D2): {state0} ({val0}) | switch1 (D3): {state1} ({val1})", flush=True)
    mqtt_client.publish(TOPIC_SWITCH_0, val0)
    mqtt_client.publish(TOPIC_SWITCH_1, val1)
    print(f"[MCU -> MQTT] {TOPIC_SWITCH_0}={val0} | {TOPIC_SWITCH_1}={val1}", flush=True)


def main():
    mqtt_client.on_connect = on_connect
    mqtt_client.connect(BROKER_IP, BROKER_PORT, 60)
    mqtt_client.loop_start()

    Bridge.provide("on_switches", on_switches)
    print("Forwarding STM32U585 switch0/switch1 states to MQTT (Ctrl+C to stop)...", flush=True)

    try:
        App.run()
    finally:
        mqtt_client.loop_stop()
        mqtt_client.disconnect()


if __name__ == "__main__":
    main()
```

##### How `mqtt_bridge.py` Works

```text
STM32U585 (C++)                  Dragonwing Linux (MPU)                                      Remote Server / PC
┌───────────────────────┐  UART  ┌────────────────────┐  Unix   ┌─────────────────────────┐  Wi-Fi/TCP  ┌──────────────────┐
│ Bridge.notify(        │───────▶│ arduino-router     │────────▶│ mqtt_bridge.py          │────────────▶│ Mosquitto Broker │
│   "on_switches",      │ 115200 │ /dev/ttyHS1        │ socket  │  - Bridge thread        │  port 1883  │  topic: switch0  │
│   sw0, sw1)           │        │                    │         │  - Paho MQTT thread     │             │  topic: switch1  │
└───────────────────────┘        └────────────────────┘         └─────────────────────────┘             └──────────────────┘
```

1. **Configuration & Client Initialization (`BROKER_IP`, `BROKER_PORT`, `TOPIC_SWITCH_0`, `TOPIC_SWITCH_1`, `mqtt.Client(...)`):**
   * Defines the remote MQTT broker address (`BROKER_IP:1883`) and the two dedicated publish topics (`switch0` and `switch1`).
   * Creates a `paho-mqtt` v2 client using `mqtt.CallbackAPIVersion.VERSION2` (required by `python3-paho-mqtt` 2.x on Debian Trixie).
2. **`on_connect(client, userdata, flags, reason_code, properties)`:**
   * Called automatically by Paho once the TCP + MQTT `CONNACK` handshake succeeds (or whenever Paho reconnects after a Wi-Fi drop). Prints the connection status and `reason_code` (`Success` when connected cleanly).
3. **`on_switches(sw0: bool, sw1: bool)`:**
   * Invoked on the `Bridge` background thread whenever the STM32 sends `Bridge.notify("on_switches", sw0, sw1)`.
   * Converts `sw0` and `sw1` into numeric floats (`1.0` for closed/pressed, `0.0` for open/released) along with human-readable `ON`/`OFF` labels.
   * Prints the live switch states to the terminal (`flush=True`) and publishes each raw numeric value to its corresponding topic (`switch0` and `switch1`) via `mqtt_client.publish(...)`.
4. **Concurrency & Clean Shutdown in `main()`:**
   * **`mqtt_client.connect(..., 60)` & `mqtt_client.loop_start()`**: Connects to the broker with a 60-second keepalive and starts Paho's own background network thread (handling outgoing publishes, keepalive pings, and automatic reconnects without blocking `App.run()`).
   * **`Bridge.provide("on_switches", on_switches)`**: Registers `"on_switches"` with `arduino-router` over `/var/run/arduino-router.sock` and starts the `Bridge` background reader thread.
   * **`try: App.run() finally: ...`**: Keeps the main thread idle while both background threads run. When you press **`Ctrl + C`**, `App.run()` exits cleanly and the `finally:` block calls `mqtt_client.loop_stop()` and `mqtt_client.disconnect()` so the TCP connection to the MQTT broker is closed gracefully.
5. **`if __name__ == "__main__": main()`:**
   * Ensures `main()` only runs when the script is executed directly (`python3 mqtt_bridge.py`), preventing unintended broker/router connections if the file is ever imported as a module.

#### C. Deploy and Run from VSCode

1. **Flash the STM32 Sketch:** Open `mqtt_bridge/mqtt_bridge.ino` in VSCode $\rightarrow$ `Ctrl + Shift + P` $\rightarrow$ **Tasks: Run Task** $\rightarrow$ **`Arduino UNO Q: Upload via SSH (Dynamic)`**.
2. **Run the MPU Python Script:** Open `mqtt_bridge/mqtt_bridge.py` in VSCode $\rightarrow$ `Ctrl + Shift + P` $\rightarrow$ **Tasks: Run Task** $\rightarrow$ **`Arduino UNO Q: Run Current Python Script via SSH`**.
   *(Or run directly inside an SSH session on the board with `python3 ~/unoq_scripts/mqtt_bridge.py`.)*
3. **Verify on Your Remote Broker/PC (or Mosquitto Docker Container):**
   ```bash
   # Direct host mosquitto_sub:
   mosquitto_sub -h 192.168.137.1 -t "switch0" -t "switch1" -v

   # Or inside a Mosquitto Docker container:
   docker exec -it <mosquitto_container_name> mosquitto_sub -h localhost -t "switch0" -t "switch1" -v
   ```
   Expected output as you toggle `switch0` (`D2`) and `switch1` (`D3`):
   ```text
   switch0 0.0
   switch1 0.0
   switch0 1.0
   switch1 0.0
   switch0 1.0
   switch1 1.0
   ```
