## CTAG_USBMIDI

The `CTAG_USBMIDI` library enables sending and receiving MIDI messages via USB Host. It wraps the Adafruit TinyUSB stack with a simplified, callback-based interface tailored to the CTAG TBD platform.

> This library **requires** that you use `Adafruit_TinyUSB` as the USB stack in your board package. Make sure your `platform.txt` and `variant.cpp` support it accordingly.

---

### Features

- Send and receive standard MIDI messages (Note On/Off, CC, Program Change, Pitch Bend)
- USB Host support with automatic detection of connected devices
- Built-in helper to convert MIDI note numbers to human-readable note names (e.g. "C4")
- Callback-based architecture

---

### Usage

1. **Include the library**
   ```cpp
   #include <CTAG_USBMIDI.h>
   ```

2. **Create an instance**
   ```cpp
   CTAG_USBMIDI usbMIDI;
   ```

3. **Initialize in `setup()`**
   ```cpp
   void setup() {
     usbMIDI.begin();
   }
   ```

4. **Register callbacks**
   ```cpp
   usbMIDI.setHandleNoteOn(myNoteOnHandler);
   usbMIDI.setHandleNoteOff(myNoteOffHandler);
   ```

5. **Implement callbacks**
   ```cpp
   void myNoteOnHandler(byte channel, byte note, byte velocity) {
     Serial.print("Note On: "); Serial.println(CTAG_USBMIDI::getNoteName(note));
   }

   void myNoteOffHandler(byte channel, byte note, byte velocity) {
     Serial.println("Note Off");
   }
   ```

6. **Handle USB MIDI events in callbacks**
   In your global `tuh_midi_rx_cb()`:
   ```cpp
   void tuh_midi_rx_cb(uint8_t dev_addr, uint8_t itf) {
     usbMIDI.readPacket(dev_addr);
   }
   ```

7. **Device mount/unmount notifications**
   ```cpp
   void tuh_midi_mount_cb(uint8_t dev_addr, uint8_t itf) {
     usbMIDI.onDeviceMounted(dev_addr);
   }

   void tuh_midi_umount_cb(uint8_t dev_addr, uint8_t itf) {
     usbMIDI.onDeviceUnmounted(dev_addr);
   }
   ```

---

### Sending MIDI

```cpp
usbMIDI.sendNoteOn(60, 127, 1);         // C4 on channel 1
usbMIDI.sendNoteOff(60, 0, 1);
usbMIDI.sendControlChange(10, 64, 1);   // Pan controller
usbMIDI.sendProgramChange(2, 1);        // Program number
usbMIDI.sendPitchBend(-2048, 1);        // Centered: 0, Range: -8192..8191
```

---

### Utilities

```cpp
String name = CTAG_USBMIDI::getNoteName(60);  // "C4"
```

---

### Notes

- You must call `.readPacket()` in the `tuh_midi_rx_cb()` callback for incoming messages to be processed.
- Only one device is currently supported at a time.
- You must explicitly mount and unmount devices using TinyUSB's global callbacks (`tuh_midi_mount_cb`, `tuh_midi_umount_cb`).
- This library requires `Adafruit_TinyUSB` to be enabled and configured for USB host mode.

---

## Example Sketch

See the [USB_Midi_Test.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_USBMIDI/examples/USB_Midi_Test/USB_Midi_Test.ino) for a minimal usage example.