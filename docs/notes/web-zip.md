# Wall crawl, zip line and the web zip mod (SLUS_008.75)

Offsets are bytes into the player record (`Player_list` 0x800B5268 holds it).

## Pad
`Pad_read` 0x8006B514 fills 16-byte button records at `Pad_buttons` 0x800A4DF4 (+0 held, +1 pressed
edge, +4 held frames, +8 released frames): +0 triangle, +0x10 square, +0x20 circle, +0x30 cross,
+0x40 L1, +0x50 L2, +0x60 R1, +0x70 R2, +0x80 left, +0x90 right, +0xA0 up, +0xB0 down, +0xC0 L3,
+0xD0 R3, +0xE0 start, +0xF0 select; +0x100..+0x130 the mapped jump/web/punch/kick. +0x168/+0x169 the
analog stick, used while +0x16C == 0x73. The player's record pointer is +0xF28. R1 (+0x60) is read only by
`Player_zipLine` (0x8004DD9C); select, L3 and R3 are never read by player code.

## Crawl
`Player_update` 0x8003EC34 is the per-frame state machine; +0xF3C is one-hot: 1 idle, 0x10 walk/crawl,
0x1000 surface transition (`Player_surfaceTransition` 0x8004BED4), 0x2000 climb over an edge
(`Player_climbOverEdge` 0x8004BC98), 0x40000 zip line. +0xBC4 set: on a wall or ceiling; +0x8F8 set: wall
frame. Surface normal halfwords +0xA4 (unit 0x1000, -y up). `Player_readStick` 0x8004AB30 decodes the
stick into +0xF4D/+0xF4E (up 0x81) from the analog pair or the d-pad; on a wall it is surface-relative, so
up crawls straight up. The walk speed factor is 0x1A on walls, 0x28 on the ground; a crawl moves 13 world
units per logic frame. `Body_move` 0x800368D4 integrates velocity +0x60 and runs the surface-follow rays
and the edge probe; a surface whose flags (+0xE) have bit 2 blocks, bit 2 with 0x800 sets +0xC20, which
`Player_climbOverEdge` turns into state 0x2000.

`Player_lockControl` 0x8004FAF0(player, fields) sets +0xF38; `Player_tick` 0x80053360 counts it down by
the frame delta and clears the pad records while it runs, and `Player_readStick` reads no stick. Level
scripts set it with op 0xA3 (`Level_runScript` 0x8005C7EC): the l1a2 building wall locks control for
0x129 fields at y -4877, which reads as the crawl stopping there.

## Zip line
`Player_zipLine` 0x8004DD4C (refused while +0x900, +0xF68 or +0x548 is set): while R1 is held it casts
`Ray_begin` 0x80072CF4 / `Ray_cast` 0x80075310(ray, 1) 0xC00 units along the facing normal and refuses a
hit surface with flag bit 2 unless its normal's y is under -0xA29; `Zip_validate` 0x8004FB2C checks the
rest. Ray: start +0, end +0xC, hit +0x68, point +0x6C, normal halfwords +0x78, surface +0x80; 0x90 bytes.
In the crawl state it is called only off walls (+0xBC4 == 0), and on a wall it aims along the wall's
normal, so it never climbs a wall. The airborne line: `Heap_allocZeroed` 0x80058CE4(0x138),
`WebLine_init` 0x800217A8, line +0xF4 = player +0x5EC, line +0xFE = 0, player +0x918 = 8, +0xF2C = 1,
`Web_fire` 0x80052B20(player, 0, 0x80, &anchor, 1, &normal) (spends fluid through `Web_spend`
0x80048BB4), +0xF2C = 0, +0xF8C = line. `WebLine_aim` 0x800218E0(line, &hand, &anchor, 0, splat,
&normal) moves the ends; `WebLine_release` 0x80021B88 lets it go and the owner clears +0xF8C. The hand is
`Object_partPosition` 0x80073E18(&out, player, 2).

## Forward and aimed zips
Read from the code 2026-12-22, not watched in play.

- R2 (`0x8004E370`) looks for a swing anchor. Where the player code tries it with none found, `Player_zipLine` (R1) is
  tried next, then `0x8004E01C`: R2 again, one ray 0x800 units forward and slightly along the facing normal, which
  enters the zip state 0x40000 on a hit that passes `Zip_validate`. That is a zip to the wall ahead.
- Holding L1 (+0x40) for 0x10 frame units starts the targeting mode (`0x800500B0`; +0x900 set; `0x80050388` leaves it
  on release). There the stick turns the view, and a press of R2 (jump in kid mode) sets +0x544.
- `0x80050450` runs the targeting mode: a ray from the view, the hit kept at +0xEDC and its normal at +0xEBC, the
  marker's colour at +0xF04 (0x202080 nothing usable, 0x208020 usable, 0x802020 an object). With +0x544 set and the player
  idle (+0xF3C == 1) a surface that takes a swing (`0x8004FC60`) starts one (0x100); one that only passes
  `Zip_validate` within 0x800 units starts the zip (0x40000).
