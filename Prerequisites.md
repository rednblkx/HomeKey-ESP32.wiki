## 1. Hardware

> [!IMPORTANT]
> Make sure to use a stable power supply, avoid using a Macbook as they generally don’t supply enough current and results in unexpected behavior of the ESP32 and/or PN532.

> [!TIP]
> Recommend soldering the wires as the DuPont connectors may cause connectivity issues

Make sure you have the following ready:

- A development board with an ESP32 chip, any board should be fine as long as it has an ESP32, ESP32-C3 chip

- A PN532 NFC Module
  - The SPI protocol needs to be used
    - For the red board from Elechouse(or clones), there should be a [DIP Switch](https://en.wikipedia.org/wiki/DIP_switch) on it and a small table to the side that indicates the switches states for each protocol, for SPI this should be 0 and 1 which means left ⬅️ switch down ⬇️ and right ➡️ switch up ⬆️
  - Avoid using long wires between the PN532 and ESP32 or you’ll run into stability issues or connectivity issues

> [!TIP]
> There are some custom PCB boards designed by the community that incorporate an ESP32 and a PN532
>
> - [@lollokara](https://github.com/lollokara) did a really nice one with an external NFC antenna(sourced separately), RGB LED and 48V input(alongside USB-C), files can be found [here](https://github.com/lollokara/HomeKey-ESP32-PCB) and is available to be ordered from PCBWay [here](https://www.pcbway.com/project/shareproject/ESP32_Homekey_77a119d7.html)(leave options as they are, just go to checkout), though it is a bit pricey (~€70) since it’s being manufactured on demand by PCBWay.
>
> - [@darkside9009](https://github.com/darkside9009) made one with an integrated NFC antenna, it's not open-source, but the board can be ordered from Amazon [here](https://amzn.eu/d/2nCcl1v)
> 
> BEAR IN MIND: I don’t have any kind of affiliation with the aforementioned products nor with their creators, I just wish to showcase the community’s efforts.

> [!NOTE]
> Most PN532 boards that you find online will either have low quality components and/or straight up non-genuine IC, see [Buyer’s Guide](#11-buyers-guide) below

### 1.1 Buyer’s guide

> [!IMPORTANT]
> Information given here won’t guarantee that what you bought will be 100% without issues but hopefully will at least get you on the right path for a better part.
>
> If you choose to buy from AliExpress, make sure to check the reviews and photos from customers as some vendors post photos that don’t reflect reality.

While it would be easier to post some links where to buy, things can change, product might get delisted, go out of stock or the vendor might change the supplier to a lower quality one, therefore I believe it would best if you know how to choose the better part from the vast choices there are.

#### 1.1.1 PN532

> [!IMPORTANT]
> It should be known that all boards that cost around 4-5€ or under are using non-genuine IC, the PN532 IC alone costs around 5€ and we still have the other things to account for, even with bulk discount it wouldn’t be economically viable, but hopefully this helps you pick the better clone.

<img src="https://github.com/user-attachments/assets/4baf5b20-a3ff-4b02-a98e-43b1f58cb240" width="256"/>

> [!WARNING]
> You’ll mostly find boards with these two black components, they are ferrite beads, those are still inductors but they have different properties, are used in other types of circuits and are not suited to be used in impedance matching which results in an inefficient antenna.

While shopping for a PN532, check the pictures to see if it has these two blueish components, those are wire-wound inductors that are used for impedance matching, essential for an efficient power transfer to the antenna.

<img src="https://github.com/user-attachments/assets/6d719e24-8064-4943-aa43-f31ebe576ddc" width="256"/>

> [!NOTE]
> These boards might still use low quality components but should have a range of about 3-4cm and be slightly more reliable.

##### Elechouse

You also have the option to buy from Elechouse, they have quality stuff but it’s more pricey.

Elechouse is the original designer for the red boards you see everywhere as the schematic and board drawing for their PN532 NFC RFID MODULE V3 is public but they no longer sell it instead they released the V4.

You can find the PN532 NFC RFID MODULE V4 only on their official website [here](https://www.elechouse.com/product/pn532-nfc-rfid-module-v4/)

#### 1.1.2 ESP32

Generally any board you get should be fine, however, it is worth noting that most have non-genuine modules (the little board with metal casing) and some have cheap flash chips with low flash endurance which leads to a shorter lifespan. Unfortunately there is no real way of telling which is the better clone.

Typically genuine modules will have “ESPRESSIF” etched on the metal casing along with their logo(though wouldn’t rely on it), however, as with the PN532, you might encounter vendors that are not posting representative pictures. Make sure to check the reviews.

> [!TIP]
> Genuine development boards can be ordered from any of the major distributors like [Mouser](https://eu.mouser.com/c/rf-wireless/rf-wireless-development-tools/?b=Espressif%20Systems) or [Digikey](https://www.digikey.ro/en/products/filter/evaluation-boards/rf-rfid-wireless-evaluation-boards/1165?s=N4IgjCBcpgnAHLKoDGUBmBDANgZwKYA0IA9lANogAMIAugL7EC0ALMiGpFnkaRSADYArAGZYSYmCkiWIkMVgCwAdgnhpLAEzzwVWJpFCdsFlU1GG9ekA)

## 2. NFC Module Wiring

> [!WARNING]
> Both the ESP32 and the PN532 have to be using the same power supply otherwise they won’t be able to communicate.

> [!TIP]
> The GPIO pins used for the PN532 can be changed from WebUI (see [Misc - PN532](https://github.com/rednblkx/HomeKey-ESP32/wiki/Configuration#143-pn532))

The default pinout is the one defined in [Arduino-ESP32](https://github.com/espressif/arduino-esp32/tree/master) and differs depending on the chip variant. You can find below the pins used on each variant. 

Default pinout for the [ESP32 variant](https://github.com/espressif/arduino-esp32/blob/master/variants/esp32/pins_arduino.h):

| ESP32 Pin   | <-> | PN532 Pin |
| ----------- | --- | --------- |
|   VCC/3V3   | <-> |    VCC*   |
|     GND     | <-> |    GND    |
|    GPIO18   | <-> |    SCK    |
|    GPIO19   | <-> |    MISO   |
|    GPIO23   | <-> |    MOSI   |
|    GPIO5    | <-> |    SS     |

Default pinout for the [ESP32-C3 variant](https://github.com/espressif/arduino-esp32/blob/master/variants/esp32c3/pins_arduino.h):

| ESP32-C3 Pin | <-> | PN532 Pin |
| -----------  | --- | --------- |
|   VCC/3V3    | <-> |    VCC*   |
|     GND      | <-> |    GND    |
|    GPIO4     | <-> |    SCK    |
|    GPIO5     | <-> |    MISO   |
|    GPIO6     | <-> |    MOSI   |
|    GPIO7     | <-> |    SS     |

Default pinout for the [ESP32-S3 variant](https://github.com/espressif/arduino-esp32/blob/master/variants/esp32s3/pins_arduino.h):

| ESP32-S3 Pin | <-> | PN532 Pin |
| -----------  | --- | --------- |
|   VCC/3V3    | <-> |    VCC*   |
|     GND      | <-> |    GND    |
|    GPIO12    | <-> |    SCK    |
|    GPIO13    | <-> |    MISO   |
|    GPIO11    | <-> |    MOSI   |
|    GPIO10    | <-> |    SS     |

### 2.1 Community PCB Boards

**1. [@lollokara](https://github.com/lollokara)'s [board](https://github.com/lollokara/HomeKey-ESP32-PCB) (ESP32-C3)**

![image](https://github.com/user-attachments/assets/0f31cf62-6f79-4389-82e6-f99bc1e6b8e5)

GPIO Pins used for the NFC Chip (to be assigned in the WebUI):

- SS: GPIO7
- SCK: GPIO4
- MISO: GPIO5
- MOSI: GPIO6