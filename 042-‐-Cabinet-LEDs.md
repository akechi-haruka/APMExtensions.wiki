> [!IMPORTANT]
> This is only for use on real cabinets with LED setups that are not the original APMv3 setup.

> [!TIP]
> Instead of an official LED board, you can also use an Arduino
with [SuperMonkeyLEDs](https://github.com/akechi-haruka/SuperMonkeyLEDs).

1. Open `Apmv3System_Data\GeneralSetting.json` and change `portNumber` to the COM port number that your LED board uses.
2. If using SuperMonkeyLEDs:
    1. Download the latest version of [Sega835Cmd-latest.zip](https://github.com/akechi-haruka/SEGA835Lib/releases) and
       place all the files in your launcher directory.
    2. In `launch.bat`, add following line before `inject -d -k apm3hook.dll APMV3System`\[...\]:
   ```
   sega835cmd led --monkey-reset --set-monkey-channels Green,Red,Blue --set-monkey-translation <translationtable> 255,255,255
   ```
    3. Replace `<translationtable>` with a comma-seperated list of LED mappings. The mappings are as following:
        * LED TOP: 16-21
        * LED CENTER: 0-2 + 13-15
        * LED BOTTOM: 3-12
        * For example, 49 LEDs wrapping counter-clockwise around the monitor, starting bottom right corner would be:
          `3,3,4,5,6,7,8,9,10,11,12,12,16,16,17,17,18,18,18,19,19,20,20,21,21,0,0,0,1,1,1,2,2,2,2,2,13,13,13,13,14,14,14,14,15,15,15,15`