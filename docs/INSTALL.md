# Installing and playing Prime3AP

Metroid Prime 3: Corruption for [Archipelago](https://archipelago.gg), version 0.5.0 (beta).

## 1. Requirements

| What | Notes |
|---|---|
| Windows 10 or 11 | The patch tool runs on Windows only. |
| [Archipelago](https://github.com/ArchipelagoMW/Archipelago/releases) **0.6.8 or newer** | The installed version is fine. |
| [Dolphin](https://dolphin-emu.org/) or [PrimeHack](https://github.com/shiiion/dolphin/releases) | Tested: Dolphin 2609b, PrimeHack 1.0.9. In PrimeHack, leave "Emulated CPU Clock Override" off. |
| Your own unmodified Wii PAL (**RM3P01**) or NTSC-U (**RM3E01**) Rev 0 disc image | Dump your own Metroid Prime 3: Corruption disc. |
| Microsoft Visual C++ 2015-2022 Redistributable ([x64](https://aka.ms/vs/17/release/vc_redist.x64.exe), [x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)) | Most PCs already have it (Dolphin needs it too). |
| About 10 GB free disk space | Temporary files while patching (about 2 × the ISO) plus the patched ISO. |
| Internet on the first patch | The patch tools are downloaded once. For offline use see [Troubleshooting](#7-troubleshooting). |

How to check the game ID of your ISO: in Dolphin, right-click the game → Properties → Info: "Game ID" must be `RM3P01` or `RM3E01`.

## 2. Install the APWorld

1. Download `metroidprime3.apworld` from the [latest release](https://github.com/junkx420/Prime3AP/releases).
2. Double-click it, or open the Archipelago Launcher and choose **Install APWorld**. It ends up in
   `custom_worlds` inside your Archipelago folder.
3. Restart the Archipelago Launcher. "Metroid Prime 3 Client" now appears in the launcher.

To update, install the new `.apworld` the same way (it replaces the old one). Version 0.5.0 uses a new tools
package (v0.5.0) because the patcher changed; it is downloaded the first time you open an `.apmp3` with 0.5.0.

## 3. Create your player YAML

Use [`examples/Metroid Prime 3 Corruption.yaml`](../examples/Metroid%20Prime%203%20Corruption.yaml) (also attached to
each release as `metroidprime3-example.yaml`). Change `name` to your slot name. The defaults keep all starting items and leave experimental tricks off.

```yaml
name: YourName
game: 'Metroid Prime 3: Corruption'
requires:
  version: 0.6.8
'Metroid Prime 3: Corruption':
  progression_balancing: normal
  accessibility: full
  starting_items: ['Charge Beam', 'Space Jump Boots', 'Morph Ball', 'Morph Ball Bombs']
  trick_level: 'off'
  trick_overrides: {}
  death_link: false
  colored_archipelago_items: false
```

Remove items from `starting_items` to shuffle them into the pool. Small starts get a local opening chain.
Leave `trick_level: 'off'` and `trick_overrides: {}` when learning the game. Even `beginner` can require
techniques to reach important items. [Player options](https://github.com/junkx420/corruptovania/blob/archipelago/docs/AP_OPTIONS.md)

Two experimental options are off by default: `death_link` ([DeathLink](#deathlink-experimental)) and
`colored_archipelago_items` ([Colored Archipelago items](#colored-archipelago-items-experimental)).



- 99 locations (every pickup in the game) are shuffled into the multiworld. Pickups that belong to other players show
  up in the game as "Archipelago Item".
- You start at G.F.S. Valhalla, Docking Bay 5, with the same starting items as Randovania's starter preset.
- Goal: defeat Dark Samus and Aurora Unit 313 on Phaaze.

## 4. Generate or join a multiworld

- **Hosting yourself:** put all YAMLs into `Players` in your Archipelago folder and run **Generate** in the launcher.
  The output ZIP in `output` contains one `AP_<seed>_P<slot>_<name>.apmp3` per Metroid Prime 3 player. Host it with
  **Host** (local) or upload the output ZIP to [archipelago.gg](https://archipelago.gg/uploads).
- **Joining:** the `.apmp3` of your slot is the file you need. Get it from the person who generated the seed (it is in
  the output ZIP). If the room page on archipelago.gg offers a download for your slot, that one also contains the
  server address.

Whoever generates needs the `.apworld` installed (step 2). archipelago.gg cannot generate seeds with this world, so
generate locally.

## 5. Patch the game: open the `.apmp3`

Double-click the `.apmp3` (choose `ArchipelagoLauncher.exe` under "Open with" the first time), or open the
launcher, choose **Open Patch** and select the `.apmp3`.

1. **First time only:** a file dialog asks for your original Metroid Prime 3 ISO (RM3P01 or RM3E01). The path is saved in
   `host.yaml` (`metroidprime3_options` → `iso_file`).
2. **First time only:** the patch tools (MP3Randomizer, nodtool, wit, HDiffPatch and patch data) are downloaded from this repository's release,
   checked against a fixed SHA-256 and stored in `metroidprime3_tools` inside your Archipelago folder. The patch window
   shows the progress. Version 0.5.0 uses a new tools package (v0.5.0) and downloads it once.
3. The patch window displays progress. The patched ISO is written next to the `.apmp3`, with the same
   name and the extension `.iso`. Your original ISO is not changed.
4. The **Metroid Prime 3 Client** starts. If the `.apmp3` came from archipelago.gg, it already knows the server.

Opening the same `.apmp3` again skips patching (the ISO already has the right seed ID and DeathLink setting) and only starts the client.

Optional `host.yaml` settings:

```yaml
metroidprime3_options:
  iso_file: "C:/Games/Metroid Prime 3.iso"   # original ISO
  tools_folder: ""      # folder with the patch tools; empty = download/cache automatically
  output_folder: ""     # where patched ISOs go; empty = next to the .apmp3
  mp3update: true       # NTSC-U: MP3Update and Deflicker; PAL: Deflicker
```

Use forward slashes in double-quoted paths because YAML treats backslashes as escapes. Set `mp3update: false`
to keep the original PAL filter or skip both NTSC-U patches, then reopen the `.apmp3` to rebuild the ISO.

## 6. Play

1. Start Dolphin or PrimeHack and boot the **patched** ISO (`AP_..._<name>.iso`), not the original.
2. In the Metroid Prime 3 Client, connect to the server if it is not connected yet: type
   `/connect <address:port>` (for example `/connect archipelago.gg:38281`), then your slot name.
3. Start a new game. The client sends every pickup you collect and gives you every item you receive.

The order of emulator and client does not matter; the client reconnects to the emulator every few seconds. If you use
PrimeHack and the client keeps saying "Dolphin/PrimeHack not found", see [Troubleshooting](#7-troubleshooting). The client
only works when the running ISO belongs to the connected slot (seed ID check): if it says **WRONG ISO** or **NOT AN AP
ISO**, you booted the ISO of another seed or slot, or the original.

Useful client commands: `/seed` (result of the seed ID check), `/inventory` (what the client manages),
`/seedwarn on|off` (Leviathan seed warning),
`/missing`, `/received`, `!hint <item>`.

### Energy Tanks

Whenever the client grants an Energy Tank or restores a missing one, it refills your energy once. This includes tanks
restored after loading an older save or savestate, and tanks that arrived while the client was closed or disconnected.
If the refill is interrupted after the tank was written, the tank stays but your energy is not refilled.

### DeathLink (experimental)

Set `death_link: true` in your YAML. When you die, everyone with Death Link dies, and the other way round.

- Everyone who generates or patches needs world version 0.5.0 or later. Older versions do not know the option, and
  their patch tool refuses a DeathLink `.apmp3` with `unknown keys: ['death_link']`.
- After installing the new `.apworld`, open the `.apmp3` again so that the ISO is built with the DeathLink change.
  Savestates made with an ISO without it do not work: the client reports DeathLink is off and does nothing until you
  load a save or a savestate of the new ISO.
- Supported: PAL RM3P01 and NTSC-U RM3E01 Rev 0.
- A received death only kills you while you control Samus in normal play. In pause, menus, scan text, cutscenes, the
  ship cockpit, while loading and on Phaaze it is dropped and not made up for later. PrimeHack's Invulnerability does
  not protect you from it.
- Your own deaths are sent only while the client is connected to the server and to the game, never later.
- Do not fast-forward while DeathLink is on. Above twice the normal speed the client disarms DeathLink: nothing is sent
  and received deaths are dropped.

### Colored Archipelago items (experimental)

Set `colored_archipelago_items: true` in your YAML. Pickups holding items of other players are colored by importance:
violet-magenta = progression, pale gray-teal = useful, gray = filler and traps. Your own items keep their real look.
Like DeathLink, this needs world version 0.5.0 for everyone who generates or patches.

### Universal Tracker

With Universal Tracker v0.3.8 and the v0.4.0 APWorld or newer installed, connect the tracker to your server and slot.
The tracker reads starting items, tricks, extra starting inventory and location exclusions from seed data.
Older seeds use the available settings with defaults for missing values. [Compatibility](https://github.com/junkx420/corruptovania/blob/archipelago/docs/AP_OPTIONS.md#universal-tracker)

## 7. Troubleshooting

| Problem | What to do |
|---|---|
| "Could not download the patch tools" (no internet, firewall) | Download `metroidprime3-tools-win.zip` from the [release page](https://github.com/junkx420/Prime3AP/releases/tag/v0.5.0) on any PC. Put the ZIP **as it is** (not extracted) into `metroidprime3_tools` in your Archipelago folder (create the folder) and open the `.apmp3` again. Or extract it anywhere and set `tools_folder` in `host.yaml` to that folder. If `tools_folder` points to the tools of an older version, extract the v0.5.0 ZIP and point it there. |
| "... has SHA-256 ..., expected ..." | The ZIP is damaged or not the one of this version. Delete it and download it again from the release page. |
| "nodtool.exe failed ... a DLL is missing" | Install the Microsoft Visual C++ 2015-2022 Redistributable (links in section 1). |
| "game ID ... is not Metroid Prime 3: Corruption" or "... untested" | Use a clean Wii PAL RM3P01 or NTSC-U RM3E01 Rev 0 image. Set `iso_file` in `host.yaml` to the right file. |
| Wrong ISO chosen in the file dialog | Edit `iso_file` under `metroidprime3_options` in `host.yaml` (Archipelago folder). |
| Patching fails with a disk error | Free about 10 GB on the drive of your temp folder and of the `.apmp3`. |
| Client says "WRONG ISO" or "NOT AN AP ISO", nothing is sent | Boot the ISO that was built from **your** `.apmp3`. Each seed and slot has its own ISO. |
| Client does not find the game | Start the game in Dolphin/PrimeHack first. Only one emulator may run. |
| Client says "Dolphin/PrimeHack not found" while PrimeHack runs | The client of 0.5.0 finds PrimeHack started as `PrimeHack.exe` by itself; clients before 0.5.0 only find `Dolphin.exe`. Install the 0.5.0 `.apworld` and start the client again. With an older client: close PrimeHack and the client, rename `PrimeHack.exe` to `Dolphin.exe` in the PrimeHack folder (your settings and saves stay), start it and the client again. |
| Client says "... this client session looks for ..." | You switched between Dolphin and PrimeHack while the client was running. Close the client and start it again. |
| A received Energy Tank is empty | Possible if the refill was interrupted ([Energy Tanks](#energy-tanks)): save at your ship or collect energy. |
| A collected pickup was not sent | Rare (see limitations). Leave the room and come back; if it is still missing, ask the host to use `/send_location <your name> <location>`. |
| Something else | Logs are in `logs` in your Archipelago folder: `MetroidPrime3Patch_*.txt` (patching) and `MetroidPrime3Client_*.txt` (client). Open an [issue](https://github.com/junkx420/Prime3AP/issues) with them. |

## 8. Known limitations (0.5.0)

- **Windows only for patching.** NTSC-J and Metroid Prime Trilogy are unsupported. PAL gets Deflicker only.
- **Leviathan cores:** only enter a Leviathan seed's core when you have the item you need to get out again, or you are
  stuck and must reload your save:
  Bryyo seed → Hyper Ball; SkyTown Elysia seed → Hyper Missile (and at least 4 Missiles);
  Pirate Homeworld seed → Hyper Grapple and Grapple Voltage.
  The client warns you when you enter a seed without it (`/seedwarn off` turns the warning off).
- **SkyTown Elysia bomb sequence:** do not start it without Seeker Missiles. Collecting only the first part of the
  seed bomb and then going back to SkyTown Elysia Main crashed the game in testing. If it happens, reload your save.
- **Several copies of a world's location flags:** the game keeps more than one copy of the flag block per world. The
  client checks all of them; in testing no pickup was lost, but a missed pickup cannot be ruled out yet.
- **Energy Tank refill:** an interruption right after the tank was written can skip the refill. Not yet tested live: the other
  regional patch settings, several tanks in one delivery, and a delivery during death or Hypermode.
- **DeathLink and colored items are experimental.** Both are off by default. Colored items only change pickups of
  other players' items.
- Pickups of other players all look the same ("Archipelago Item", Energy Cell model); colored items only add their
  importance. There is no per-item text yet.
- The starting location is fixed at Docking Bay 5.
- Default options request early Screw Attack. Small starts use a local opening chain.

## 9. Licences and sources

The `.apworld` is GPL-3.0 (logic data derived from [Corruptovania](https://github.com/Schwork-Corruption/corruptovania)
/ [Randovania](https://github.com/randovania/randovania)). Development happens in
[junkx420/corruptovania](https://github.com/junkx420/corruptovania/tree/archipelago). The patch tools ZIP contains
third-party programs under MIT, GPL-2.0 and LGPL-3.0 and other licences; see `THIRD-PARTY-NOTICES.txt` and the
`licenses` folder inside the ZIP.
