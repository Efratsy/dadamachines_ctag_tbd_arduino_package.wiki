# Troubleshooting Guide

This page provides solutions to common issues encountered when working with the dadamachines CTAG TBD Desktop platform and Extension UI Board.

If you're experiencing unexpected behavior, check this guide before diving into low-level debugging.

---

## General Setup

### Board Not Showing Up in Arduino IDE

- Ensure you have added the correct board URL to **File > Preferences > Additional Board Manager URLs**:

  ```
  https://efratsy.github.io/dadamachines_ctag_tbd_arduino_package/package_dadamachines_ctag_tbd_index.json
  ```

- Make sure you are running Arduino IDE **version 1.8.x or newer**.
- After installation, restart the IDE and reselect your board via **Tools > Board > dadamachines CTAG TBD**.

---

## MIDI Issues

### TRS MIDI Not Working

- **Is your cable TRS-A or TRS-B?**  
  The CTAG TBD hardware uses the **TRS-B standard** (Ring = TX, Tip = Ground). Using a TRS-A cable (used by some Roland devices) will not work.

- **Swapped OUT/THRU Connectors:**  
  Some board revisions may have the **OUT and THRU connectors physically swapped**.  


- **Incorrect Baudrate:**  
  MIDI uses a fixed baud rate of `31250`. Always initialize your UART like this:

  ```cpp
  Serial2.begin(31250);
  ```

- **Missing `read()` Loop:**  
  If you want to receive MIDI data, you **must call** `midi.read();` regularly in your `loop()` function.

### USB MIDI Not Working

- **Power to USB Ports Not Enabled**

  For USB MIDI Host support, you need to **manually enable power** on the USB-A port:

  ```cpp
  pinMode(PIN_USB_PWR_EN, OUTPUT);
  digitalWrite(PIN_USB_PWR_EN, HIGH);
  ```

- **FSUSB42 MUX Not Configured**

  If using USB host mode, set the USB multiplexer correctly:

  ```cpp
  pinMode(PIN_FSUSB42MUX_SEL, OUTPUT);
  digitalWrite(PIN_FSUSB42MUX_SEL, HIGH);
  ```

- **Missing TinyUSB Host Setup**

  Always include and initialize USB Host before using USB MIDI:

  ```cpp
  Adafruit_USBH_Host USBHost;
  USBHost.begin(0);
  ```

- **Device Not Responding**

  Ensure the connected USB MIDI device is class-compliant.  
  Some devices require external power or are not supported.

---

## Upload / Flashing Problems

### Board Not Flashing via USB

- Check that you are using a **data-capable USB-C cable** (not a charge-only cable).
- Hold the **BOOTSEL button** while plugging in to enter UF2 bootloader mode.
- or: Press and hold **BOOT**, then tap **EN** (reset), then release **BOOT**.

---

## Examples Not Showing Up

- Only `.ino` files inside the `libraries/` subfolders will appear under **File > Examples > [Library Name]**.
- If your example is not in a library folder, move it to:

  ```
  libraries/CTAG_YourLibrary/examples/YourExample/
  ```

- You can also include standalone `.ino` files in a documentation wiki or reference them in the README.

---

## Hardware-Specific Notes

### Extension Board Buttons / LEDs Not Working

- Ensure I2C addresses match (default is `0x42`).
- Check correct pin configuration:

  ```cpp
  CTAG_ExtensionBoard extBoard(17, PIN_NEOPIXELS, 0x42, &Wire1);
  extBoard.begin(PIN_WIRE1_SDA, PIN_WIRE1_SCL);
  ```

- If LEDs remain dark:
  - Call `extBoard.setBrightness(x)` with value > 0
  - Ensure `extBoard.show();` is called in your UI loop

---

## Board Manager Install Fails

- If installation via Boards Manager fails with a `404 Not Found` error:
  - Make sure GitHub Pages is correctly enabled
  - Check that the `package_dadamachines_ctag_tbd_index.json` file points to actual release `.zip` files
  - Confirm SHA256 and size values in the JSON are up to date
  - Consider manual installation

### Manual Installation Steps

1. Download the `esp32-1.0.0.zip` and `rp2040-1.0.0.zip` from the [Releases page](https://github.com/efratsy/dadamachines_ctag_tbd_arduino_package/releases).
2. Create the following folder structure inside your Arduino user directory:
  ```
  %USERPROFILE%\AppData\Local\Arduino15\packages\dadamachines_ctag_tbd\hardware\
  ```

(On Linux: `~/.arduino15/packages/dadamachines_ctag_tbd/hardware/`)

3. Place each `.zip` file content into their respective subfolders:
```
dadamachines_ctag_tbd/
├── hardware/
│ ├── esp32/
│ │ └── 1.0.0/
│ └── rp2040/
│ └── 1.0.0/
```
4. Restart the Arduino IDE. Your boards should now appear under **Tools > Board > dadamachines CTAG TBD**.

---

## Need More Help?

If none of the above resolves your issue, open a GitHub Discussion or Issue on the [official repository](https://github.com/efratsy/dadamachines_ctag_tbd_arduino_package/issues).

