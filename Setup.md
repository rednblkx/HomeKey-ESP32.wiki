I'll start this off by mentioning that the project does not currently implement a web interface(though it is in the works) and so the code will need to be compiled locally to embed the configuration values for MQTT and others, and will try to make this as straightforward as i can.

## 1. Configuration

Before we get to compile the code, we need to modify the [`config.h`](https://github.com/rednblkx/HomeKey-ESP32/blob/24728a53fc3e0e8b121b98e50d5f3477f632138d/src/config.h) file located in the [`src`](https://github.com/rednblkx/HomeKey-ESP32/tree/24728a53fc3e0e8b121b98e50d5f3477f632138d/src) folder.

The file should look like this

```cpp
#define MQTT_HOST "0.0.0.0" //IP adress of mqtt broker
#define MQTT_PORT 1883 //Port of mqtt broker
#define MQTT_CLIENTID "homekey_mqtt" //client-id to connect to mqtt broker
#define MQTT_USERNAME "username"  //username to connect to mqtt broker
#define MQTT_PASSWORD "password"  //password to connect to mqtt broker
#define MQTT_AUTH_TOPIC "topic/auth" // MQTT Topic for publishing HomeKey authentication data or RFID UID
#define MQTT_SET_STATE_TOPIC "topic/set_state" // MQTT Control Topic for the HomeKit lock state (current and target)
#define MQTT_SET_TARGET_STATE_TOPIC "topic/set_target_state" // MQTT Control Topic for the HomeKit lock target state
#define MQTT_SET_CURRENT_STATE_TOPIC "topic/set_current_state" // MQTT Control Topic for the HomeKit lock current state
#define MQTT_STATE_TOPIC "topic/state" // MQTT Topic for publishing the HomeKit lock target state
#define HK_CODE "46637726"  //code used for homekit setup
#define LED_PIN 2 //status led pin, built in is pin 2
#define OTA_PWD "homespan-ota" //custom password for ota
#define NAME "HK Lock" //Device name
#define DISCOVERY "1" //Enable or disable discovery for home assistant tags functionality, set to "1" to enable.
#define CONTROL_PIN 26 // GPIO Pin for a Configuration Mode button (more info on https://github.com/HomeSpan/HomeSpan/blob/master/docs/UserGuide.md#device-configuration-mode)
```

You can see that each line has a comment(//) providing an explanation for what the value is for.

Each line is composed like so

```cpp
#define MQTT_HOST "0.0.0.0"
/*  ^        ^        ^
    |        |        |
 Keyword    Name    Value
*/
```
What we need to do is amend the value by replacing the text enclosed in `""` like so

```cpp
#define MQTT_HOST "10.0.0.28"
```
For the values without quotes just replace the value.

## 2. Compiling

Believe it or not but this is actually the easiest step 😁.

If you are using `PlatformIO IDE` which is the VSCode extension of PlatformIO, all you need to do is the following:

1. Open the Folder in VSCode
2. Wait for PlatformIO to finish configuring the project, you should see a notification on the bottom right of the window with the progress
  - If it feels like it's taking forever, don't worry, it's not frozen or something, git is just slow at downloading sometimes for some of the dependencies for some reason
3. Click the upload button located at the bottom of the window, it's the one with a right arrow ➡️

![image](https://github.com/rednblkx/HomeKey-ESP32/assets/29458132/02018659-8a0a-45a0-8f61-9384b9aa1aa3)

4. A panel will open on the bottom of VSCode and the compilation should now start.
5. Make yourself a cup of coffee ☕ 🙂, walk the dog 🐶 as this will take a minute depending on the processing power of your system 

If everything went well you should see ${{\color{green}{\textsf{SUCCESS}}}}\$.


