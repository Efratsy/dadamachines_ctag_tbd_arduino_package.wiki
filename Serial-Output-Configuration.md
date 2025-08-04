# Serial Output Configuration

This section explains how to correctly configure and use the Serial output on both **ESP32** and **RP2040** in the Arduino IDE. These settings are essential to receive logs and debugging output via the USB connection.

---

## ESP32: Enable CDC for USB Serial

To enable Serial output via USB-C, the following setting must be applied in the Arduino IDE:

- **USB CDC On Boot**: `Enabled`

![USB CDC Screenshot](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/docs/images/arduino_setting_cdc_boot.png)

This ensures that the USB CDC (Communication Device Class) is initialized at boot and available for `Serial` communication.

### Example Code

```cpp
void setup() {
  Serial.begin(115200); // Match this to the baud rate in Serial Monitor
  while (!Serial);       // Wait for Serial to be ready (optional)
  Serial.println("ESP32 USB Serial Output Enabled");
}

void loop() {
  // Your code
}
```

### Notes
- Make sure the **Serial Monitor** in the IDE is set to the correct COM port and **115200 baud**.
- This uses `Serial` — not `Serial1`, `Serial2`, or UART pins.

---

## RP2040: Use Debug Port "Serial"

On RP2040-based boards (such as the CTAG TBD Desktop), enable USB serial logging by selecting:

- **Debug Port**: `Serial`

![Debug Port Screenshot](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/docs/images/arduino_setting_debug_port.png)

This routes all `Serial` output through the USB CDC interface.

> Do **not** use `Serial1`, `Serial2`, or any hardware UART if you expect to see output via the Serial Monitor.

### Example Code

```cpp
void setup() {
  Serial.begin(115200); // USB CDC Serial
  while (!Serial);       // Wait for USB Serial to be ready (optional)
  Serial.println("RP2040 USB Serial Output Enabled");
}

void loop() {
  // Your code
}
```

---

## Serial Monitor Setup

To view your Serial output:

1. Open the **Serial Monitor** in the Arduino IDE or Visual Studio Code.
2. Make sure the correct **baud rate** is selected (e.g., `115200`).
3. Ensure the **USB device** (RP2040 or ESP32) is listed and selected as the COM port.

### Example Screenshot

![Serial Monitor Screenshot](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/docs/images/arduino_ide_serial_monitor.png)

---

## Summary

| Platform | Required Setting             | Interface Used | Typical Baud Rate |
|----------|------------------------------|----------------|-------------------|
| ESP32    | USB CDC On Boot = Enabled    | `Serial`       | 115200            |
| RP2040   | Debug Port = Serial          | `Serial`       | 115200            |

Using the correct settings ensures that debug and log output from your CTAG TBD firmware is visible and accessible during development.

