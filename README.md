# SimplySmart for Home Assistant

Use your SimplySmart lights in Home Assistant: on and off, brightness and effects. Control stays on your home network and needs no cloud account.

**This is a test version, by invitation only. It is not ready for general use yet.**

## What you need

- SimplySmart lights that already work in the SimplySmart app on your phone
- Home Assistant OS, on the same home network as the lights

## Set it up

1. In Home Assistant, open **Settings**, then **Apps**, then **Install app**.
2. Install **Mosquitto broker** and press **Start**.
3. Open **Settings**, then **Devices & services**. If **MQTT** is offered, press **Add** and confirm.
4. Go back to the app store. Open the menu with three dots, choose **Repositories**, and add `https://github.com/mOneThree/simplysmart-home-assistant`.
5. Install **SimplySmart Porta** and press **Start**.
6. Open **SimplySmart** in the side bar and add your lights. The steps are on the page.

The full guide is in the app's **Documentation** tab, and [here](porta/DOCS.md).
