# Disc image for R4: Ridge Racer Type 4 for Wii

You need a disc image of **R4: Ridge Racer Type 4 (USA)** (SLUS-00797), made from a disc you own. Copy it into `sd:/wiirevs/rrtype4/` (or `usb1:/wiirevs/rrtype4/`), unzipped: the game doesn't read zip files.

WiiRevs doesn't include or link to any game files. The checksums are here so you can check the image you made.

## Cue and bin

A single data track:

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `R4 - Ridge Racer Type 4 (USA).bin` | 621,421,920 bytes | `1ffb6c27` | `75f0dab5c1f71ba80f3d1e2fefd043f3f2b9ee2e` |

`R4 - Ridge Racer Type 4 (USA).cue` names it:

    FILE "R4 - Ridge Racer Type 4 (USA).bin" BINARY
      TRACK 01 MODE2/2352
        INDEX 01 00:00:00

## Or a CHD

`chdman createcd -i "R4 - Ridge Racer Type 4 (USA).cue" -o "R4 - Ridge Racer Type 4 (USA).chd"` makes a CHD of about 360 MB. Its data SHA-1, which `chdman info` shows, is `6b025bbaaecd4a85ab5bf69d085a4e159dfe89b7`.

## Names

The game looks for `rr4.chd`, `rr4.cue`, `R4 - Ridge Racer Type 4 (USA).chd` and `R4 - Ridge Racer Type 4 (USA).cue`, in that order, then any other `.chd` or `.cue` in the folder. Use the original, unmodified image.
