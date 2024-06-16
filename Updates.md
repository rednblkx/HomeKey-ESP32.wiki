## Flashing

When updating is recommended to do it via OTA as that implies some checks and hopefully prevent some uneventful things, however, if you still want to update over USB you can use the command `python esptool.py write_flash 0x20000 <firmware.bin> 0x200000 <firmware.bin> 0x3e0000 <littlefs.bin>`

## Over-The-Air(OTA) Updates

No one likes to have to rip the device from its very well put place just to do a software update for 2 minutes, fortunately, for this reason, the OTA update mechanism exists and allows you to update the device without even leaving your desk.

As the project is currently written on top of the Arduino framework, the OTA mechanism was implemented through [ArduinoOTA](https://github.com/JAndrassy/ArduinoOTA) with the help of the [HomeSpan](https://github.com/HomeSpan/HomeSpan) library that also provides the HomeKit functionality.

### Setup

Starting with version `0.3`, firmware binaries are included with releases and those come in three files as follows:

- `firmware_merged.bin` - this is to be used for flashing with esptool.py
- `firmware_ota.bin` - this is meant for OTA
- `littlefs.bin` - this includes the HTML files for the Web Interface and only needed for OTA updates as a second step after uploading `firmware_ota.bin`

The easiest way to proceed with an over-the-air update is to download the firmware from the [Releases](https://github.com/rednblkx/HomeKey-ESP32/releases) page and use the `espota` tool.

The `espota` tool is available in two versions:

- [Windows executable](https://github.com/espressif/arduino-esp32/raw/master/tools/espota.exe)
- [Python Script](https://github.com/espressif/arduino-esp32/raw/master/tools/espota.py)

Once you acquire `espota`, you can use the following command to upload `firmware_ota.bin`:

- For Windows  `espota.exe -r -i <address_of_device> -a homespan-ota -f <firmware_ota.bin location>`
- Linux/MacOS `python espota.py -r -i <address_of_device> -a homespan-ota -f <firmware_ota.bin location>`

Once the above is finished with success, use again the same command but replace `firmware_ota.bin` with the location of `littlefs.bin` and also add **`-s`** so it knows it's meant for the `spiffs` partition.
