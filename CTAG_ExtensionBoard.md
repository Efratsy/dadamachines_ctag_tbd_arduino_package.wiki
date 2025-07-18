# CTAG_ExtensionBoard – Extension UI Board Library

This library provides a high-level API to interface with the CTAG TBD Extension UI Board via I2C. It allows easy access to step buttons, function buttons, potentiometers, an encoder, and NeoPixel LEDs.

---

## Features

- Communicates via I2C (configurable SDA/SCL pins)
- Reads all 16 digital step buttons and 4 function buttons
- Supports long press detection for both button types
- Reads potentiometer positions and states
- Accesses encoder values, state, and button events
- Controls onboard WS2812 (NeoPixel) LEDs

---

## Basic Usage

```cpp
#include <Wire.h>
#include <CTAG_ExtensionBoard.h>

CTAG_ExtensionBoard ui(16, 2, 0x42, &Wire1); // 16 LEDs on pin 2, I2C address 0x42

void setup() {
  ui.begin(6, 7); // SDA = 6, SCL = 7
}

void loop() {
  if (!ui.update()) return; // Read latest data

  if (ui.isButtonPressed(0)) {
    // Step button 0 pressed
  }

  uint16_t pot0 = ui.getPot(0);
  uint32_t encoder = ui.getEncoderCounter();
}
```

---

## Index Mapping

Below is the layout of the Extension UI Board including the index mapping for each element:

![UI Extension Board Layout](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/docs/images/ui_extensionboard_indices.svg)

---

## Notes

- `update()` must be called regularly (e.g., in `loop()`) to refresh the internal state.
- Call `setLed()` or `setAll()` and then `show()` to update NeoPixel LEDs.
- The encoder’s direction and button are available through bitwise states.

---

## Available Methods

### Buttons
- `isButtonPressed(uint8_t index)` — D1–D16
- `isButtonLongPressed(uint8_t index)`
- `isFButtonPressed(uint8_t index)` — F1–F4
- `isFButtonLongPressed(uint8_t index)`

### Potentiometers
- `getPot(index)` — scaled 0–65535
- `getPotRaw(index)` — raw ADC
- `getPotState(index)` — motion/activity flags

### Encoder
- `getEncoderCounter()`
- `getEncoderAbsolutePosition()`
- `getEncoderSpeed()`
- `isEncoderPressed()`
- `isEncoderRotatedForward()`
- `isEncoderRotatedBackward()`

### LEDs
- `setLed(index, r, g, b)`
- `setAll(r, g, b)`
- `show()`
- `setBrightness(level)`
---

## Example Sketch

See the [BasicUI.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_ExtensionBoard/examples/BasicUI/BasicUI.ino) for a minimal usage example.
