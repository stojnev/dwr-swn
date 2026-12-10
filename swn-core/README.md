# sŵn – installation

`install.sh` rebuilds full sŵn functionality on a fresh Pi.

## Needs

- Raspberry Pi 5 (2 GB is enough), official 27 W supply;
- Apple SuperDrive and a USB audio device, both on USB ports of the Pi;
- A momentary push button between **GPIO17 (physical pin 11)** and **ground (physical pin 9)**. No resistor needed;
- Apple Siri Remote (Bluetooth);
- microSD card, a computer to flash it, network (cable is best);
- Optional: a picture for the idle screen (png, jpg, webp, gif or svg).

## Steps

1. **Flash** *Raspberry Pi OS Lite (64-bit)* (Debian 13 "trixie") with Raspberry Pi Imager. In the Imager settings set the host name, create the user (`swn`, or another name), enable SSH, and set Wi-Fi if you are not using a cable.
2. **Boot, log in over SSH**, and update: `sudo apt update && sudo apt full-upgrade -y && sudo reboot`
3. **Get the files onto the Pi**, for example:
   ```
   sudo apt install -y git
   git clone https://github.com/stojnev/dwr-swn.git
   ```
   (or copy the whole `swn-core` folder over). `install.sh` must stay next to its `files/` folder.
4. **Plug in** the SuperDrive and the USB audio device.
5. **Run the installer:**
   ```
   cd dwr-swn/swn-core
   chmod +x install.sh
   sudo ./install.sh
   ```
   Everything is installed and started. It ends with a self-check; if the drive or the DAC was not plugged in, the FAILs about them are expected until they are. The idle screen uses `files/usr/local/share/cdui/idle.png`; to use your own picture instead, add `--idle /path/to/picture.png`.
6. **Pair the remote** (once): `sudo cdpair` – when it asks, hold **Back (<) and Volume Up** together for about 5 seconds. It finds the remote by its name and saves its address; if it does not, pass the address: `sudo cdpair AA:BB:CC:DD:EE:FF`.
7. **Push a disc in** and open `http://<host name>.local/`.
8. **Check:** `sudo cdcheck`

The installer can be run again at any time; it only changes what differs and keeps copies of replaced files in `/var/backups/swn-core/`.

## Settings

Set by option or environment variable. The last used values are remembered in `/etc/swn-core.conf`.

| Setting | Option | Default | Meaning |
|---|---|---|---|
| `CD_USER` | `--user` | `swn` | User that runs the web page and may eject without a password. |
| `REMOTE_ADDR` | `--remote` | `60:BE:C4:18:43:90` | Bluetooth address of the Siri Remote (used by `cdpair`, `cdcheck` and the battery display). `cdpair` saves the address of the remote it pairs, so you rarely need to set it. |
| `AUDIO_CARD` | `--card` | `auto` | DAC to use: `auto` = first USB audio card, or an ALSA card name to prefer (`aplay -l`, the word after `card N:`); if that card is missing, the first USB audio card is used. A DAC picked on the web page comes first. |
| `BUTTON_GPIO` | `--gpio` | `17` | BCM number of the eject button. |
| `RAM_MB` | `--ram` | `900` | RAM disk size. 900 MB holds about 89 minutes of CD audio. |

The button and the remote are always installed. The remote address is not used by `cdremote` itself (it listens to any paired Siri Remote); it is used for pairing and checking.

## Services

| Item | Purpose |
|---|---|
| `cdplay` | On disc insert: reads the table of contents, loads track 1 head first, starts playing, then loads the rest into RAM. |
| `cdtag` | MusicBrainz lookup (title, artist, cover) and file tags. |
| `cdeject` | Stops everything, empties RAM, ejects. |
| `cdui` | Web page and API on port 80. |
| `cdbutton` | Eject button on the GPIO pin. |
| `cdremote` | Siri Remote: Play-Pause toggle, Click stop, Right next, Left previous, Back restarts the current track, Siri eject. |
| `cdpair`, `cdcheck` | Pairing helper and the checker. |
| `cdverify`, `cdcompare` | Diagnostics for checking loaded audio against the disc. |
| `cddac` | Picks the DAC each time MPD starts (and when a USB DAC is plugged in) and writes MPD's output to `/run/swn-core/mpd-output.conf`. `cddac --set NAME\|auto` switches to another DAC (the web page's Output menu uses it); the choice is kept in `/var/lib/swn-core/dac`. |
| udev rules | **SuperDrive wake-up command** (`sg_raw ... EA 00 00 00 00 00 01`, without it the drive will not pull the disc in) "start `cdplay` when a disc is read", and "re-pick the DAC when a USB audio device is plugged in". |
| `/etc/mpd.conf` | Music directory = RAM disk; the ALSA output comes from `cddac` (included from `/run/swn-core/mpd-output.conf`). |
| fstab line | The RAM disk `/run/cdmem`. |
| sudoers rules | Let your user run `cdeject` and `cddac --set` without a password. |

## Rules

- Playback is from RAM only; MPD's music directory is the RAM disk.
- Keep `audio_buffer_size "4096"` in `/etc/mpd.conf`. Larger values crashed this MPD build or played the not yet written end of track 1 as silence.
- No `state_file` in MPD.
- Reads are unverified (`cdparanoia -q -Z`) for speed; a verified read is slower.

## Verification

1. `sudo cdcheck` shows no FAIL.
2. Insert a disc: the drive pulls it in, the page shows "Loading", playback starts after a few seconds.
3. `findmnt /run/cdmem` shows `tmpfs`.
4. A track change is gapless.
5. The button ejects, and `ls /run/cdmem` is empty afterwards.
6. Output menu at the bottom of the page: greyed out while playing or paused; after Stop, pick another DAC and Play continues from the track you stopped on.
7. Siri Remote: Play/Pause toggles, Click = stop, Right = next, Left = previous, Back = start of the current track, Siri button = eject.
8. Reboot, then check 2–7 again.

## Troubleshooting

- **Disc is not pulled in:** the wake-up rule did not run. Unplug and replug the drive, or run `sudo sg_raw /dev/sr0 EA 00 00 00 00 00 01`. Check `lsusb` for `05ac:1500`.
- **Nothing plays / MPD error:** `journalctl -u mpd -b`, and make sure the buffer is still 4096.
- **No sound / Play does nothing:** `aplay -l` and `mpc status`. `cat /run/swn-core/mpd-output.conf` shows which card MPD uses; after plugging in a DAC, `sudo systemctl restart mpd`. The Output menu can only switch while playback is stopped and the disc has finished loading: switching restarts MPD.
- **No title or cover:** MusicBrainz may be down; it retries three times. The disc plays anyway as Track 01…
- **Slow load:** the drive speed varies from disc to disc; check `sudo systemctl status cdplay` and `journalctl -u cdplay -b`.
- **Button does nothing:** `systemctl status cdbutton`, check the GPIO number and wiring.
- **Pi under-voltage:** `vcgencmd get_throttled` should print `0x0`.
- **Remote silent:** `sudo systemctl restart cdremote`, then `journalctl -u cdremote -f` while pressing a button. If it was never paired, run `sudo cdpair`. cdremote reads the remote through `btmon`, because BlueZ cannot read this remote's HID reports.

### Remote Pairing

```
sudo bluetoothctl
power on
agent NoInputNoOutput
default-agent
scan on
```

Hold Back + Volume Up for about 5 seconds until the address shows up, then `pair <address>`, `trust <address>`, `connect <address>`, `quit`, and `sudo systemctl restart cdremote`. 