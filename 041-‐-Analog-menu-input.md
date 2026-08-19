> [!IMPORTANT]
> This is only for use on real cabinets with IO4 setups that are not the original APMv3 setup and use analog input for
the control stick instead of button input (ex. F/GO Arcade).

1. Run the launcher once via `launch.bat` and exit it. This will create a config file at
   `BepInEx\config\eu.haruka.gmg.apm.fixes.cfg`.
2. Open the file and set `Use Analog instead of buttons` to `true`.
3. Download [this config file](https://gist.github.com/akechi-haruka/902c59511078269dbb132687e6e5cb2b), save it as
   `common.json` and overwrite the existing one in `daemon_config`.
4. Edit the bit indexes depending on your IO4 board. The given file was made for FGO wiring.