# Troubleshooting

## Local matching does not find the other player

* Some games, even if they say "Local Matching", actually use an online matching server.
* SDFU will fail to search for players if there is a problem writing to Y:\.
* In SDGM, a card player cannot match with a non-card player.
* Even if your server emulator or network does not use authentication, each player MUST use a unique keychip ID.
  (`[keychip] id` in segatools.ini)
* Some games (SDFU, SDGM, SDFB and more) have player group, id or play side set in their game test menu instead of
  setting them from the sub-system test menu.

## ERROR 8405/8406 (Too many LAN install servers)

* In segatools.ini, set `[keychip] platformId` to `ACA5` if you are running multiple copies of APMv3 in the same local
  network.

## SDGW is missing background music

* Create an empty directory named `SDGW` in the root of your C:\ drive.

## Audio becomes quiet

* Some games (SDFH, SDFJ) change the volume of the rear audio channels. After running the games, you can run
  `X:\qxChangeSoundVolume.exe -m 100 -c 100` to restore this.

## Audio settings do not work

* Edit `BepInEx\config\eu.haruka.apm.headphone.apm.cfg` and set the correct channels.
* Edit `BepInEx\config\eu.haruka.apm.headphone.emui.cfg` and set the correct channels.
* Edit `BepInEx\config\eu.haruka.apm.exmoneyui.cfg` and set the correct channels.
