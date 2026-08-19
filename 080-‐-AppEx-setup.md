AppEx (`AppEx\config.json`) allows you to configure features provided by APMExtensions for specific games.

# Guide

1. Create a folder named `AppEx` depending on the game type.
    * If it is an APM game (game.bat inside the App folder), place `AppEx` inside the App folder.
    * If it is a non-APM game (game.bat inside the game directory itself, next to `app.json`/`icon.png` etc.), place
      `AppEx` next to `app.json`
2. Create a file named `config.json` inside `AppEx` with the following content:

```json
{
  "version": 1,
  "exit": {
    "kill": false,
    "kill_process_name_list": [
      "dummy.exe"
    ]
  }
}
```

* `version`: currently always 1
* `exit`: Settings for closing the game
    * `kill`: Allow exiting the game by "killing" the game process (equivalent to ending it in Task Manager)
    * `kill_process_name_list`: The names of all processes that should be terminated when "Exit Game" is pressed.

> [!TIP]
> Guide configuration was moved to a dedicated file, see [Adding or creating in-game guides](081---In---game-guides).
