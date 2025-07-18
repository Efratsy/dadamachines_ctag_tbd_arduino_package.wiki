## CTAG_SPI_IPC

The `CTAG_SPI_IPC` library enables robust communication between two microcontrollers via SPI, using a custom packet format with length and CRC8 checksum. It is designed for scenarios where two processors share work in real time, such as offloading audio tasks from a main controller.

### Project Use: RP2040 Master ↔ ESP32 Slave

In the context of the **CTAG TBD Desktop**, the RP2040 acts as the **master**, managing MIDI and user interface logic, while the **ESP32** operates as the **slave**, handling real-time audio processing. Communication is established via a high-speed SPI connection.

---

### Master Mode (RP2040)

Use this mode on the **RP2040** to send messages or control signals to the ESP32 audio processor.

#### SPI Wiring (Example)

- `MOSI`, `MISO`, `SCK`, and `CS` connected between RP2040 and ESP32
- Shared GND

#### Initialization

```cpp
#include <CTAG_SPI_IPC.h>

void setup() {
  CTAG_SPI_IPC::beginMaster(/* csPin = */ 10); // Adapt pin to your wiring
}
```

#### Sending Data

```cpp
uint8_t buffer[] = { 0x01, 0x02, 0x03 };
CTAG_SPI_IPC::send(buffer, sizeof(buffer));
```

---

### Slave Mode (ESP32)

On the ESP32, this mode receives and processes data packets sent from the RP2040. The ESP32 must configure the SPI slave using dedicated GPIOs and a receive callback.

#### Initialization (Interrupt-Based)

```cpp
#include <CTAG_SPI_IPC.h>

void myCallback(const uint8_t* data, size_t len) {
  Serial.print("Received: ");
  for (size_t i = 0; i < len; ++i) {
    Serial.print(data[i], HEX);
    Serial.print(" ");
  }
  Serial.println();
}

void setup() {
  Serial.begin(115200);
  CTAG_SPI_IPC::beginSlave(
    /* sck  = */ 18,
    /* miso = */ 19,
    /* mosi = */ 23,
    /* cs   = */ 5,
    myCallback
  );
}
```

#### Optional: Polling Mode

```cpp
uint8_t buffer[64];
if (CTAG_SPI_IPC::available()) {
  size_t len = CTAG_SPI_IPC::receive(buffer, sizeof(buffer));
  // Handle received data
}
```

---

### Notes

- Max payload size: **61 bytes**
- Frame format: `[0xCA, 0xFE, length, payload..., CRC8]`
- Slave mode on ESP32 uses interrupts and automatic queuing for low-latency transfers
- Ensure that both devices are configured with matching SPI mode and clock settings
---

## Example Sketch

See the [RP2040: SPI_IPC_Master.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_SPI_IPC/examples/SPI_IPC_Master/SPI_IPC_Master.ino) and [ESP32: SPI_IPC_Slave.ino](https://github.com/Efratsy/dadamachines_ctag_tbd_arduino_package/blob/main/libraries/CTAG_SPI_IPC/examples/SPI_IPC_Slave/SPI_IPC_Slave.ino) for a minimal usage example.