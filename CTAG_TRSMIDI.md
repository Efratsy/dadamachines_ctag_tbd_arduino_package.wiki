## CTAG_TRSMIDI – Serial MIDI via TRS

The `CTAG_TRSMIDI` library provides a callback-based interface to send and receive MIDI data over a hardware serial port using the TRS MIDI standard (Type A or B).

---

### Initialization

To use this library, include it and call `begin()` with a reference to the hardware serial port (e.g., `Serial1`, `Serial2`, etc.):

```cpp
#include <CTAG_TRSMIDI.h>

CTAG_TRSMIDI midi;

void setup() {
  midi.begin(Serial1); // Initialize with the correct hardware port
}

void loop() {
  midi.read(); // Continuously check for incoming MIDI data
}
```

---

### Sending MIDI Messages

The library supports the following outgoing MIDI functions:

```cpp
midi.sendNoteOn(note, velocity, channel);
midi.sendNoteOff(note, velocity, channel);
midi.sendControlChange(controller, value, channel);
midi.sendProgramChange(program, channel);
midi.sendPitchBend(value, channel); // value: -8192 to +8191
```

Example:
```cpp
midi.sendNoteOn(60, 100, 1); // Middle C, velocity 100, channel 1
```

---

### Receiving MIDI (Callbacks)

Define your handler functions and assign them using the `setHandle...()` functions:

```cpp
void myNoteOn(byte ch, byte note, byte vel) {
  // React to incoming Note On
}

void setup() {
  midi.begin(Serial1);
  midi.setHandleNoteOn(myNoteOn);
}
```

Available callbacks:
- `setHandleNoteOn`
- `setHandleNoteOff`
- `setHandleControlChange`
- `setHandleProgramChange`
- `setHandlePitchBend`

---

### Utilities

You can use `getNoteName()` to convert a MIDI note number to readable format:
```cpp
String name = CTAG_TRSMIDI::getNoteName(60); // Returns "C4"
```

---

### Additional Notes

- Ensure the TRS MIDI port is wired correctly (Type A or B).
- On some boards, TX/RX lines may be inverted or rerouted. Test your setup.
- If no MIDI events arrive, verify that the correct hardware Serial port is passed to `begin()`.

---

## Example Sketch

See the [Complete_IO_Test.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_TRSMIDI/examples/Complete_IO_Test/Complete_IO_Test.ino) for a minimal usage example.
