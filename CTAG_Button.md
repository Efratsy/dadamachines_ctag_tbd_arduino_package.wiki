## CTAG_Button

Handles debounced button input with optional short and long press detection. Designed for non-blocking use in the main loop.

### Initialization

Create a button instance by specifying the GPIO pin and optionally debounce/long press timing:

```cpp
#include <CTAG_Button.h>

CTAG_Button myButton(4); // GPIO 4, default debounce: 50ms, long press: 800ms
```

Call `begin()` in `setup()`:

```cpp
void setup() {
  myButton.begin(INPUT_PULLUP); // Recommended: INPUT_PULLUP
}
```

### Usage in `loop()`

Update the button state in each loop iteration:

```cpp
void loop() {
  myButton.update();

  if (myButton.wasShortPressed()) {
    Serial.println("Short Press Detected!");
  }

  if (myButton.wasLongPressed()) {
    Serial.println("Long Press Detected!");
  }
}
```

### API Overview

| Method               | Description                                                  |
|----------------------|--------------------------------------------------------------|
| `update()`           | Must be called every loop; updates internal state.           |
| `isPressed()`        | Returns true if the button is currently held down.           |
| `wasShortPressed()`  | Returns true **once** after a short press.                   |
| `wasLongPressed()`   | Returns true **once** after a long press.                    |

### Example Sketch

See [`Button_Demo.ino`](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_Button/examples/Button_Demo/Button_Demo.ino) for a complete usage example.