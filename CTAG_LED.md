## CTAG_LED – LED Control

The `CTAG_LED` library provides a simplified interface for controlling NeoPixel-compatible LEDs. It wraps the [Adafruit_NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) library and is tailored for LED strips used on the Extension UI Board or other custom CTAG hardware.

---

### Key Features

- Simple API for setting individual RGB LEDs
- Built-in brightness control
- Automatically clears all LEDs at startup
- Internally manages `Adafruit_NeoPixel` logic

---

### Using the Built-In Onboard LED

Most CTAG TBD boards provide a built-in single NeoPixel LED connected to a predefined pin.

Use the `PIN_NEOPIXEL` constant defined in the board’s `variant.h`:

```cpp
#include <CTAG_LED.h>

CTAG_LED led(1, PIN_NEOPIXEL); // Only 1 onboard LED

void setup() {
  led.begin();
  led.setBrightness(64);
  led.setPixelColor(0, 255, 0, 0); // Red
  led.show();
}
```

> `PIN_NEOPIXEL` is defined per board variant and maps to the correct GPIO pin internally.  
> You don’t need to hardcode the pin manually.

---

### Custom Strip Example (UI Board)

```cpp
#include <CTAG_LED.h>

CTAG_LED leds(16, 10); // 16-pixel NeoPixel strip on GPIO 10

void setup() {
  leds.begin();
  leds.setBrightness(64);
  leds.setPixelColor(0, 0, 0, 255); // Blue
  leds.show();
}
```

---

### API Overview

| Function | Description |
|----------|-------------|
| `begin()` | Initializes the LED strip. Call in `setup()`. |
| `show()` | Flushes internal buffer to LEDs. |
| `clear()` | Turns off all pixels and clears the buffer. |
| `setPixelColor(index, r, g, b)` | Sets individual pixel color. |
| `setBrightness(level)` | Sets global brightness (0–255). |

---

### Notes

- Always call `show()` after setting pixel colors.
- Use `clear()` to reset LEDs, followed by `show()`.
- Excessive brightness increases power consumption.

---

## Example Sketch

See the [LED_Demo.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_LED/examples/LED_Demo/LED_Demo.ino) for a minimal usage example.



