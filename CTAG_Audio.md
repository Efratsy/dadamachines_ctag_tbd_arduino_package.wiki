# CTAG_Audio

The `CTAG_Audio` library provides a flexible and high-performance audio system for the CTAG TBD Desktop, including codec control and real-time audio generation.

---

## Overview

The library is divided into three parts:

- `CTAG_AudioCodec`: Initializes and configures the TLV320AIC3254 audio codec via I2C
- `CTAG_AudioSource`: An abstract base class for defining audio generators (VCOs, samplers, synths)
- `CTAG_AudioEngine`: Manages I²S streaming and pulls data from the selected `AudioSource`

---

## Getting Started

### 1. Include the Library

```cpp
#include <CTAG_Audio.h>
```

### 2. Initialize the Codec

```cpp
CTAG_AudioCodec codec;

void setup() {
  codec.begin(17, 18); // SDA, SCL
  codec.setHeadphoneVolume(100); // optional
}
```

### 3. Select an Audio Source

You must define a class that implements `CTAG_AudioSource`. For example, a sine oscillator is already provided:

```cpp
CTAG_VCO_Sine sine(44100.0f);
```

Set its parameters:

```cpp
sine.setFrequency(440.0f);
sine.setAmplitude(0.7f);
```

### 4. Start Audio Engine

```cpp
CTAG_AudioEngine::init();
CTAG_AudioEngine::setSource(&sine);
CTAG_AudioEngine::begin(); // Blocks forever
```

---

## Built-in Audio Generators

These are ready-to-use `CTAG_AudioSource` subclasses:

| Class             | Description                                |
|------------------|--------------------------------------------|
| `CTAG_VCO_Sine`  | Sine oscillator with optional vibrato      |
| `CTAG_VCO_Square`| Square wave with pulse-width modulation    |
| `CTAG_VCO_Saw`   | Sawtooth wave with adjustable skew         |
| `CTAG_FMSynth`   | Simple 2-operator FM synthesizer           |

Each class provides `.setFrequency()`, `.setAmplitude()`, and other parameter setters.

---

## Notes

- Audio processing runs on a dedicated thread using blocking `begin()`.
- The codec is configured for 44.1kHz stereo output by default.
- To use external control (buttons, MIDI), combine with other libraries like `CTAG_TRSMIDI`, `CTAG_ExtensionBoard`, or `CTAG_Button`.

---

## Example Sketch

See the [SimpleSynth.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_Audio/examples/SimpleSynth/SimpleSynth.ino) for a minimal usage example.
