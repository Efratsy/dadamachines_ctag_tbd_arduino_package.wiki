## CTAG_Display – OLED Display Interface

This library wraps Adafruit's SH1106/SSD1306 display drivers to provide a row-based text interface. It is ideal for writing structured data such as MIDI status, button input, or step indicators in a clean, simple format.

### Initialization

To use the display, create an instance and call `begin()` with SDA, SCL, and I2C address:

```cpp
#include <CTAG_Display.h>

CTAG_Display display;

void setup() {
  display.begin(6, 7, 0x3C); // Example: SDA = 6, SCL = 7, Addr = 0x3C
}
```

This sets up I2C1 (used for display), allocates the internal object, and clears the screen.

---

### Write Data to Display

You can write to a specific row (0–7) using:

```cpp
display.writeRow(0, "Hello CTAG!");
```

This updates the internal buffer and refreshes the display.

To clear the screen manually:

```cpp
display.clear();
```

To update the screen from buffer (e.g., after multiple changes):

```cpp
display.display();
```

---

### Read Display Content

You can retrieve the current display content (8 rows, newline-separated) as a string:

```cpp
String currentText = display.readDisplay();
```

This can be useful for debugging or remote display logging.

---

### Notes

- Only 21 characters per line are supported (internally limited).
- Display is rotated 180° by default (`setRotation(2)`) to match the CTAG TBD Desktop Rotation.
- Uses `Wire1` by default, so avoid pin conflicts.

---

## Example Sketch

See the [DisplayReadWrite.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_Display/examples/DisplayReadWrite/DisplayReadWrite.ino) for a minimal usage example.

