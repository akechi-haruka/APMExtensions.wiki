> [!WARNING]
> This guide is mainly intended for developers at this point, as SegAPI is still in a draft stage.

EXMoney can be used to give eMoneyUI support to non-APM games.

This requires that the game is running some form of SegAPI integration with at least credit insert and card reader
support.

# Setup

1. In your game's `game.bat`, before starting the game, add the following before launching the game:

```bat
start /min EXMoney.exe -s W:\App\segatools.ini W:\app.json
```

2. and the following after:

```bat
taskkill /F /IM EXMoney.exe
```

# Arguments

For a full overview, run `exmoney --help`

```
  --delay                    Waits with launching E-Money UI for the given seconds.

  -v                         Port to the VFD (unused if unset).

  --exe                      (Default: X:\emoneyUI.exe) Path to emoneyUI.exe.

  --exe-args                 Arguments passed to emoneyUI.exe. Has no effect without mods.

  --item-name                Item name used for transactions.

  -g                         SegAPI group ID.

  -d                         SegAPI device ID.

  -p                         (Default: 5364) SegAPI port.

  -b                         (Default: 255.255.255.255) SegAPI broadcast address.

  -k                         Keychip ID sent to the payment server.

  -s                         Path to segatools.ini.

  --silent                   Disable console output.

  --wait-until-block         Wait with E-Money activation until reader gets blocked once.

  --skip-vfd-version-read    Skips attempting to read VFD version data

  --help                     Display this help screen.

  --version                  Display version information.

  AppConfig (pos. 0)         Required. The app.json file of the played game.

  Server (pos. 1)            EXMoney/OpenMoney server address. If not specified no server will be used; infinite money
                             will be available.
```