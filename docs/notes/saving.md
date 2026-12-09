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

## The stage-boundary prompt

Main mode 3 (a level change) bumps the finished level's completion count and, when gp+0x74C is zero or the level
row's flag 2 is set, calls `Save_prompt` 0x8006F294: "SAVE GAME PROGRESS ?" with NO / YES, a frame loop until a
button. YES loads the shell (`Overlay_load("shell", 1)`), runs entry 1 and unloads it (`Overlay_unload`); NO or a
finished save returns to main, which starts the next level.
