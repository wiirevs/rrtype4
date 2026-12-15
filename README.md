# R4: Ridge Racer Type 4 for Wii

R4: Ridge Racer Type 4 (Namco, 1999, PlayStation), ported to the Nintendo Wii by [WiiRevs](https://wiirevs.com).

This is a native port, not an emulator: the game's own program runs as native Wii code, with one-player races at 60 frames a second.

## Download

Get `rrtype4.zip` from [Releases](../../releases/latest).

## Bring your own disc

WiiRevs doesn't include or link to any game files. You need a disc image of R4: Ridge Racer Type 4 (USA), made from a disc you own. [ROMS.md](ROMS.md) lists it with its checksums.

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `rrtype4.zip` to the root of the SD card. That gives you `apps/rrtype4/` and `wiirevs/rrtype4/`.
3. Copy your disc image into `sd:/wiirevs/rrtype4/`: the `.cue` with its `.bin`, or a CHD of it.
4. Start Ridge Racer Type 4 from the Homebrew Channel.

No room on the card? The game's folder can go on a USB drive instead, as `usb1:/wiirevs/rrtype4/` (the app stays on the SD card). When both have it, the SD card's is used.

If the disc image is missing or isn't this game, the game says so when it starts.

## Controls

| | Wii Remote sideways | Wii Remote + Nunchuk | Classic / Pro Controller | GameCube |
|---|---|---|---|---|
| Steer | D-pad | Stick or D-pad | Left stick or D-pad | Stick or D-pad |
| Circle | 2 | A | A | A |
| Cross | 1 | B | B | B |
| Square | A | C | Y | Y |
| Triangle | B | Z | X | X |
| L1 / R1 | | 1 / 2 | L / R | L / R |
| L2 / R2 | | | ZL / ZR | - / Z |
| Start / Select | + / - | + / - | + / - | Start / - |

In a race on a Classic, Pro or GameCube controller the right stick also accelerates (up) and brakes (down). For analog pedals on a Classic Controller's L and R, choose neGcon under Controls > Controller.

HOME (Z+Start on the GameCube controller) opens the menu: controller, rumble, video, sound. Quit returns to the Homebrew Channel.

For two players, choose VS battle for a split-screen race: player 2 is Wii Remote 2 or the GameCube controller in port 2.

Memory card saves are kept in the game's folder.

## HD HUD

The zip includes high-resolution redraws of the race HUD by [Kuid0us](https://github.com/Kuid0us/T4HDHUD). They are used at 480p; turn them on or off under Video > HD HUD.

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Ridge Racer is a trademark of Bandai Namco Entertainment. PlayStation is a trademark of Sony Interactive Entertainment. Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by any of them.
