# PS2 Network: UDPFS games in OSD-XMB

An [OSD-XMB](https://github.com/HiroTex/OSD-XMB) plugin that adds a **PS2 Network** folder to the Game category. It lists the PS2 games on a UDPFS server and starts them with OSD-XMB's own copy of [Neutrino](https://github.com/rickgaiser/neutrino) over the network.

OSD-XMB has no UDPFS support of its own yet ([OSD-XMB issue #124](https://github.com/HiroTex/OSD-XMB/issues/124)).

## What you need

- OSD-XMB 2.x with its bundled Neutrino 1.8 or newer (`OSDXMB/APPS/neutrino/`), with the console's IP address set in Neutrino's config.
- A UDPFS server for the games, for example Neutrino's `udpfs_server.py`.
- A game list served over plain HTTP. Either of these works:
  - NULD's catalog service (`nuld_catalog.py`, default port 18290, `GET /catalog`). It sends one tab-separated line per game: `path`, `size`, `serial`, `hash`, `title`.
  - A `games.csv` in the RiptOPL format: `"ID","Title",MEDIA,"DVD/Path/Game.iso"`. The older flat `ID,Game.iso,MEDIA` form also works.
- OSD-XMB's network switched on (Settings → Network; DHCP is fine).

## Install

1. Copy `PLG/gme_998_xUDPFS.xml` to `OSDXMB/PLG/` on your OSD-XMB device.
2. Copy `CFG/udpfs.cfg` to `OSDXMB/CFG/` and set your server:

   ```
   host=192.168.1.10
   port=18290
   list=/catalog
   ```

   `host` is required. `port` and `list` default to NULD's catalog service. For a `games.csv`, set the port and path your HTTP server uses, for example `list=/games.csv`.
3. Restart OSD-XMB.

If you copy from a Mac, delete the macOS `._*` files in `OSDXMB/PLG/` afterwards. OSD-XMB tries to load them as plugins.

## How it works

- **Opening the folder:** it opens at once with the last saved list (`OSDXMB/CFG/udpfs_games.csv`).
- **Refreshing the list:** after every OSD-XMB start, one background task fetches the list with a plain request that times out after 3 seconds, saves it and updates the folder. If the server doesn't answer, the saved list stays.
- **No `<Init>` step, on purpose:** OSD-XMB only opens a folder that has an `<Init>` once its whole background task queue is idle. One stuck task, its own art downloads included, then leaves the folder spinning forever. This plugin's folder never waits for the network.
- **Starting a game:**

  ```
  neutrino.elf -cwd=<OSD-XMB's Neutrino folder> -bsd=udpfs -dvd=udpfs:<path from the list>
  ```

  This is followed by OSD-XMB's global and per-game Neutrino options, except `-logo`, `-qb`, `-mc0=` and `-mc1=`. `-logo` and `-qb` reboot the console when a network game starts from OSD-XMB. OSD-XMB's virtual memory cards live on USB, which Neutrino doesn't load in UDPFS mode, so network games save to the physical memory card.
- **Art and history:** both work by disc ID, like OSD-XMB's own games. The ID comes from the list. Without a serial in the list, it is read from the file name, so name ISOs like `SLUS_123.45.Title.iso`.
- **Errors:** they are logged with OSD-XMB's `xlog`, which writes `OSDXMB/XMB/log.txt` only when OSD-XMB's debug mode is on.

## Limitations

- **List source:** the list comes from an HTTP service. The plugin doesn't browse the UDPFS share itself, because loading Neutrino's network stack inside OSD-XMB would take over the network adapter.
- **Save location:** network games save to the physical memory card, not to virtual memory cards.

## License

GPL-3.0, the same as OSD-XMB. See [LICENSE](LICENSE).
