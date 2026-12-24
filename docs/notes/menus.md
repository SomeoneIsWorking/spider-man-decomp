# Menus, options and sound levels

Read from the code and seen in the running port 2026-12-24. Spider-Man 1 (SLUS_008.75), then Enter Electro (SLUS_013.78).

## The title menu, in the shell overlay

Offsets are from the loaded shell's code base.

| what | Spider-Man 1 | Enter Electro |
|---|---|---|
| main menu; answers 4 for OPTIONS | +0x82B4 | +0x4DEC |
| OPTIONS page; answers the next page | +0xCA84 | +0x6810 |
| frames without a button; a demo starts above 900 | 0x800B56F4 | 0x800C27B4 |

The OPTIONS page answers 0xE controller configuration, 0xF music and sound, 0x10 screen adjust, 0 back to the title menu.

## The menu object

| function | Spider-Man 1 | Enter Electro |
|---|---|---|
| `Menu_create` | 0x80016424 | 0x80017C6C |
| `Menu_open` | 0x800166A0 | 0x80017EF8 |
| `Menu_layout` | 0x80016960 | 0x800181B0 |
| `Menu_add` (menu, text) | 0x80016B30 | 0x80018380 |
| `Menu_show` | 0x80016BF0 | 0x80018438 |
| `Menu_hide` | 0x80016C2C | 0x8001846C |
| `Menu_isChosen` (menu, text): compares the text of the chosen row | 0x80016C64 | 0x8001859C |
| `Menu_draw` | 0x80016CA4 | 0x800185D4 |
| `Menu_update` | 0x800174CC | 0x80018D70 |

The chosen row is the byte at +0xE. The first row's text pointer is at +0x28; rows are 0x1C (0x20) bytes apart.

## The pause menu

`Pause_menu` 0x80017FC8 (called from 0x8002BD08), 0x80019848. Its state is the word 0x800B49D4 (gp+0x1E0), 0x800C18C4 (gp+0x160), and
the menu object's pointer the word after it. The row texts are reached through pointers: "Continue" 0x80097768, 0x800A3834, and
"Restart level" 0x8009776C, 0x800A3838. The text "options" is at 0x800B4B90, 0x800C1A7C.

## Sound levels

Each level is a live value and a copy in the saved record. `Record_apply` 0x8006D1C0, 0x8007873C copies the record's to the live ones.

| level | range | default | Spider-Man 1 live, record | Enter Electro live, record |
|---|---|---|---|---|
| effects (with the music in the first game) | 0..0x3FFF | 0x3000 | 0x800A5188 u16, 0x800A571C u32 | 0x800B2D5C, 0x800B3216 u16 |
| music | 0..0x3FFF | 0x3000 | | 0x800B2D62, 0x800B322A u16 |
| voice | 0..0xFF | 0xB4 | 0x800A518A u16, 0x800A5724 u32 | 0x800B2D5E, 0x800B321A u16 |
| movie | 0..0x7F | 0x40 | 0x800A5186 u16, 0x800A5720 u32 | 0x800B2D5A, 0x800B3218 u16 |
| mono | 0, 1 | 0 | 0x800B5520 u32, 0x800A5728 u32 | 0x800C25D4 u32, 0x800B321C u8 |

A level's music is a loop started again every few seconds, and takes its level then. Voices and the title music come from the disc and
take the voice level when they start.

## Textures by name

`Texture_table` 0x800A3A14, 0x800AFFE8: 512 lists, picked by the name's hash & 0x1FF. A record holds two corners' u, v with the CLUT at +0
and the texture page at +4, the other corners at +8, the hash at +0x14 and the next record at +0x20. The button pictures in the prompts are
0x58E8C48B (Cross) and 0x7FD1A1DF (Triangle), in both games.
