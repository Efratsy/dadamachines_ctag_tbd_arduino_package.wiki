# Library Overview

This page provides a overview of the official libraries included in the dadamachines CTAG TBD Arduino Package. These libraries are specifically designed to simplify development with the CTAG TBD Desktop and the Extension UI Board.

Each library is installed automatically when you install the hardware package via the Arduino Board Manager.

---

## Core Libraries

| Library                | Description                                                                 |
|------------------------|-----------------------------------------------------------------------------|
| **[CTAG_Audio](wiki/CTAG_Audio)**         | Manages I2S audio streams and codec configuration.                          |
| **[CTAG_Button](wiki/CTAG_Button)**        | Provides debouncing and easy access to digital button input.                |
| **[CTAG_Display](wiki/CTAG_Display)**       | Supports SH1106/SSD1306 OLED displays, including layout and text helpers.   |
| **[CTAG_ExtensionBoard](wiki/CTAG_ExtensionBoard)**| Unified interface for the Extension UI Board (buttons, pots, encoder, LEDs).|
| **[CTAG_LED](wiki/CTAG_LED)**           | Controls NeoPixel LEDs with brightness and animation control.               |
| **[CTAG_TRSMIDI](wiki/CTAG_TRSMIDI)**       | Enables TRS MIDI input and output via UART.                                 |
| **[CTAG_USBMIDI](wiki/CTAG_USBMIDI)**       | USB MIDI Host and Device support, including automatic device detection.     |
| **[CTAG_SPI_IPC](wiki/CTAG_SPI_IPC)**       | SPI-based inter-processor communication between two MCUs.                   |

---

## Usage Notes

- All libraries are located in the `libraries/` folder of the package and are automatically available after installation.
- No manual `#include` paths are required when using them inside the Arduino IDE.
- Platform-specific optimizations are internally handled, so no conditional code is needed in most cases.

---

## Example Use Cases

- Use `CTAG_ExtensionBoard` to read all 16 step buttons, the encoder, and 4 potentiometers from the UI board.
- Combine `CTAG_Audio` with `CTAG_TRSMIDI` to create audio applications with MIDI control.
- Display real-time data using `CTAG_Display` while reacting to user input from `CTAG_Button`.