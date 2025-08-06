# Example Projects

This section highlights two complete example applications built with the dadamachines CTAG TBD Desktop hardware and Extension UI Board.

Each project demonstrates practical use of the provided Arduino hardware package, libraries, and real-time interaction capabilities.

---

## Groovebox Sequencer (RP2040)

A fully interactive 16-step MIDI sequencer that demonstrates real-time control, dual-core coordination, and support for both USB and TRS MIDI output.

### Features

- 16-step pattern sequencer
- Visual step indication using 16 addressable LEDs
- Real-time parameter control via 4 potentiometers:
  - Tempo (BPM)
  - Note (Pitch)
  - Velocity
  - Gate Length
- Live toggle of step activation via 16 buttons
- Output via:
  - USB MIDI (host mode) *(Adafruit TinyUSB Host)*
  - TRS MIDI (UART Serial2)

### Required Hardware

- CTAG TBD Desktop (RP2040)
- Extension UI Board (16 buttons + LEDs, 4 pots)

### Source File

[CTAG_Groovebox_Sequencer.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/tree/main/hardware/rp2040/libraries/CTAG_Examples/examples/CTAG_Groovebox_Sequencer/CTAG_Groovebox_Sequencer.ino)

### Demo Videos

- [CTAG TBD Groovebox Sequencer TRS MIDI – Demo Video](https://youtu.be/a8vQjtcWq00)
- [CTAG TBD Groovebox Sequencer USB MIDI – Demo Video](https://youtu.be/aMl7x4XkjIw)


---

## Dual-Core Sound Machine (RP2040 + ESP32)

A modular synthesizer using two microcontrollers:  
- RP2040 as UI Controller  
- ESP32 as Audio Engine

### Features

- UI on RP2040:
  - Reads 16 buttons + 4 potentiometers + encoder
  - Renders OLED display and 16 status LEDs
  - Sends UI data to ESP32 via SPI (60Hz)

- Audio Engine on ESP32:
  - Receives SPI packets
  - Generates 4 different audio synth voices
  - Streams real-time audio via I²S + TLV320 codec

### Synth Voice Modes

1. Sine with vibrato LFO  
2. Square with PWM modulation  
3. Saw with skew control  
4. Triangle with envelope shaping  

### Required Hardware

- CTAG TBD Desktop (RP2040)
- Extension UI Board
- ESP32 Audio Daughterboard with TLV320AIC3254 codec

### Source Files

- **Controller (RP2040):**  
  [RP2040_SoundMachine_Controller.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/tree/main/hardware/rp2040/libraries/CTAG_Examples/examples/RP2040_SoundMachine_Controller/RP2040_SoundMachine_Controller.ino)

- **Audio Engine (ESP32):**  
  [ESP32_SoundMachine_AudioEngine.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/hardware/esp32/libraries/CTAG_Examples/examples/ESP32_SoundMachine_AudioEngine/ESP32_SoundMachine_AudioEngine.ino)

### Demo Video

-  [CTAG TBD SoundMachine – Demo Video](https://www.youtube.com/watch?v=uanLRjWEnyI)
-  [CTAG TBD SoundMachine – Demo Video (Better Audio)](https://youtu.be/6ekbauhtEHM)


---

## More to Come

Additional examples and demos are planned for future releases. Contributions welcome!
