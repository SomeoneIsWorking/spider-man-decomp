# Spider-Man saving (SLUS_008.75)

Neversoft keeps one card file, `bu00:BASLUS-00875SPD` (`Card_fileName` 0x800967B4), one block, 0xA00 bytes from
`Card_fileBuffer` 0x800967CC:

| offset | what |
|---|---|
| 0x000 | the title frame and icon `Card_header` 0x80014DC8 fills ('SC', icon 0x11) |
| 0x200 | eight record slots of 0xB4 bytes (`Card_slots` 0x800969CC); a slot is empty when its first word is zero |
| 0x7A0 | 0x242 bytes shared by every slot (`Card_fileTail` 0x80096F6C), merged with `Game_tail` 0x800A51D0 |

A slot is a copy of the game record `Game_record` 0x800A5688 (0x2D words): word 0 is the checksum of words 1..0x2C
(shell + 0x15394: shift left, carrying bit 31 in, plus the word; the result with bit 0 set), +4 the level name, +0x3F
the save's name, +0x55 the per-level completion counts, +0x78 a game in progress (`Game_inProgress`), +0x7C the costume
(`Game_costume`).

Card work is in the resident image: `Card_write` 0x80014F00 (header, open with create, write, 0 on success; it
polls `Card_event` 0x80015530 across VSync(0) and retries with `Field_wait`), `Card_read` 0x8001505C (a missing
file reads as a zeroed buffer), `Card_free` 0x800154A0, `Card_delete` 0x80015724. `FUN_8001B460` publishes them in
gp+0x5B4..0x5C4; the shell calls them directly.

## The shell's card screens

`shell.bin` is relocated by `Overlay_load` 0x8001B990; its descriptor (`Overlay_list`) holds entry 0, the front
end (shell + 0x18038), and entry 1, the save list (shell + 0x16090). `Overlay_call` 0x8001BEC4 runs an entry.

- Save list (shell + 0x16090): stores the record checksum in the record, reads the card file, and on a slot copies
  the record into it, merges the tail (shell + 0x1531C, then the file's tail is copied over `Game_tail`) and
  calls `Card_write`; on failure it clears the slot's first word.
- Load Game list (shell + 0x15788, from the front end's MEMORY CARD page): on a slot whose checksum holds, copies
  it into the record, merges and copies the tail, calls `Record_apply` 0x8006D1C0 (difficulty, pad options) and
  `Costume_set` 0x80046B40 with the record's costume.
- Front end (shell + 0x18038): calls `Costume_set` (its first call returns to shell + 0x18090), then opens the main
  menu (shell + 0x82B4) on item 2, CONTINUE, when `Game_inProgress` is set, else on item 1, NEW GAME. CONTINUE
  leaves the shell; main starts the level the menu named (shell + 0x8230: the first level with the lowest
  completion count).

Every text the title shows is an entry of one table of string pointers, 279 from 0x80097760 ("game over"). The save
list's messages are entries 38..76, one text per line, drawn by `Text_draw` 0x80019A90(x, y, text, ...). Its states
(shell + 0x16228 up) show the check for 10 updates, then wait for the card's event. Entry 54, "memory card", is both the
last line of "do not remove memory card" and the title of the load and save page. The main menu's own item is two lines,
"memory" in the shell (shell + 0x1B63C) and entry 111, "card".

## The stage-boundary prompt

Main mode 3 (a level change) bumps the finished level's completion count and, when gp+0x74C is zero or the level
row's flag 2 is set, calls `Save_prompt` 0x8006F294: "SAVE GAME PROGRESS ?" with NO / YES, a frame loop until a
button. YES loads the shell (`Overlay_load("shell", 1)`), runs entry 1 and unloads it (`Overlay_unload`); NO or a
finished save returns to main, which starts the next level.

# Enter Electro saving (SLUS_013.78)

The same scheme under new addresses (gp 0x800C1764), traced in this build, not carried over from SLUS_008.75. One
card file, `bu00:BASLUS-01378`, 0x980 bytes from `Card_fileBuffer` 0x800A29E0:

| offset | what |
|---|---|
| 0x000 | the header `Card_header` FUN_800169FC fills |
| 0x200 | eight record slots of 0xB4 bytes (`Card_slots` 0x800A2BE0); a slot is empty when its first word is zero |
| 0x7A0 | 0x1E0 bytes shared by every slot (`Card_fileTail` 0x800A3180), merged with `Game_tail` 0x800B2DA4 |

A slot is a copy of the game record `Game_record` 0x800B3180 (0xB4 bytes, also main's level block: +4 is
`Level_name`): word 0 the checksum (shell + 0xE878 over the record), +0x3F the save's name, +0x56 the per-level
completion counts, +0x6E a game in progress (`Game_inProgress` 0x800B31EE), +0x72 the costume (`Game_costume`
0x800B31F2). `Card_write` 0x80016B28 (0 on success) and `Card_read` 0x80016CA8 are resident.

## The shell's card screens

`shell.bin` is relocated by `Overlay_load` 0x8001E8E4, which links its descriptors from `Overlay_list` 0x800C1D74
(gp+0x610), the next at +0x3C (+4 code base, +8 name hash, 0xBA6D4D02 for the shell, +0xC the entry table);
`Overlay_call` FUN_8001EE40(name, entry, a, b) runs an entry and `Overlay_unload` FUN_8001ED48 frees it. Offsets
from the shell's code base (0x80150300 in the traced load; psxport decomp manifest `spiderman2_shell`):

- Save list (entry 1, shell + 0xF5C0): the record checksum, the card file read, the record into a slot, the tail
  merge (shell + 0xE7C8: file tail, game tail), then 0x15E bytes from file tail + 3 copied over `Game_tail` + 3,
  and `Card_write`.
- Load Game list (shell + 0xEC6C): on a slot whose checksum holds, the record, the same merge and copy,
  `Record_apply` FUN_8007873C, `Costume_set` 0x8004E4B0(0x800C2908 table, costume + 1), then shell + 0xC124.
- Front end (entry 0, shell + 0x11F00): its first `Costume_set` returns to shell + 0x11F80; the main menu opens on
  item 2, CONTINUE, when `Game_inProgress` is set.

Its text table is 209 entries from 0x800A382C, in the same order with "now loading" added at 26, so the save list's
messages are entries 39..77. The main menu's "memory" is at shell + 0x147F4 and "card" is entry 113.

## The stage-boundary prompt

`main` case 3 calls `Save_prompt` FUN_8007A3C4 when the difficulty `Game_difficulty` 0x800C1F9C (gp+0x838) is zero
or the destination level row's flag word has bit 1 (e2m1, e3m0, e4m1, e5m1, e5m5, e6m1, e6m4). Its menu (record
0x800C1890, selection byte +0xE, 1 = YES preselected) waits in `Field_spin` returning to 0x8007A570. YES copies
the name of the row `Save_resumeRow` FUN_8007A6CC picks (the lowest completion count) over `Level_name` with
`String_copyN`, loads the shell (`Overlay_load(0x800C2954 "shell", 1)`), runs entry 1, unloads it, puts the name
back, and asks again while the list's done flag is 0. NO returns and the level loads.