- `Zip_validate` wants the point more than 0x40 units off the player's own surface, so none of these can run along the
  wall he is on.
- `0x8004FC60` takes a surface as a swing anchor when it is not a floor (normal y under 0xD49), 0x200 to 0x1000 units
  away, without flag bit 2, with +0x8FC clear, and the line to it rises less than about 45 degrees. So an aimed R2 zips
  only to a surface nearer than 0x200, or steeply above, and swings from the rest.
- On a wall: crawling (state 0x10 with +0xBC4 set) tries neither R1 nor R2. Clinging still (state 1) tries both: R1
  along the wall's normal, wall to wall; R2 along the facing direction, so up a bare wall it hits nothing.
- L2 zips nothing in this build: its press toggles bit 0 of +0x580 in costume 5 only (`0x800B5280`), and held it turns
  the camera to the object at +0xF90.

## The zip state
State 0x40000 in `Player_update`. Its callers write the target +0xEDC (three words), the target's normal +0xEBC (three
words), the start +0x55C, +0x90C (1 when aimed), clear the turn word +0xF14, and set the animation.

- From the ground or a wall it opens with the start animation (0xFA on the ground, 0x104 on a wall). When that ends
  (+0x13E) it fires the line at the target and sets animation 0x10E. An airborne zip fires at once and starts 0x10E at
  frame 0xD.
- Past frame 0xC of 0x10E it releases the line, clears the on-wall word +0xBC4 and flies: every frame the velocity is
  0xF0 along the line to the target.
- He has arrived when he is past the target's plane (the vector from the target to him has a negative dot product with
  the normal) or nearer than 0x80 units. He is then put at the target plus the normal times the radius +0xFCC, takes the
  target's normal, turns away from the start and plays 0x110. On a wall he faces along the way he flew when that runs
  along the wall.
- Jump (+0x101) drops him out of it, and so does a collision older than five frames.

The targeting mode's press word +0x544 is only taken while the view neither moves in (+0xDD0) nor out (+0xE00) and
+0xF84 is clear.

## The web zip mod
psx-spider-man `game/runtime/web_zip.cpp`, both titles. R2 pressed on a wall, crawling or still, starts this state up the
wall. R1 pressed in the targeting mode sets +0x544 and, for that update, `Swing_validate` answers no and `Zip_validate`
answers for the whole 0x1000 of the aim ray. A target on his own wall, which `Zip_validate` refuses, is flown to at his
own distance off the wall and swapped for the point on the wall at the end.

## Enter Electro (SLUS_013.78)
The same engine. Matched by instruction shape against the routines above (calls and immediates aside):
`Player_update` 0x80045C30, `Player_readStick` 0x800528CC, `Body_move` 0x8003CAB4, `Ray_begin` 0x8007F2D4,
`Ray_cast` 0x800818F4, `Player_zipLine` 0x80055F40, `Zip_validate` 0x80058148, `Heap_allocZeroed`
0x80062B64, `WebLine_init` 0x80024EC4, `Web_fire` 0x8005B8D8, `WebLine_aim` 0x80024FFC, `WebLine_release`
0x80025448, `Object_partPosition` 0x800803FC; the player record pointer is `Player_list` 0x800C21F4. `Pad_read`
0x80076730 is Spider-Man 1's word for word and reads the analog pair while the pad reports 0x73; the pad
record's button and stick offsets are unchanged.

The player record grew: velocity +0x48, surface normal +0x8C, `Player_zipLine` blockers +0x944, +0xFD8,
+0x560, wall frame +0x93C, on-wall +0xC08, line kind +0x95C, pad record +0xF90, firing +0xF94, control lock
+0xFA8, state +0xFAC, line +0x1000; the stick bytes are +0xFBD/+0xFBE. `Player_zipLine` first clears +0x1084,
allocates a 0x120-byte line, and clears its halfwords +0xDC (a web kind 0..3 that `WebLine_aim` picks its colour
and splat by) and +0xE6 where Spider-Man 1 copies the player's tint word. `Ray_begin` writes up to
+0x90, so the ray is 0x94 bytes. The wall band constants (-0xA28, 0xD48) and the crawl factor 0x1A are the same.

The rest matches the same way: `Player_zipAhead` 0x80056208, `Player_swing` 0x80056554, `Swing_validate` 0x8005827C, the
targeting mode's `Aim_begin` 0x800587C8, `Aim_end` 0x80058AC8 and `Aim_update` 0x8005914C, `Anim_set` 0x8005F820. Player
words, Spider-Man 1 to Enter Electro: animation +0x126 to +0x10E, its frame +0x124 to +0x10C, its end +0x13E to +0x126,
target +0xEDC to +0xF40, target normal +0xEBC to +0xF20, start +0x55C to +0x578, aimed +0x90C to +0x950, turn +0xF14 to
+0xF78, radius +0xFCC to +0x1044, press +0x544 to +0x55C, view in +0xDD0 to +0xE1C, view out +0xE00 to +0xE4C, web object
+0xF84 to +0xFF8, marker colour +0xF04 to +0xF68. The zip's animation numbers are the same.
