# Dual-Core Programming on CTAG TBD Desktop

This document explains how to leverage the dual-core capabilities of the CTAG TBD Desktop hardware using RP2040 or ESP32 microcontrollers. Depending on your selected board in the Arduino IDE, you can run independent tasks on both cores to parallelize audio, UI, and control logic.

---

## RP2040 – `loop()` and `loop1()`

The RP2040 has two symmetrical cores. When using the [arduino-pico](https://github.com/earlephilhower/arduino-pico) core by Earle Philhower (integrated into this package), dual-core support is natively provided via the following pattern:

```cpp
void setup() {
  // Setup for both cores
}

void loop() {
  // Code running on core 0
}

void loop1() {
  // Code running on core 1
}
```

- `loop()` runs on **core 0**
- `loop1()` runs on **core 1**

You do not need to create threads or tasks manually — the Arduino core will automatically run `loop1()` on the second core if it is defined.

> **Tip:** Synchronize communication between cores using queues or semaphores where needed.

---

## ESP32 – `xTaskCreatePinnedToCore()`

The ESP32 uses a FreeRTOS-based task scheduler. Unlike the RP2040, there is no `loop1()` – you must explicitly create tasks and pin them to a core:

```cpp
void Task1(void* pvParameters) {
  while (true) {
    // Code to run on Core 0
    vTaskDelay(1);
  }
}

void Task2(void* pvParameters) {
  while (true) {
    // Code to run on Core 1
    vTaskDelay(1);
  }
}

void setup() {
  xTaskCreatePinnedToCore(Task1, "Core0Task", 4096, NULL, 1, NULL, 0);
  xTaskCreatePinnedToCore(Task2, "Core1Task", 4096, NULL, 1, NULL, 1);
}

void loop() {
  // Optional: runs on core 1 by default
}
```

- `xTaskCreatePinnedToCore()` lets you choose which task runs on which core:
  - `0` = core 0
  - `1` = core 1

This approach is more flexible but requires careful task and memory management. Avoid tight loops without `vTaskDelay()`.

---

## Design Notes for CTAG TBD Desktop

- On **RP2040**, tasks such as the SPI connection to the ESP32 usually run in `loop()` (Core 0), and UI/control logic in `loop1()` (Core 1).
- On **ESP32**, audio tasks should be pinned to **Core 1**, which is typically reserved for high-priority processing, while UI can run on Core 0.
- Use FreeRTOS queues or semaphores for communication between tasks on the ESP32.

---
