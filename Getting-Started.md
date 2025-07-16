# Getting Started with CTAG TBD Desktop

This guide walks you through the initial setup of the CTAG TBD Desktop Arduino package, including board installation, requirements, and basic verification.

---

## 1. Requirements

Before you begin, ensure you have the following components:

- **CTAG TBD Desktop** mainboard
- **Extension UI Board** (with 4 potentiometers, 1 encoder, 4 function buttons, and 16 step buttons)
- Arduino IDE 1.8.19 or newer (or Arduino CLI)
- USB cable (compatible with RP2040 or ESP32 version)
- Internet access for downloading the board package

---

## 2. Installation via Arduino IDE

Follow these steps to install the CTAG TBD Desktop platform into the Arduino IDE:

### a. Add the Board Manager URL

1. Open **Arduino IDE**.
2. Go to **File > Preferences**.
3. In the **Additional Board Manager URLs** field, add:
```
https://efratsy.github.io/dadamachines_ctag_tbd_arduino_package/package_dadamachines_ctag_tbd_index.json
```
4. Confirm with **OK**.

### b. Install the Platform

1. Go to **Tools > Board > Boards Manager...**
2. Search for **dadamachines**.
3. Select **dadamachines CTAG TBD ESP32** & **dadamachines CTAG TBD RP2040** and click **Install**.

![](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/docs/images/arduino_boards_install_screenshot.png?raw=true)

4. After installation, choose your board from **Tools > Board > dadamachines CTAG TBD Desktop**.

---

## 3. Uploading Your First Sketch

To verify that your setup works:

1. Go to **File > Examples**.
2. Open an example from **CTAG_Audio**, **CTAG_TRSMIDI**, or another CTAG library.
3. Make sure the correct board and COM port are selected.
4. Click **Upload**.

A successful upload indicates your system is working.

---

## 4. Package Structure

After installation, the board package includes:

- `boards.txt`, `platform.txt`: Definitions for CTAG TBD Desktop
- `/variants/`: Pin mappings and hardware abstraction
- `/libraries/`: All bundled libraries (MIDI, audio, UI, communication, etc.)
- `/examples/`: Sample sketches using CTAG TBD Desktop and the Extension UI Board

> Note: Examples appear automatically in **File > Examples** once the board is selected.

---

## 5. Troubleshooting

- **Board not detected?** Check your USB cable and device manager.
- **No examples shown?** Ensure the correct board is selected under Tools.
- Use **Tools > Board Info** to confirm that the board is connected properly.

---

## 6. Advanced Topics

You can also install this platform via [Arduino CLI](https://arduino.github.io/arduino-cli/) or configure it manually for use in [PlatformIO](https://platformio.org/).

For more help, see the [Troubleshooting](./Troubleshooting) or [Example Projects](./Example-Projects) pages.

---