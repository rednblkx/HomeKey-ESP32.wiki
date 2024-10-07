## Hardware and Software

> [!IMPORTANT]
> Make sure to use a stable power supply, avoid using a Macbook as they generally don’t supply enough current and results in unexpected behavior of the ESP32 and/or PN532.

Make sure you have the following installed and/or setup:

- A development board with an ESP32 chip, any board should be fine as long as it has an ESP32, ESP32-C3, ESP32-S2 or ESP32-S3 chip

- A PN532 NFC Module
  - The SPI protocol needs to be used
    - Avoid using long wires between the PN532 and ESP32 or you’ll run into stability issues or connectivity issues
    - For the red board from Elechouse(or clones), there should be a [DIP Switch](https://en.wikipedia.org/wiki/DIP_switch) on it and a small table to the side that indicates the switches states for each protocol, for SPI this should be 0 and 1 which means left ⬅️ switch down ⬇️ and right ➡️ switch up ⬆️

> [!NOTE]
> Most PN532 boards that you find online will either have cheap capacitors that causes unstable RF connection and low signal range or either straight up a fake PN532 IC.
>
> Trying to find a good vendor that ships worldwide, will update once available. If you can provide this, please contact me.

## NFC Module Wiring

> [!WARNING]
> Both the ESP32 and the PN532 have to be using the same power supply otherwise they won’t be able to communicate.

The project follows the Arduino default pinour for the SPI protocol which is the following:

| ESP32 Pin   | <-> | PN532 Pin |
| ----------- | --- | --------- |
|     VCC/3V3 | <-> |    VCC*   |
|     GND     | <-> |    GND    |
|    GPIO18   | <-> |    SCK    |
|    GPIO19   | <-> |    MISO   |
|    GPIO23   | <-> |    MOSI   |
|    GPIO5    | <-> |    SS     |

### Examples

**1. MH-ET D1 Mini (ESP32)**

Related SPI pins are located here

![image](https://github.com/rednblkx/HomeKey-ESP32/assets/29458132/faf15980-eefb-4b82-a4a3-d5d85053c74e)

**2. ESP32-C3-DevKitM-1 (ESP32-C3)**

Related SPI Pins are

- SS: GPIO7
- SCK: GPIO4
- MISO: GPIO5
- MOSI: GPIO6

![c3](https://docs.espressif.com/projects/esp-dev-kits/en/latest/_images/esp32-c3-devkitm-1-v1-pinout.png)