# The web button's moves and the button setup

Read from the code 2026-12-24. Offsets are bytes into the player record; Spider-Man 1 (SLUS_008.75), then Enter Electro (SLUS_013.78).

## `Player_web` 0x8004D518, 0x8005565C

Called for the player while he stands or runs (in Enter Electro in the air too); answers 1 when it started a state. It reads the web button
(pad record +0x110) and the stick bytes `Player_readStick` left: down positive at +0xF4D / +0xFBD, right positive at +0xF4E / +0xFBE.

| direction | state | move |
|---|---|---|
| down | 0x8000 | yank; right or left at that moment is the side (+0x530: 2, 1) |
| up | 0x10000 | impact webbing |
| left | 0x800000 | spikes; spends 0x400 web; not on a wall |
| right | 0x20000000 | dome; spends 0xC00 (4000 in Enter Electro); not on a wall |
| none, with punch or kick held | 0x2000000 | grab |
| none | 0x4000 | web trap |

+0x8EC / +0x930 is set once a press was seen. +0x8F0 / +0x934 is set when that press came in a run (state not idle, a direction held, more
than 6 frames under way, +0xFE0 / +0x1058); then the directions held are left out (+0x8F4 / +0x938) and a web trap comes instead.
Enter Electro also wants the press edge (+0x111) and, in the air (states 0x406), knows only impact webbing and the trap.

## The button setup

`Pad_read` fills the mapped records +0x100..+0x130 (jump, web, punch, kick) through four words of pad masks: at 0x800A4F34 /
0x800B2B08 for a digital pad, the next four for an analog one, which CONTROLLER CONFIGURATION writes; in kid mode the stock four at
0x800A4DE4 / 0x800B29B8 (Cross, Triangle, Square, Circle).
