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

## The web zip mod
psx-spider-man `titles/spiderman1/web_zip.cpp`: R1 pressed while crawling a wall fires that line up the
wall and holds stick-up through `Player_readStick`, with `Body_move`'s velocity six times the crawl
along the wall's up tangent (78 units per frame, under the edge probe's reach). The crawl's own
collision, transitions, script locks and climb-over end it.
