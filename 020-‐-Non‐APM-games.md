Setting up non-APM SEGA games

# Extra Requirements

* The correct segatools version for any game you want to run.

# Guide

1. Follow all steps in the [guide for APM games](010-‐-APM-only)
    * Instead of doing the step "Set up your games", continue here.
2. Open `Apmv3System_Data\GeneralSetting.json` and change `imageRootPath` to the same path as previously specified in
   segatools' `[vfs] option` setting.
3. In the game directory, create a directory based on the last two letters of the game ID.
    * The required directory name are the last two letters of the game ID, then append `10`. For example, for the game
      "Chrono Regalia", which has a game ID of `SDEC`, your directory name is `EC10`.
    * You can find the game ID in your game's .app file name, or by looking it up on the internet.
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
	"aime" : true,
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

* `subGameId` must be set to the game ID of the game you are launching
* The `emoney` section should be left disabled, as non-APM games have their own e-money implementation.
* `ui`
    * `entry_icons`: Sets the position for the utility icons (volume, e-money, etc.)
        * `direction`: 0 for horizontal, 1 for vertical
        * `position`:
            * 0: bottom left
            * 1: bottom center
            * 2: bottom right
            * 3: middle left
            * 4: middle right
            * 5: upper left
            * 6: upper center
            * 7: upper right
        * `margin`: extra pixels added to the side
    * `main_window`:
        * `position`:
            * 0: bottom left
            * 1: bottom center
            * 2: bottom right
            * 3: middle left
            * 4: middle right
            * 5: upper left
            * 6: upper center
            * 7: upper right
        * `margin`: extra pixels added to the side
* `gamepad`
    * `enable` allows controller input to be previewed in the EMoney window. Please note that game specific input must
      be provided by the game itself. APM input and configuration will not work.
    * `merge` has no effect.

9. Create a file named `game.bat`, with content similar to this:

```bat
taskkill /F /IM amdaemon.exe
taskkill /F /IM Apmv3System.exe

cd /d C:\apm\EXMoney
start /min EXMoney.exe -s W:\App\segatools.ini W:\app.json

cd /d %~dp0
cd App

call launch.bat

taskkill /F /IM amdaemon.exe
taskkill /F /IM emoneyUI.exe
taskkill /F /IM EXMoney.exe
```

* Make sure `launch.bat` exists for your game (segatools has already been installed or other game specific setup
  instructions)
* Change paths if you have adjusted them.
* EXMoney handles the display of the volume, e-money and controller buttons.

> [!WARNING]
> Make sure that you remove the `pause` statement from your games' `launch.bat` files, otherwise nothing will happen
after the game exits.

# Credits and bookkeeping synchronization (optional)

> [!IMPORTANT]
> This requires the game to be using amdaemon.exe/sysfile.dat. (ALLS games, some few Nu games)

It is possible to make the APM menu and games share credit and bookkeeping information (i.e. any credits inserted or
spent in a SEGA game are tracked in the APM menu as well).

First, download the lastest version of [SegaAmFileCmd](https://github.com/akechi-haruka/SegaAMFileLib/releases) and
place all the files in your launcher directory.

Assuming the game's "amfs" directory is set as `amfs`:

In `game.bat`, before `call launch.bat` add:

```bat
copy W:\App\amfs\sysfile.dat W:\App\amfs\sysfile_diff.dat
C:\apm\SegaAMFileCmd.exe sysfile-sync -f 2 C:\apm\amfs\sysfile.dat W:\App\amfs\sysfile.dat File1 NoChange
```

After `call launch.bat` add:

```bat
C:\apm\SegaAMFileCmd.exe sysfile-sync -f 1 -d W:\App\amfs\sysfile_diff.dat C:\apm\amfs\sysfile.dat W:\App\amfs\sysfile.dat File2 DifferentialToFile2
```