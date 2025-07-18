## CTAG_LED – LED Control

The `CTAG_LED` library provides a simplified interface for controlling NeoPixel-compatible LEDs. It wraps the [Adafruit_NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) library and is tailored for LED strips used on the Extension UI Board or other custom CTAG hardware.

---

### Key Features

- Simple API for setting individual RGB LEDs
- Built-in brightness control
- Automatic `show()` handling via wrapper
- Automatically clears LEDs at startup

---

### Quick Start

```cpp
#include <CTAG_LED.h>

// Define the LED strip
CTAG_LED leds(16, 10); // 16 pixels on GPIO 10

void setup() {
  leds.begin();
  leds.setBrightness(64);
  leds.setPixelColor(0, 255, 0, 0); // Red
  leds.setPixelColor(1, 0, 255, 0); // Green
  leds.setPixelColor(2, 0, 0, 255); // Blue
  leds.show();
}

void loop() {
  // Optional animations
}
```

---

### API Overview

| Function | Description |
|----------|-------------|
| `begin()` | Initializes the LED strip. Call this in `setup()`. |
| `show()` | Sends the buffer to the physical LEDs. |
| `clear()` | Turns off all LEDs and clears the buffer. |
| `setPixelColor(n, r, g, b)` | Sets the color of pixel `n` (0-based). |
| `setBrightness(b)` | Sets global brightness (0–255). |

---

### Notes

- You must call `show()` after changing any pixels.
- Use `clear()` followed by `show()` to turn off all LEDs.
- LED power consumption increases with brightness. Adjust accordingly.

---

## Example Sketch

See the [LED_Demo.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_LED/examples/LED_Demo/LED_Demo.ino) for a minimal usage example.



