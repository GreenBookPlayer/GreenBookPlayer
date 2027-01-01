# GreenBookPlayer

A CD-i software player for Windows x64. GreenBookPlayer runs original CD-i software without a player BIOS or a separate Digital Video Cartridge firmware file.

**[Download Technology Preview 2 for Windows x64](https://github.com/GreenBookPlayer/GreenBookPlayer/releases/download/v0.1.0-preview.2/GreenBookPlayer-0.1.0-preview.2-windows-x64.zip)**

See the [project website](https://greenbookplayer.github.io/) for release information. [Technology Preview 1](https://github.com/GreenBookPlayer/GreenBookPlayer/releases/download/v0.1.0-preview.1/GreenBookPlayer-0.1.0-preview.1-windows-x64.zip) is also available.

These are experimental, unsigned builds for personal testing. Read the [preview licence](LICENSE.txt) before use. You supply your own legally obtained raw CD-i disc image. No games, firmware or system ROMs are included.

## Start the player

Extract the entire ZIP into a folder. With Preview 2, double-click `GreenBookPlayer.exe` and drop a raw CD-i disc image into the start window. The default is 50 Hz. Select 60 Hz before dropping the image if your title needs it.

With Preview 1, keep `SDL3.dll` next to `GreenBookPlayer.exe`. Both previews can be started from PowerShell in the extracted folder. Replace the example path with your raw 2352-byte sector image.

```powershell
.\GreenBookPlayer.exe "C:\Games\disc.bin" 50Hz --preview
```

With Preview 1, keep `--preview` to open the player window. Use `60Hz` for a 60 Hz title and press Escape to close the player.

Use `--scale 1` through `--scale 4` to change the initial window size. The default is 2. Add `--volatile-nvram` for a session without persistent saves. Preview 1 and Preview 2 require separate NV-RAM files. Back up your saves before switching versions.

## What to try

The developer has run *The 7th Guest* on Windows. Some scene changes may briefly show a black screen. Is the timing similar on an original player? Please mention the exact transition and its approximate duration. See [compatibility](COMPATIBILITY.md).

[Report a problem](https://github.com/GreenBookPlayer/GreenBookPlayer/issues/new/choose) or [discuss your results](https://github.com/GreenBookPlayer/GreenBookPlayer/discussions). Remove personal paths and account names from logs. Do not upload games, BIOS files, firmware or save files.

## About this repository

This repository hosts public builds and documentation. GitHub's automatic source archives contain the release documentation only. Download the Windows x64 ZIP linked above.

[Release history](CHANGELOG.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)

An independent project by GreenBookPlayer Project. Not affiliated with or endorsed by Philips.
