Before we start make sure you have the following installed and/or setup:

- A development board with a ESP32 chip, any board should be fine as long as it has the original ESP32 chip and **not** one of the newer iterations(e.g. ESP32-S2)
- A PN532 NFC Module
  - This needs to use the SPI protocol
    - If you use the popular red module, there should be a [DIP Switch](https://en.wikipedia.org/wiki/DIP_switch) on it and a small table to the side that indicates the switches states for each protocol, for SPI this should be 0 and 1 which means left ⬅️ switch down ⬇️ and right ➡️ switch up ⬆️
  - **Please be aware** that some clones of this modules have cheap components that are going to cause issues of instability and signal range
- PlatformIO, you can find info regarding installation & setup [here](https://platformio.org/install/cli)
  - Recommend going the [PlatformIO IDE](https://docs.platformio.org/en/latest/integration/ide/vscode.html#installation) route since using the terminal is not for the faint of heart, PlatformIO IDE is an extension for VSCode which is a text editor/IDE with a graphical interface
  - PlatformIO IDE integrates with VSCode's toolbar by providing easy to access buttons for all main operations among which are Build, Upload and Serial Port Monitor, see [here](https://docs.platformio.org/en/latest/integration/ide/vscode.html#platformio-toolbar) for more