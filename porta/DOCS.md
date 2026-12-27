# SimplySmart Porta

## Add your lights

1. On your phone, at home on your Wi-Fi, open SimplySmart and share your lights, so that a code shows on the screen.
2. Take a screenshot of the code and send it to the device on which you use Home Assistant.
3. In Home Assistant, open **SimplySmart** in the side bar and press **Choose a picture of the code**.
4. Your lights appear in Home Assistant after a few seconds.

A code works once and only for 5 minutes. If it takes longer, make a new one. The picture is read on your own device and is not sent anywhere.

## Use them

You find each light under **Settings**, **Devices & services**, **MQTT**. Add it to a dashboard, or use it in automations and scenes, like any other light.

- **Brightness** and on and off work as usual.
- **Effect** offers Steady, Breathing, Flashing and Slow breathing.
- **Blink** makes one light blink, so you can see which one it is.

Names, rooms, Wi-Fi and reset stay in the SimplySmart app. A new name appears in Home Assistant by itself.

## Remove a light

Open **SimplySmart** in the side bar and press **Remove** beside the light. It keeps working in the SimplySmart app.

## If something doesn't work

| What you see | What to do |
|---|---|
| "Home Assistant can't show the lights yet" | Start **Mosquitto broker**, then add **MQTT** under Devices & services |
| "The code was used already or is too old" | Make a new code on your phone |
| "Add this light to your phone first" | Add the light in the SimplySmart app, then come back |
| "It wasn't found on your network" | Check that the light has power. Then try again with its address, under "The light isn't found?" |
| "Busy: three apps are connected" | Close SimplySmart on one phone. The light connects by itself |
| "Can't reach it" | Check the light's power and your Wi-Fi |
| "Removed in the app" | Somebody removed Porta from this light. Add it again with a new code |

## Good to know

- Backups of Home Assistant do not contain the access to your lights. After you restore a backup on another machine, add the lights again.
- Your lights keep working in the SimplySmart app when Home Assistant is off.
