Setting up non-SEGA games

# Extra Requirements

None.

# Guide

1. Follow all steps in the [guide for APM games](010-‐-APM-only)
    * Instead of doing the step "Set up your games", continue here.
2. Open `Apmv3System_Data\GeneralSetting.json` and change `imageRootPath` to the same path as previously specified in
   segatools' `[vfs] option` setting.
3. In the game directory, create a directory consisting out of two letters which are not "X", followed by `10`. Example:
   `AA10`
4. Copy all your game's data in a subdirectory inside the game ID directory named `App`.
5. Create a blank file in the game directory named `dummy.opt`.
6. Create a 512x512 PNG image named `icon.png`.
    * This will be displayed in the APM menu.
7. Create or place a video file of any format named `movie.wmv`.
    * This will be displayed in the APM menu when idle. The first frame will be displayed when starting the game.
    * The video doesn't have to be in wmv format, just the file extension must be named that.
    * Usually you can find PV's for SEGA arcade games on video platforms.
    * If this is not desired, you still need to place a blank/black valid video file. You may use the file located in
      `UtilityGames\Shutdown`.
8. Create a file named `app.json` with the following content. Fill in the values as you desire:

```
{
	"aime" : false,
	"titleName": "GAME NAME",
	"subGameId": "SDXX",
	"emoney": {
		"enable": false,
		"paseli": false,
		"sound": false,
		"credits": []
	},
	"ui": {
		"entry_icons":{"direction":0,"position":{"position":0,"margin":{"x":0,"y":0}}},
		"main_window":{"position":{"position":0,"margin":{"x":0,"y":0}}}
	},
	"gamepad": {
		"enable": true,
		"merge": false
	}
}
```

* `subGameId` must be set to any two letters, and then the two letters from the directory name, for example `ZZAA`, if
  the directory is named `AA10`
* Any other settings aside game name will have no effect as EMoneyUI is not used.
    * For advanced setup, which require tools to support it, see [EXMoney](082-‐-EXMoney).

9. Create a file named `game.bat`, with content similar to this:

```bat
taskkill /F /IM amdaemon.exe
taskkill /F /IM Apmv3System.exe

start X:\emoneyUI.exe

cd /d %~dp0
cd App

spice.exe -p ... -card0 ...

taskkill /F /IM emoneyUI.exe
```

* Make sure the game executable exists.
* Change paths if you have adjusted them.
* To make the "Exit Game" button work, see [Configuring extra features (AppEx)](080-‐-AppEx-setup).
