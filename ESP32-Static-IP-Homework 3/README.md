# ESP32-Static-IP-Homework

**Course:** Embedded IoT Systems  **Instructor:** Dr. Nasir Mahmood
**Student:** <Your Name> (<Registration No.>)

## Objective
Connect an ESP32 (Station mode) to Wi-Fi using a **manually configured static IP
address** instead of DHCP, and show the resulting network settings on the Serial Monitor.

## Hardware / Simulation Setup
- ESP32 DevKit simulated in **Wokwi** (VS Code extension)
- Built with **PlatformIO** (Arduino framework)
- No external components; the Serial Monitor is the only output (115200 baud)

## Wi-Fi Configuration
| Item | Value |
|------|-------|
| SSID | `Wokwi-GUEST` |
| Password | *(empty - open network)* |

## Static IP Parameters
| Parameter | Value |
|-----------|-------|
| IP address | `10.10.0.50` |
| Gateway | `10.10.0.1` |
| Subnet mask | `255.255.255.0` |
| Primary DNS | `8.8.8.8` |
| Secondary DNS | `8.8.4.4` (optional) |

The values belong to Wokwi's virtual network (10.10.0.0/24). For a real router, edit
the five `IPAddress` lines in `src/main.cpp` (e.g. 192.168.1.200 / 192.168.1.1) and the
SSID/password.

## How to Run
1. Open the folder in VS Code with the **PlatformIO** and **Wokwi** extensions installed.
2. Build: PlatformIO -> *Build* (creates `.pio/build/esp32dev/firmware.bin`).
3. Press **F1 -> Wokwi: Start Simulator**.
4. Watch the Serial Monitor.

## Expected Output
```
Connecting to WiFi...
....
WiFi Connected Successfully!
Network Configuration:
IP Address: 10.10.0.50
Gateway: 10.10.0.1
Subnet Mask: 255.255.255.0
Primary DNS: 8.8.8.8
Secondary DNS: 8.8.4.4
```

## Note on Simulation
Wokwi normally assigns 10.10.0.2 via DHCP. If the simulator ignores the static
address, the limitation is documented in the PDF report; the same code should be tested on a
physical ESP32 and router.
