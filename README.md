<div align="center">

# Umineko Project Save Docs

**A complete, byte-level description of every file the Umineko Project PC port writes to disk,**
**plus every `ons.cfg` option and the recipes for editing your progress by hand.**

![Engine](https://img.shields.io/badge/engine-ONScripter--RU-b3263f)
![Save format](https://img.shields.io/badge/save%20format-RONS%204.0-d9b45a)
![Script](https://img.shields.io/badge/script-EP1%E2%80%938%20(English)-6c4a8a)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-3a6ea5)

</div>
**the files were analised by Claude, im publishing this bc i were frustrated that there were no docks for this game**

---

> [!IMPORTANT]
> **Close the game before you touch any of these files.** On exit the game rewrites `gloval.sav`,
> `envdata` and `readlbl.sav` from memory, silently undoing whatever you changed.
> **Always back the whole save folder up first.**

## Contents

- [The files at a glance](#the-files-at-a-glance)
- [Where the saves live](#where-the-saves-live)
- [Reading the binary files](#reading-the-binary-files)
- [`saveN.dat` — one save slot](#savendat--one-save-slot)
- [Local variables and arrays](#local-variables-and-arrays)
- [`gloval.sav` — global progress, settings and counters](#glovalsav--global-progress-settings-and-counters)
- [`readlbl.sav` — read text](#readlblsav--read-text)
- [`envdata` — engine settings](#envdata--engine-settings)
- [`ons.cfg` — engine options](#onscfg--engine-options)
- [`env[…]` — forced game settings](#env--forced-game-settings)
- [How-to recipes](#how-to-recipes)
- [Interpretation pitfalls](#interpretation-pitfalls)
- [Sources](#sources)

---

## The files at a glance

Umineko Project is the unofficial PC port of the PlayStation 3 release of *Umineko no Naku Koro ni*
(Alchemist's *Rondo* for EP1–4 and *Chiru* for EP5–8). It runs on **ONScripter-RU**, its own fork
of the ONScripter engine, so its saves are **not** compatible with NScripter, ONScripter-EN or
PONScripter (the MangaGamer / Steam releases).

| File | Typical size | What it holds | Written | Checksum |
| --- | --- | --- | --- | --- |
| `saveN.dat` | ~300 KB | One save slot: local variables, arrays, script position, everything on screen, sound | When you save to slot N | Adler-32 (last 4 bytes) |
| `gloval.sav` | ~38 KB | Global variables: unlocked episodes, read chapters, trophies, slot captions, settings, play time, clicks | On every save and on exit | none |
| `readlbl.sav` | a few bytes and up | Which script labels (lines) count as *read*, for "skip read text" | On every save and on exit | none |
| `envdata` | ~60 B | Engine settings: window mode, channel volumes, default font, automode | On every save and on exit | none |
| `screenshot/ssN.bmp` | ~100 KB | Thumbnail shown next to slot N | When you save to slot N | — |
| `ons.cfg` | < 1 KB | Engine options and forced game settings (text file, **in the game folder**) | By you, and by the game's Config menu | — |

> [!NOTE]
> The date and chapter shown next to a slot in the save menu are **not** stored in `saveN.dat` —
> they live in `gloval.sav`. Copying a `saveN.dat` alone to another computer gives a working slot
> with an empty caption until you save over it.

---

## Where the saves live

The folder is `<storage root>/<game id>/`. The storage root depends on the OS:

| OS | Storage root | Notes |
| --- | --- | --- |
| **Windows** | `C:\ProgramData\ONScripter-RU\` | Default (`%ProgramData%`, shared by all users) |
| Windows | `%APPDATA%\ONScripter-RU\` | With the `current-user-appdata` option |
| Windows | `%USERPROFILE%\iCloudDrive\ONScripter-RU\` | Used **automatically** when iCloud for Windows is installed, unless `disable-icloud` is set |
| **macOS** | `~/Library/Application Support/ONScripter-RU/` | Default |
| macOS | `~/Library/Mobile Documents/com~apple~CloudDocs/ONScripter-RU/` | Used automatically when iCloud Drive is on, unless `disable-icloud` is set |
| **Linux** | `~/.onscripter/` | Legacy name kept for existing users |
| Any | the folder given by `save=` in `ons.cfg` | Overrides everything above; the game id is **not** appended |

The **game id** is normally `UminekoPS3fication` + the language code with a capital letter, e.g.
**`UminekoPS3ficationEn`**, `UminekoPS3ficationRu`, `UminekoPS3ficationPt`. It can be overridden with
`gameid=` in `ons.cfg` or a `game.id` file in the game folder.

```mermaid
flowchart TD
    A[Game starts] --> B{"ons.cfg has<br/>save=path?"}
    B -- yes --> S1["path (as given)"]
    B -- no --> C{"iCloud Drive installed<br/>and no disable-icloud?"}
    C -- yes --> S2["iCloud Drive/ONScripter-RU/&lt;game id&gt;"]
    C -- no --> D{OS}
    D -- Windows --> E{"current-user-appdata?"}
    E -- yes --> S3["%APPDATA%/ONScripter-RU/&lt;game id&gt;"]
    E -- no --> S4["%ProgramData%/ONScripter-RU/&lt;game id&gt;"]
    D -- macOS --> S5["~/Library/Application Support/ONScripter-RU/&lt;game id&gt;"]
    D -- Linux --> S6["~/.onscripter/&lt;game id&gt;"]
```

> [!TIP]
> "My saves disappeared after installing iCloud for Windows" — they did not. The game simply started
> using `iCloudDrive\ONScripter-RU\…`. Either copy the old folder there, or add `disable-icloud`
> to `ons.cfg` to go back to `ProgramData`.

`envdata` always sits directly in the folder above; if the script ever sets a `savedir`, every other
file goes into that sub-folder instead (Umineko Project does not use one).

---

## Reading the binary files

All numbers are **little-endian** (least significant byte first). Four primitive types cover
everything:

| Type | Size | Meaning |
| --- | --- | --- |
| `s8` | 1 byte | signed integer |
| `s16` | 2 bytes | signed integer |
| `s32` | 4 bytes | signed integer — `2A 00 00 00` = 42, `EC FF FF FF` = −20 |
| `f32` | 4 bytes | IEEE-754 float |
| `str` | variable | UTF-8 text followed by one `00` byte. An empty string is just `00` |

Because strings have no length prefix, **offsets after the first string are not fixed** — you find a
field by reading every field before it, in order. A hex editor with a "go to offset" and a
UTF-8 text column (HxD on Windows, Hex Fiend on macOS, `xxd`/GHex on Linux) is all you need.

Every variable — local or global — is stored the same way: an `s32` (its `%number` part)
immediately followed by a `str` (its `$string` part). An untouched variable is therefore exactly
five zero bytes: `00 00 00 00 00`.

---

## `saveN.dat` — one save slot

The engine writes the sections below back-to-back, with no tags, padding or compression.

| # | Section | Contents |
| --- | --- | --- |
| 1 | **Magic** | `52 4F 4E 53` = `RONS` (offset `0x00`) |
| 2 | **Version** | `s8` major = 4, `s8` minor = 0 (offset `0x04`). The engine refuses any other major version |
| 3 | **Save time** | `s8` day, `s8` month, `s16` year, `s8` hour, `s8` minute (offset `0x06`–`0x0B`), local time of the computer |
| 4 | **Description** | `str`, empty in practice (offset `0x0C`) |
| 5 | **Local variables** | 2500 × (`s32` + `str`) — `%0`…`%2499` / `$0`…`$2499` |
| 6 | **Arrays** | one `s32` per element of every `dim` array, in declaration order — see [Arrays](#arrays) |
| 7 | **Fonts** | 2 font records (name box, text box): position, padding, smart-quote characters, size, spacing, line height, border, bold/italic/shadow/gradient flags, colours |
| 8 | **Text window** | 27 × `s32`: geometry and padding of the dialogue box and the name box |
| 9 | **Dialogue** | `str` speaker name, `s32` window effect, `s32` effect duration, `str` effect image |
| 10 | **Script position** | `str` label name (without `*`), `s32` line counted from the label, `s32` command index inside that line |
| 11 | **System images** | 2 cursors, the text-window image (+ `s32` w, `s32` h, `s8` colour flag), `str` background, 3 "tachi" character slots |
| 12 | **Sprites** | 1000 × (`lsp` record, `lsp2` record) — see below |
| 13 | **Button definition** | `str` `btndef` image |
| 14 | **Non-transitioning sprites** | `s32` count, then count × (`s8` is-lsp2, `s32` sprite id) |
| 15 | **Spritesets** | `s32` count, then count × 66-byte records (id, enabled, position, mask, alpha, flip, rotation, scale centre, scale, blur, breakup) |
| 16 | **Call stack** | `s32` word count, then the words: a `gosub` return is one positive script offset; a `for` loop is four words (variable, to, step, −offset) |
| 17 | **Global flags** | 77 bytes: right-click mode, effect skip, skip allowed, text speed, text fade, monochrome, negative, blur, warp, camera shake, the three character positions, the baseline |
| 18 | **Sound** | `str` MIDI, `str` wave, `s32` CD track, 5 × `s8` loop flags, `str` BGM file, 2 × `str` looping-BGM parts |
| 19 | **Parameters** | 100 × (`prnum`, `bar`): `s8` present flag, then the data if present |
| 20 | **Checksum** | `u32` Adler-32 of **every byte before it**, seed `0x69F23B1B` |

### Sprite record (`lsp` / `lsp2`)

`str` image (with a prefix such as `:a;` for a file or `:s;` for rendered text) · `s8` visible ·
`s8` absolute · `s32` alpha · `s32` x · `s32` y · `str` lip-sync sprite · `s32` rotation · `s32` flip ·
`s32` scale x · `s32` scale y · `s32` current cell · `s32` blend mode · 3 × `s8` darken hue ·
`s8`+`s32` z-order override · `s8`+2 × `f32` hotspot · `s8`+2 × `f32` scale centre ·
filters (4 × `s8`, 6 × `s32`: sepia, negative ×2, greyscale, blur, breakup, warp) ·
camera (6 × `s32`) · `s32` child count + 12 bytes per child · 2 × `s32` parent.

An empty sprite is **130 bytes**, so the 2000 sprite slots alone take about 260 KB — nearly the
whole file.

### How loading works

1. Check `RONS`, the version and the checksum (a mismatch gives *"Save file is corrupted"*).
2. Restore variables, arrays, screen and sound.
3. Find the label from section 10, move down the stored number of lines, then skip as many `:`
   command separators as the command index. That is where the game resumes.

Every line of dialogue has its own label (`*d14003`, `*d14004`, …), so the label alone tells you
which line the slot is on. A missing label fails with *"Failed to find save label"*; leftover
bytes fail with *"Unrecognised data was discovered in the save file"*.

### The checksum

The last four bytes are an **Adler-32 checksum with a non-standard starting value** of
`0x69F23B1B`, computed over the whole file except those four bytes, stored little-endian.
Any change anywhere in the file needs a new checksum.

<details>
<summary><b>The algorithm in words</b></summary>

1. Split the seed: **A** = low 16 bits = `0x3B1B`, **B** = high 16 bits = `0x69F2`.
2. For every byte of the file (excluding the last four), in order:
   A = (A + byte) mod 65521, then B = (B + A) mod 65521.
3. The checksum is B × 65536 + A. Write it as 4 bytes, least significant first.

This is ordinary Adler-32 (as in zlib) — the only difference is that it starts from `0x69F23B1B`
instead of `1`. Any Adler-32 tool that lets you set the initial value works.

</details>

---

## Local variables and arrays

Variables 0–2499 are saved **per slot** and describe the current scene. The limit of 2500 comes from
the first line of the game script: `;mode1920@2172,1222,value2500`.

Names come from `numalias` lines in the script. Most numbers are handed out by a running counter
(`mov %0,N` followed by `numalias name,%0 : inc %0`), which is why they look arbitrary.
Character codes such as `kin`, `geo` or `eva` are a separate list that happens to reuse the numbers
0–46 — they are not variables.

### Useful local variables

| No. | Name | Contents |
| --- | --- | --- |
| 1 | `scenario_Number` | Episode chosen in the scenario menu |
| 12 | `TextCC12Flag` | Scratch; after log generation its string holds the episode's end label |
| 13 / 14 / 15 | `BGM_Play` / `BGM_Title` / `BGM_Id` | Path, title and number of the music playing |
| 17–19 | `Me_Play`, `Me_Channel`, `Me_Number` | Looping sound effect |
| 20–22 | `Se_Play`, `Se_Channel`, `Se_Number` | Last sound effect |
| 24–26 | `Rel_vol_bgm`, `Rel_vol_se`, `Rel_vol_me` | Channel volume = player slider × scene volume ÷ 100 |
| 148–151 | `lv_f`, `lv_v`, `lv_t`, `lv_p` | Last voice played: folder, file, character code, full path |
| 152–156 | `lbg_*` | Last `lbg` (background) command: slot, path, name, position |
| 184 | `chapter_title` | Last chapter title |
| 194 / 195 | `name_chapter_r_click` / `name_chapter_save` | Chapter icon in the menu / chapter code used for the slot caption (e.g. `3_op`) |
| 211 / 212 | `gstc_id` / `gstt_id` | Last character-menu / tips-menu state |
| 217 | `ep_id` | Episode number and its full title |
| 266 | `trophy_id` | Last trophy checked |
| 451 / 452 | `bgm_current_id` / `bgm_current_vol` | Track number and its scene volume |
| 2310 | `r_display_tips` | Tips shown in the menu |
| 2315 / 2319 | `play_scene` / `grim_scene` | Scene used by the right-click menu / grimoire |

### Arrays

The array section is simply every element of every array, one `s32` each. Two NScripter rules
matter: `dim a[10]` creates **11** elements (indices 0–10), and multi-dimensional arrays are stored
row by row (the last index changes fastest).

| Array | Declared as | Elements | First index in section | Purpose |
| --- | --- | ---: | ---: | --- |
| `loggen_var_backup` | `[10]` | 11 | 0 | Variables saved while the backlog is generated |
| `cg_list` | `[2][77]` | 234 | 11 | Unlocked CGs (Rondo / Chiru) |
| `bgm_list` | `[1018]` | 1019 | 245 | Track list |
| `voice_s` | `[7]` | 8 | 1264 | `[0]` = voice volume multiplier in %, `[1]`–`[6]` = active voice channels |
| `rain_s` | `[123][6]` | 868 | 1272 | Rain: enabled, layer, objects, speed, wind, paused, orbs |
| `rain_l` | `[7]` | 8 | 2140 | Rain layers |
| `layer_q` | `[10]` | 11 | 2148 | Layer queue |
| `padding_s` | `[10]` | 11 | 2159 | Text border-padding stack (`border_pad_push`) |
| `rain_q` | `[10]` | 11 | 2170 | Rain queue |
| `tips` | `[10][5]` | 66 | 2181 | Tips |
| `grim` | `[15][5]` | 96 | 2247 | Grimoire |
| `r_cha_text` | `[8][50][5]` | 2754 | 2343 | Character-profile page variants (static data) |
| `r` | `[30][15]` | 496 | 5097 | Character states in the current episode |

Total: **5593 numbers (22,372 bytes)** in EP1–4 mode. In Chiru mode `r` is declared `[8][50][15]`
(7344 elements) and the section grows to **12,441 numbers**. The byte offset of an element is
*start of the section + 4 × index*.

---

## `gloval.sav` — global progress, settings and counters

The simplest file of all: **7499 records of (`s32` + `str`) for variables 2500 through 9998**,
with nothing before, between or after them. No header, no checksum. Variable 2500 starts at
offset 0; to reach variable *N* you step over the *N − 2500* records before it.

### Progress

| No. | Name | Meaning |
| --- | --- | --- |
| 2901 | `UMINEKOEND` | Overall progress — the game unlocks episodes from this (table below) |
| 3925 | `UMINEKOEND_FLG` | Same scale; drives the "new" markers in the main menu |
| 3926 / 3927 | `UMINEKOEND_TIPS_FLG` / `_TIPS_CHA_FLG` | "New" markers for tips and characters |
| 3701 / 3702 | `UMINEKOEND_MUSIC_FLG` / `UMINEKOEND_CG_FLG` | Music box / picture box enabled |
| 3705 | `music_box_count` | Number of unlocked tracks; track *N* is flagged in variable 3705 + *N* |
| 4500–4662 | `flag_scenario_1_op` … `flag_scenario_8_ura` | 163 chapters; the **string** is `●` (read) or `○` (unread) |
| 8600–8659 | CG flags (Rondo) | 1 = image unlocked |
| 8800–8877 | CG flags (Chiru) | 1 = image unlocked |

**`UMINEKOEND` values** (the same scale is used by `UMINEKOEND_FLG`):

| Value | Meaning |
| --- | --- |
| `0` | Nothing finished — only EP1 is available |
| `N1` — 11, 21 … 81 | Main story of episode *N* finished |
| `N2` — 12, 22 … 82 | Tea party of episode *N* read |
| `(N+1)0` — 20, 30 … 90 | Hidden tea party "????" of episode *N* read → **episode *N*+1 unlocked** |

The game also sets `(N+1)0` when you accept the *"unlock episode?"* prompt in the scenario menu
and when `env[complete_episode]` is set. Each of those paths runs the script routine `*do_unlock`,
which marks every earlier episode as read in `readlbl.sav`.

### Chapters (4500–4662)

Each episode has, in this order: the prologue (`op`), its numbered chapters, the tea party
(`tea`) and the hidden tea party (`ura`).

| Episode | Variables | Chapters |
| --- | --- | ---: |
| 1 | 4500–4519 | 20 |
| 2 | 4520–4540 | 21 |
| 3 | 4541–4561 | 21 |
| 4 | 4562–4583 | 22 |
| 5 | 4584–4601 | 18 |
| 6 | 4602–4622 | 21 |
| 7 | 4623–4643 | 21 |
| 8 | 4644–4662 | 19 |

### Save-slot captions

| No. | Name | Meaning |
| --- | --- | --- |
| 3001 | `savemodePage` | Last save-menu page |
| 3100 + *N* | `savedataTime` | Date shown for slot *N*, e.g. `` `04/12/2026 21:49` `` (the backticks are part of the text) |
| 3200 + *N* | `savedataComment` | Chapter code shown for slot *N*, e.g. `3_op` |
| 3300 + *N* | `savedataflg` | 1 = slot *N* in use |

In Chiru mode the same fields are **6001, 6100 + *N*, 6200 + *N*, 6300 + *N***.

### Play time and clicks

| EP1–4 | EP5–8 (Chiru) | Name | Meaning |
| --- | --- | --- | --- |
| **8730** | **8797** | `savecountClick` | Clicks that advanced text. At 30,000 the game awards a trophy and parks the counter at 30,001 |
| **8732** | **8799** | `savecountTime` | Total play time **in seconds** |
| 8731 | 8798 | `savecountSess` | Unix timestamp of the last moment time was added |

> [!NOTE]
> Play time is not counted continuously. The script adds *now − `savecountSess`* to
> `savecountTime` only at certain moments (opening the right-click menu is one), then resets
> `savecountSess`. The string parts of these variables are leftovers from drawing the statistics
> screen — the string next to 8732 is the clock second of the last time that screen was drawn.

### Trophies

| Variables | Set | Trophy *N* |
| --- | --- | --- |
| 8700–8727 | EP1–4 (Rondo), 28 trophies | variable 8700 + *N*, 1 = earned |
| 8750–8796 | EP5–8 (Chiru), 47 trophies | variable 8750 + *N*, 1 = earned |

Examples: 8700 *Witch Hunter* (platinum), 8710 *Options Changer*, 8719 *A Certain Accumulation of
Power* (50 hours), 8720 *You Can't Possibly Have Clicked That Many Times* (30,000 clicks),
8722–8725 *Legend / Turn / Banquet / Alliance of the Golden Witch* (finish EP1–4).

### Player settings

| No. | Name | Default | Values |
| --- | --- | --- | --- |
| 8010 | `init_done` | 1 | First-run setup done |
| 8013 | `dlg_vol` | 100 | Voice volume, 0–100 |
| 8014 | `sfx_vol` | 100 | Effects volume, 0–100 |
| 8015 | `bgm_vol` | 100 | Music volume, 0–100 |
| 8017 | `textspeed` | 5 | Text speed |
| 8019 | `autom_no_cur` | 0 | 1 = hide the cursor in automode |
| 8056 | `video_res` | 0 | 0 = 1080p videos, 1 = 720p |
| 8058 | `msgwnd_type` | 0 | Text box: 0 = L, 1 = B, 2 = N, 3 = T |
| 8060 | `animated_lips` | 1 | Lip sync |
| 8061 | `legacy_op` | 0 | 1 = old opening movie |
| 8062 | `enable_cache` | 1 | Object caching |
| 8064 | `interface_kb_dual` | 0 | 0 = keyboard/mouse, 1 = gamepad |
| 8065 | `op_ed_song_subtitles` | 2 | 1 = none, 2 = translation, 3 = romaji, 4 = both |
| 8066 | `bgm_title_language` | 1 | 1 = English, 2 = Russian, 3 = Japanese, 4 = romaji |
| 8067 | `rumble_strength` | 50 | Gamepad rumble |
| 8068 | `bgm_chapter_display` | 1 | Show chapter and track titles |
| 8069 | `window_size` | — | String: window width |
| 8072 | `automodespeed` | −20 | Automode pace |
| 8082 | `did_unlock` | — | One-time compatibility routine done |
| 8084 | `CHIRU_MODE` | 0 | 0 = Rondo (EP1–4), 1 = Chiru (EP5–8) |
| 8085 | `skip_unread` | 0 | 1 = skip also skips unread text |
| 8086 | `hide_textbox` | 0 | 1 = wheel-down hides the text box |
| 8089 | `current_renderer` | — | String: renderer in use, e.g. `GL2` |
| 8090 | `title_skip` | 0 | 1 = skip the title screen |
| 8096 | `sskip_turbo` | 0 | Super-skip turbo |
| 8100–8199 | `vv_*` | 1 | Per-character voice on/off |

> [!WARNING]
> `env[…]` entries in `ons.cfg` overwrite these on **every** launch — see [`env[…]`](#env--forced-game-settings).

---

## `readlbl.sav` — read text

Records which script labels count as read; *skip read text* and the read/unread colouring depend on
it. It is stored as **runs of consecutive labels**, not as one flag per label:

| Field | Type | Meaning |
| --- | --- | --- |
| run count | `s32` | number of runs that follow |
| *per run:* first label | `str` | label name without `*`, e.g. `start` |
| *per run:* length | `s32` | how many consecutive labels, starting with this one, are read |

Example — `01 00 00 00 | 73 74 61 72 74 00 | 59 39 00 00` is one run of 14,681 labels starting at
`*start`.

The end of a run is not stored, so turning a run back into label names needs the **label order of
the assembled game script**. The engine numbers labels in the order they appear (a label is any line
whose first character after spaces/tabs is `*`). The script is assembled from the
`umineko-scripting` repository in this order:

1. `script/umi_hdr.txt`, with its `#locale_import` files from `script/<language>/`
2. Episodes 1 → 8, each as `game/main/umiN_op.txt`, then `umiN_1.txt`, `umiN_2.txt` … in natural
   order (1, 2, … 10), tea-party files last
3. The omake files from `game/omake/`
4. `script/umi_ftr.txt`, with its imports

The English build has **69,950 labels**; `*start` is number 1 and the episodes span:

| Episode | First label | Last label | Labels |
| --- | --- | --- | ---: |
| 1 | `*umi1_op` (2) | `*ura_1_end` (7468) | 7,467 |
| 2 | `*umi2_op` (7469) | `*ura_2_end` (14680) | 7,212 |
| 3 | `*umi3_op` (14681) | `*ura_3_end` (22598) | 7,918 |
| 4 | `*umi4_op` (22599) | `*ura_4_end` (32636) | 10,038 |
| 5 | `*umi5_op` (32637) | `*ura_5_end` (40495) | 7,859 |
| 6 | `*umi6_op` (40496) | `*ura_6_end` (49086) | 8,591 |
| 7 | `*umi7_op` (49087) | `*ura_7_end` (57086) | 8,000 |
| 8 | `*umi8_op` (57087) | `*ura_8_end` (66651) | 9,565 |

So a run starting at `start` with length **7468** means "all of EP1 read"; length **14680**
means EP1 and EP2; **22598** means EP1–3, and so on. Because dialogue lines have their own labels,
the first label right after a run is usually the first unread line.

---

## `envdata` — engine settings

59 bytes when `savedir` is empty, no header, no checksum. Volumes are stored **inverted**
(100 − volume).

| Offset | Type | Field | Meaning |
| --- | --- | --- | --- |
| 0 | `s32` | fullscreen | 1 = fullscreen, 0 = window |
| 4 | `s32` | volume on | 0 = all sound muted |
| 8, 12 | 2 × `s32` | reserved | always 0 |
| 16 | `str` | default font | usually `MS Gothic` |
| after the font | `s32` | CD audio | 1 = enabled |
| +4 | 4 × `s32` | volumes | 100 − volume for **voice, effects, music, video** |
| +20 | `s32` | kidoku mode | read-text tracking on |
| +24 | `s32` | BGM down | lower the music while a voice plays |
| +28 | `str` | savedir | sub-folder for saves (empty) |
| after `savedir` | `s32` | automode time | e.g. `EC FF FF FF` = −20 |

The volumes here are a snapshot of the engine's channels at the time of writing; the script resets
them from the player settings in `gloval.sav`, so change volumes there instead.

---

## `ons.cfg` — engine options

A plain text file in the **game folder** (next to the game's `.file` script). If it does not exist
the engine reads `default.cfg` instead, and it also reads `<script name>.cfg` (e.g. `en.cfg`) when
`game-script` is set. The game's Config menu writes some options back to `ons.cfg` itself.

**Syntax** — one option per line:

```ini
game-script=en.file     ; option with a value
scale                   ; switch (no value)
disable-icloud
env[complete_episode]=3 ; forced game setting, see the next section
# lines starting with ; or # are comments
```

Every option is the same as the command-line switch without the leading `--`. Spaces at the end
of a line are ignored; values with spaces go in quotes.

### Window and display

| Option | Value | What it does |
| --- | --- | --- |
| `fullscreen` | — | Start in fullscreen mode |
| `window` | — | Start in window mode (wins over a fullscreen state saved in `envdata`) |
| `scale` | — | Scale the game to the native display size in fullscreen |
| `window-width` | pixels | Preferred window width, e.g. `1280` |
| `full-clip-limit` | — | Shrinks the visible fullscreen area slightly to hide edge artefacts at some resolutions |
| `system-offset-x` / `system-offset-y` | pixels | Compensates for an offset forced by the OS (notches, overscan) |
| `show-fps` | — | Shows a ms/frame counter in the window title |
| `force-fps` | number | Overrides every frame-rate change with this value |
| `cursor` | `auto` · `show` · `hide` | Mouse cursor visibility (default `auto`) |
| `reduce-motion` | — | Removes screen-shake (quake) effects |
| `use-app-icons` | — | Uses the bundled/embedded icon for the window |

### Files, paths and saves

| Option | Value | What it does |
| --- | --- | --- |
| `game-script` | file | Script to run, e.g. `en.file`; also selects the language |
| `root` | folder | Game data folder; cannot be redefined later. `tmp-root` is the same, used internally on relaunch |
| `save` | folder | Store saves in this folder instead of the default location |
| `gameid` | text | Game identifier, i.e. the name of the save sub-folder (same as a `game.id` file) |
| `current-user-appdata` | — | **Windows:** saves in `%APPDATA%` instead of the shared `%ProgramData%` |
| `disable-icloud` | — | **Windows/macOS:** never store saves in iCloud Drive |
| `lang-dir` | folder | Language-specific data folder (set by the language `.cfg` files) |
| `font-dir` | folder | Language-specific font folder |
| `font-overrides` | list | Custom font mapping |
| `font-multiplier` | list | Custom font scaling |
| `dialogue-style` | tags | Style prefix added to every dialogue line (not recommended — breaks font presets) |
| `registry` | file | NScripter registry emulation file |
| `dll` | file | NScripter DLL emulation file |
| `nsa-offset` | bytes | Byte offset used when reading `arc*.nsa` archives |
| `check-file-case` | — | Warn about wrong file-name case on case-insensitive file systems |
| `use-logfile` | — | Write engine output to `out.txt` and `err.txt` |
| `use-console` | — | **Windows:** show a console window with engine output |
| `debug` | — | Generate runtime debug output (repeat to raise the level) |
| `strict` | — | Treat warnings more like errors |

### Audio

| Option | Value | What it does |
| --- | --- | --- |
| `audiodriver` | name | Sets `SDL_AUDIODRIVER` (e.g. `wasapi`, `directsound`, `pulseaudio`, `alsa`) |
| `waveout-audio` | — | **Windows:** use the waveform (winmm) driver instead of DirectSound |
| `audiobuffer` | kB | Audio buffer size (default 2) — raise it if sound crackles |
| `audioformat` | `s8` · `u8` · `s16` · `u16` · `s32` · `f32` | Output sample format |
| `match-audiodevice-to-bgm` | — | Reset the audio device to match each music file's format |
| `nomatch-audiodevice-to-bgm` | — | Do not reset the audio device (default) |
| `cdaudio` | — | Use CD audio if available |
| `automode-time` | ms | Default wait at click-waits in automode |
| `voicedelay-time` | ms | Extra delay after a voice in automode (default 650) |
| `voicewait-time` | ms | Extra delay before automatic voice continuation (default 500) |
| `final-voicedelay-time` | ms | Delay after the last voice of a line in automode (overrides `voicedelay-time`) |

### Rendering and compatibility

| Option | Value | What it does |
| --- | --- | --- |
| `prefer-renderer` | `GL2` · `GLES2` · `GLES3` · `ANGLE2` · `ANGLE3` | Renderer to try first |
| `renderer-blacklist` | comma list | Renderers never to use, e.g. `ANGLE2,ANGLE3` |
| `d3dcompiler` | dll | HLSL shader compiler for ANGLE, e.g. `d3dcompiler_43.dll` |
| `force-vsync` | — | Force vsync (default on Windows) |
| `try-late-swap` | — | Late-swap vsync (default on other systems) |
| `hwdecoder` | `on` · `off` | Hardware video decoding (default on) |
| `hwconvert` | `on` · `off` | Hardware colour-format conversion for video (default on) |
| `breakup` | `new` · `old` · `newintel` | Implementation of the "breakup" effect (default `new`; `newintel` for Intel GPUs) |
| `glassbreak` | `new` · `old` | Implementation of the glass-break effect (default `new`) |
| `texlimit` | pixels | Maximum texture dimensions |
| `chunklimit` | bytes | Maximum texture chunk size |
| `ramlimit` | MB | Amount of RAM the engine may assume |
| `no-texture-reuse` | — | Delete freed textures instead of reusing them |
| `texture-upload` | `ramcopy` · `perrow` | Texture-upload fallback (GLES2 only) |
| `no-glclear` | — | Workaround for visual glitches on some hardware |
| `simulate-reads` | — | Workaround for visual glitches on some hardware |
| `render-self` | `auto` · `yes` · `no` | Workaround for drivers that cannot render to the same texture |
| `force-png-alpha` | — | Always use PNG alpha channels |
| `force-png-nscmask` | — | Always use NScripter-style masks |
| `detect-png-nscmask` | — | Detect PNG images that really use NScripter masks |
| `allow-color-type-only` | — | Script syntax: only accept colour-type colour arguments |
| `set-tag-page-origin-to-1` | — | Script syntax: `gettaglog` counts pages from 1 |
| `english` / `japanese` | — | Legacy language switches, kept for compatibility |

### Input

| Option | Value | What it does |
| --- | --- | --- |
| `enable-wheeldown-advance` | — | Mouse wheel down advances the text |
| `mouse-scrollmul` | number | Mouse scroll speed and direction (negative reverses) |
| `touch-scrollmul` | number | Touch scroll speed and direction |
| `force-button-shortcut` | — | Ignore the script's `useescspc` and `getenter` commands |
| `answer-dialog-with-yes-ok` | — | Make yes/no and OK/cancel boxes answer *yes/OK* automatically |
| `skip-on-cmd` | — | **macOS:** the Cmd key skips like Ctrl |
| `pad-map` | mapping | Custom gamepad button mapping |
| `prefer-rumble` | `sdl` · `libusb` | Preferred gamepad rumble method |

---

## `env[…]` — forced game settings

`env[name]=value` lines are read by the **game script** (not the engine) at **every launch** and
override what is stored in `gloval.sav`. Remove a line to give the setting back to the in-game
Config menu.

| Entry | Values | What it does |
| --- | --- | --- |
| `env[complete_episode]` | `1`–`8` | Marks episodes 1…*N* as completed and unlocks *N*+1 (sets `UMINEKOEND` to (*N*+1)×10 and marks earlier text as read) |
| `env[cg_unlock]` | `1`–`8` | Unlocks the picture box up to episode *N* |
| `env[bgm_unlock]` | `1`–`8` | Unlocks the music box up to episode *N* |
| `env[force_game]` | `rondo` · `chiru` | Starts in EP1–4 or EP5–8 mode (Chiru only once EP4 is finished) |
| `env[first_launch]` | `passed` · `force` | Skip / force the first-launch setup screens |
| `env[skip_title]` | `all` · `force` | Skip the title screen / always show it |
| `env[video_resolution]` | `1080p` · `720p` | Movie resolution |
| `env[control_interface]` | `kb` · `pad` | Keyboard/mouse or gamepad prompts |
| `env[textbox_type]` | `L` · `B` · `N` · `T` | Text-box style |
| `env[subtitles]` | `None` · `Translation` · `Romaji` · `Both` | Opening/ending song subtitles |
| `env[bgm_title_language]` | `English` · `Russian` · `Japanese` · `Romaji` | Language of track titles |
| `env[bgm_volume]` | `0`–`100` | Music volume |
| `env[effect_volume]` | `0`–`100` | Effects volume |
| `env[voice_volume]` | `0`–`100` | Voice volume |
| `env[text_speed]` | number | Text speed |
| `env[rumble_strength]` | number | Gamepad rumble |
| `env[lipsync]` | `true` · `false` | Lip-sync animation |
| `env[display_titles]` | `true` · `false` | Show chapter and track titles |
| `env[object_caching]` | `true` · `false` | Object caching |
| `env[skip_unread_dialogues]` | `true` · `false` | Skip also skips unread text |
| `env[wheel_down_hides_textbox]` | `true` · `false` | Mouse wheel down hides the text box |
| `env[steam_conventions]` | `true` · `false` | Same switch as above, under its Steam-style name |
| `env[legacy_op]` | `true` | Use the old opening movie |
| `env[sskip_turbo]` | `false` | Turn super-skip turbo off |
| `env[automode_hide_cursor]` | `true` | Hide the mouse cursor in automode |

---

## How-to recipes

> [!CAUTION]
> Before any of these: **quit the game** and **copy the whole save folder** somewhere safe.

<details>
<summary><b>Unlock an episode without reading the previous ones</b> — easiest way</summary>

1. Open `ons.cfg` in the game folder with a text editor (create it if it is missing).
2. Add `env[complete_episode]=N`, where *N* is the last episode you want to count as finished
   (e.g. `3` to unlock EP4).
3. Start the game once, check the scenario menu, then quit.
4. **Remove the line again** — otherwise it is re-applied on every launch.

</details>

<details>
<summary><b>Change progress, chapters or trophies in <code>gloval.sav</code></b></summary>

1. Open `gloval.sav` in a hex editor.
2. Walk the records from offset 0: each record is 4 bytes of number followed by text up to and
   including a `00`. The first record is variable 2500, the next 2501, and so on.
   Most records are empty (`00 00 00 00 00`), so the file reads like a long run of zeros with
   occasional text.
3. Landmarks help: the chapter flags 4500–4662 are a long, easy-to-spot run of `○`/`●` characters
   (`E2 97 8B` / `E2 97 8F` in UTF-8), each preceded by `00 00 00 00`.
4. Change the **number part** for numeric values (`UMINEKOEND`, trophies, clicks, time). Keep the
   4-byte size. For chapter flags, replace `E2 97 8B` (○) with `E2 97 8F` (●) — same length.
5. Save. `gloval.sav` has no checksum.

If you change the **length** of any text, every later offset moves — that is fine, as long as the
record still ends with `00`.

</details>

<details>
<summary><b>Set play time and clicks</b></summary>

Play time is variable **8732** (seconds) and clicks are **8730** for EP1–4; for EP5–8 use
**8799** and **8797**. Write the new values as 4-byte little-endian numbers, e.g. 10 hours =
36,000 s = `A0 8C 00 00`. Leave 8731/8798 as they are — the game resets them at launch.

</details>

<details>
<summary><b>Mark episodes as read for "skip read text"</b></summary>

`readlbl.sav` is tiny, so the cleanest way is to write it from scratch with one run:

| Bytes | Meaning |
| --- | --- |
| `01 00 00 00` | 1 run |
| `73 74 61 72 74 00` | starting at `start` |
| length as 4 LE bytes | `2C 1D 00 00` (7468) = EP1 · `58 39 00 00` (14680) = EP1–2 · `46 58 00 00` (22598) = EP1–3 · `7C 7F 00 00` (32636) = EP1–4 |

Labels outside the run become unread, so keep earlier runs if you want them.

</details>

<details>
<summary><b>Change the date shown on a save slot</b></summary>

1. In `saveN.dat`, bytes `0x06`–`0x0B` hold day, month, year (2 bytes), hour, minute.
2. Because `saveN.dat` has a checksum, recompute it afterwards (see [The checksum](#the-checksum))
   and write it into the last 4 bytes.
3. The text next to the slot comes from variable 3100 + *N* in `gloval.sav`
   (`` `DD/MM/YYYY HH:MM` ``) — change it there too, keeping the backticks.

</details>

<details>
<summary><b>Move saves to another drive or folder</b></summary>

1. Copy the whole folder (e.g. `C:\ProgramData\ONScripter-RU\UminekoPS3ficationEn`) to the new
   place.
2. Add `save=D:\Saves\Umineko` to `ons.cfg`. The game id is **not** appended to this path, so point
   it straight at the folder that contains `gloval.sav`.

</details>

<details>
<summary><b>Get saves out of (or into) iCloud Drive on Windows</b></summary>

- **Out of iCloud:** copy `%USERPROFILE%\iCloudDrive\ONScripter-RU\<game id>` to
  `C:\ProgramData\ONScripter-RU\<game id>` and add `disable-icloud` to `ons.cfg`.
- **Into iCloud:** copy the `ProgramData` folder into `iCloudDrive\ONScripter-RU\` and make sure
  `disable-icloud` is not in `ons.cfg`.

</details>

<details>
<summary><b>Find which line a slot is on</b></summary>

1. Open `saveN.dat` in a hex editor and look at the text column just after the long block of
   4-byte array values (around offset `0x8B00` in an EP1–4 save). There you will find, in order:
   the speaker name, the text-window image (`…msgwnd…png`), then the **label** — a short string
   such as `d14003` — followed by two `s32` values (line, command).
2. A `dNNNNN` label is a dialogue line. Find `*dNNNNN` in `game/main/umi*.txt` of the
   `umineko-scripting` repository to see the Japanese line, and the line at the same position in
   `story/epN/<language>/` for the translation.
3. The local variables give context without any searching: `$ep_id` (217) holds the episode name
   and `$name_chapter_save` (195) the chapter code, e.g. `3_op`.

</details>

---

## Interpretation pitfalls

- **Values from the end of an episode right after it starts.** At the start of every episode the
  script's `*log_generate` super-skips through the whole episode (`*umiN_op` → `*umiN_end`) to
  build the backlog. Graphics, sound and waits are ignored, but voice tags inside dialogue lines
  are not — so `lv_*`, `chapter_title` and `$TextCC12Flag` hold values from the episode's last
  scene, even if nobody has read it.
- **Unlocked is not read.** `UMINEKOEND` and the run in `readlbl.sav` also grow when an episode is
  unlocked from the menu or with `env[complete_episode]`. Real reading shows in the `●` chapter
  flags and the click counter.
- **Play time is added in steps** (see [Play time and clicks](#play-time-and-clicks)); the stored
  value can lag behind what you actually played.
- **Character codes are not variables.** `numalias kin,1` names a character; variable 1 is
  `scenario_Number`. The meaning depends on where a number is used.
- **Two numbering sets.** EP1–4 and EP5–8 use different variables for slot captions, counters,
  trophies and the `r` array. Check `CHIRU_MODE` (8084).
- **Scratch values.** `Free1`–`Free7`, `tmp*` and the strings inside counters are leftovers of the
  last menu calculation, not game state.

---

## Sources

Everything here was derived from the public source code and checked against real save files:

- [**ONScripter-RU**](https://github.com/umineko-project/onscripter-ru) — engine source:
  `Engine/Core/File.cpp` (slots, `readlbl.sav`), `Engine/Core/Parser.cpp` (`gloval.sav`, primitive
  types), `Engine/Core/ONScripter.cpp` (`envdata`, save path), `Engine/Core/Loader.cpp`
  (`ons.cfg`), `Support/FileIO.cpp` (storage folders, iCloud)
- [**umineko-scripting**](https://github.com/umineko-project/umineko-scripting) — game script:
  `script/umi_hdr.txt` (variables, arrays), `script/umi_ftr.txt` (menus, unlocks, `env[…]`),
  `game/main/` (scenes), `story/` (translations), `update-manager/update-manager.php` (script
  assembly order)
- [Umineko Project](https://umineko-project.org) · [*Umineko When They Cry* on Wikipedia](https://en.wikipedia.org/wiki/Umineko:_When_They_Cry)

*Umineko no Naku Koro ni* © 07th Expansion. This document describes file formats only and contains
no game content.
