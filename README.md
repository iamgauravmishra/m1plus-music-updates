# M1+ Music Navidrome firmware updates

This repository hosts firmware releases for the Shanling M1 Plus. Download `update.bin` and
`SHA256SUMS` from [Releases](https://github.com/iamgauravmishra/m1plus-music-updates/releases),
verify the checksum, and install using the player's System Update menu.

The [user guide (PDF)](https://github.com/iamgauravmishra/m1plus-music-updates/releases/latest/download/M1Plus-Music-User-Guide.pdf)
covers installing, updating, the features and going back to the official firmware.

This work is based on [imfing/m1plus-music](https://github.com/imfing/m1plus-music). Thanks to
imfing and all upstream contributors.

## What this edition adds over M1+ Music 1.13.0

M1+ Music Navidrome keeps everything from [M1+ Music](https://github.com/imfing/m1plus-music) 1.13.0 and adds:

| Area | Added in this edition |
|---|---|
| Home | Continue cards, Album of the Day, Your Mixes, up to 18 pins, Your Months postcards, covers that grow into their pages |
| Sound and meters | Signal Path with a Bit-Perfect verdict, four VU Meter faces, peak hold, DR from tags |
| Line Out | A Line Out switch in Settings, Line Out Level, protection when a plug changes, a red Very loud warning |
| Equalizer | 10-Band picker with recent presets, All Presets with search, Preamp, a level-matched compare, a clipping warning |
| Lighting | Follow Cover, Follow Accent, 13 Dynamic themes (6 before), 17 VU Light styles, lighting reminders |
| Motion and gestures | Levels that slide in, a Back that follows your finger, a phone-like list glide to turn on, key ripples, a tonearm you drag to seek |
| Playback and library | Previous Queue, an album-end card, Radio Station Info and name tiles, learning from skips, Sleep Timer End of Track / Album |
| Navidrome | The next songs fetched ahead, Instant Mix and Shuffle All, Download All, lyrics for streams, smooth streams |
| Settings | Battery Saver, Settings Backup, grouped Settings, four more accent colours |
| Fixes | Stuck messages and scan window, a silent Crossfade case, Now Playing title, and more |

![The red Very loud warning, the Output page with the Line Out switch, and Line Out Level](screenshots/lineout.jpg)

![Your Months on its newest postcards and on the month a year ago, and the Daily Mix page](screenshots/home.jpg)

![Signal Path showing Bit-Perfect, the Blue VU Meter and the Cream VU Meter](screenshots/sound.jpg)

![The Equalizer picker, the 10-Band editor and All Presets](screenshots/equalizer.jpg)

Every item is described in the source repository's [full list](https://github.com/iamgauravmishra/m1plus-music-extra#whats-different-from-m1-music),
and each release's changes are in the [latest release notes](https://github.com/iamgauravmishra/m1plus-music-updates/releases/latest).

## Source and license

The source code is at [iamgauravmishra/m1plus-music-extra](https://github.com/iamgauravmishra/m1plus-music-extra).
The mod's own code is under the [MIT license](LICENSE). Shanling's stock firmware inside `update.bin`
stays Shanling's and is not covered by it. Third-party code, fonts, icons and data are listed in
[CREDITS.md](CREDITS.md).

> **Unofficial firmware: flash at your own risk.** You are responsible for any damage, data loss,
> failed update or other outcome. Use only with a Shanling M1 Plus, ensure adequate power and do
> not interrupt installation. No firmware update can be guaranteed risk-free.
