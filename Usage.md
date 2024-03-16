
### The project is exclusively using [MQTT](https://en.wikipedia.org/wiki/MQTT) for updating state and publishing authentication data.
### This also means that you might see the Lock in the Home app "stuck in a loop" if you don't have automations setup to ingest the MQTT data and handle the update of the state.

## 1. HomeKey

HomeKey Authentication data is published to the `MQTT_AUTH_TOPIC` topic upon a successful HomeKey transaction in JSON format with the following data structure:

```yaml
{
  "endpointId": "000000000000", # This is unique per device
  "homekey": true,
  "issuerId": "0000000000000000" # This is unique per Apple ID
}
```

If any other NFC Target is detected(e.g. MiFare Classic Card), data will be published in JSON format to the same `MQTT_AUTH_TOPIC` topic with the `homekey` field will be set to `false` and will have the following data structure:

```yaml
{
  "atqa": "0004",
  "homekey": false,
  "sak": "08",
  "uid": "00000000" # This is the ID of the NFC Tag
}
```

### 2. Lock State

HAP implements a target state architecture, updating the state of a HomeKit entity is achieved as follows:

1. Setting the target state, which is the desired state of the lock and what gives it an "Unlocking" or "Locking" UI cue in the Home app, this occurs when you interact with the lock in the Home App or you can set it manually by publishing the value `0` for `UNLOCK` or `1` for `LOCK` to the `MQTT_SET_TARGET_STATE_TOPIC` topic
2. This is where your automation logic come in play, if your result is "yes lock unlocked/locked" we proceed to the next step
3. Setting the current state, which would be the state that the lock is actually in right now and can only be set by publishing any of the following values to the `MQTT_SET_CURRENT_STATE_TOPIC` topic:
  - 0 - `UNLOCK`
  - 1 - `LOCK`
  - 2 - `JAMMED`
  - 3 - `UNKNOWN`

Alternatively to setting the current and target states separately, you can also set them all at once by publishing the value `0` for `UNLOCK` or `1` for `LOCK` to the `MQTT_SET_STATE_TOPIC` topic. You might have noticed i didn't mentioned the other two states from above and that is because you cannot have a target state `JAMMED` or `UNKNOWN` as that is not a valid value per HAP spec and also who wants their lock to be `JAMMED` 🤨

## 3. Home Assistant Tags

This projects has integration with Home Assistant's [Tags](https://www.home-assistant.io/integrations/tag/) and there's nothing needed from your side for it's configuration as it is all done through MQTT Discovery at boot.

If you look in the Tags section of your Home Assistant instance you should see some (new) tags in the list, assuming that Home Assistant's MQTT integration is configured with the same MQTT broker as the ESP32 and the discovery prefix was not changed from the default `homeassistant`.