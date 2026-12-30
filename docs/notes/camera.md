# The game camera (SLUS_008.75)

`Camera_list` 0x800B5834 heads the camera's object list. `Render_walk` 0x8002BD5C begins with
`ObjectList_update` 0x8005A54C(&`Camera_list`, 0), which runs each record's update method (vtable +0x1C),
so the camera's per-frame update runs inside the draw, after the tick's logic. `Camera_create` 0x8006F948
builds a record (vtable 0x80095B90, update `Camera_update` 0x80071378) and counts it at `Camera_created`
0x800B5830 (gp+0x103C).

Camera record:

| offset | what |
|---|---|
| +0x4..+0xC | eye, 20.12 |
| +0x10 | angles from the eye to the target (`FUN_8005EE54`) |
| +0x80 | fields this frame |
| +0x104..+0x10C | the followed point, eased by +0x130..+0x138 sixteenths |
| +0x144..+0x14C | target |
| +0x170 | lens value `FUN_8007136C` returns, eased by +0x174/+0x178/+0x17C |
| +0x1E4..+0x1F0 | orientation quaternion x, y, z, w (0x1000 = 1), slerped each frame from +0x204 toward the wanted +0x1F4 by 0x3FF (`Camera_steer` 0x80070368; mode 7 copies +0x1F4) |
| +0x214..+0x220 | the orientation drawn: +0x1E4, or with shake (+0x270..+0x27E) composed by `Quat_multiply` |
| +0x2A0 | behaviour mode (3..8, 0xF..0x11) |

`Camera_buildView` 0x800701F0, the update's last call, writes the view `Render_walk` projects through:
the eye >> 12 at 0x800A575C and `Quat_toMatrix` 0x8006C64C(+0x214) at 0x800A578C, both in the view
record 0x800A5758 that `View_publish` takes. `Quat_slerp` 0x8006CB24(from, to, t 0..0x1000, out) takes the
shorter arc (it negates `from` in place when the dot is negative); `Quat_multiply` 0x8006C3CC(out, a, b).

psx-spider-man `game/replay/camera_blend.cpp` blends the eye and +0x1E4 in each 60 fps in-between at
`Camera_buildView` and composes the replayed tick's shake on top.

## Turning and following

| what | SM1 | Enter Electro |
|---|---|---|
| `Camera_steer`: slerps toward the wanted orientation, hangs the eye off the followed point, casts one ray for walls | 0x80070368 | 0x8007C448 |
| `Camera_follow`: mode 3, called by the boss modes too; wanted orientation from yaw and elevation | 0x80072428 | 0x8007E7BC |
| `Camera_setYaw`(camera, yaw, fields); 0 fields turns at once; the player code calls it every tick to pull the view behind him | 0x80071054 | 0x8007D16C |
| boss modes 0xF..0x11 (EE also 0x13) | 0x800726A8 | 0x8007EA3C |
| wanted elevation, 4096 a turn | 0x800B5828 | 0x800C2990 |
| orbit radius | 0x800B582C | 0x800C2994 |
| fields left of the yaw's turn | 0x800B5B60 | 0x800C2CAC |
| offset of the followed point | 0x800A573C | 0x800B3234 |
| set while a camera ray is cast | 0x800B5888 | 0x800C29E8 |
| targeting mode's pitch, yaw | 0x800B5374, 0x800B5384 | 0x800C2304, 0x800C2314 |

Record words (SM1; EE 0x18 less): distance +0x1D0, wanted yaw +0x236, drawn yaw +0x23A, which running directions are taken from.
`Camera_steer` leaves the wall ray out in modes 0x10 and 0x11 (EE also 0x12, 0x13), so the eye can pass a boss arena's wall.
Under 200 units from him it sets bit 0x800 of the player's first halfword, which draws him see-through.
The targeting mode's yaw runs to a quarter turn (0x400) either way. While the stick is pushed and the yaw is past it, `Player_update` turns
him by what is over (the other way round on a ceiling): `Player_turnTo`(player, `Player_heading`(player) + over, 0), 0x80053898 and
0x80053A54 (EE 0x8005C878, 0x8005CA34). That turn takes 10 fields, at most 0x200 in all off a wall: end heading +0xF0C (+0xF70), step a field +0xF10
(+0xF74), fields left +0xF14 (+0xF78). With no more fields left than the frame has, he faces the end heading at once.
With no stick push (+0xF4D down, +0xF4E right; EE +0xFBD, +0xFBE) a standing player's turn is ended before it is applied.
`Aim_update` takes a change of his heading off the yaw, against the heading it last saw (0x800B5390; EE 0x800C2320), so the view stays still.
Player words: wall frame +0x8F8 (EE +0x93C), ceiling frame +0x8FC (+0x940).

## Enter Electro

The same camera: `Camera_update` 0x8007D4C4 runs through `Object_updateList` 0x80064464(&`Camera_list` 0x800C299C, 0) at the
start of `Render_walk` 0x800316FC and ends in `Camera_buildView` 0x8007C2D0, whose view record is 0x800B3250. The record lost 0x18
bytes below +0x60, so every offset above from +0x80 on is 0x18 less: the orientations at +0x1CC (steered from +0x1EC toward
+0x1DC), the drawn one at +0x1FC, the behaviour mode at +0x288. `Camera_create` 0x8007B918 counts at 0x800C2998.
`Quat_slerp` 0x80078088 and `Quat_multiply` 0x80077930 are the same instructions.

## Cuts, both games

A scripted camera eases to a place over a set time, or snaps there: its one-shot word (SM1 +0x2AC, EE +0x294) set with the time left
(SM1 +0x2BC, EE +0x2A4) at 0 writes the wanted orientation over the unshaken one and over +0x204 / +0x1EC, the one `Camera_steer`
eases from. After a normal update that word still holds the orientation the last one ended on, up to sign (`Quat_slerp` negates its
start in place), so any other value says the game cut. The modes that snap are EE 0x8007DFA8, 0x8007E0F4 and 0x8007E394.

The behaviour mode says where the eye comes from. Modes 4, 5, 7 and (EE only) 0x14 place it at its own words (SM1 +0x24C, EE +0x234),
at once or over the time left. In every other mode `Camera_steer` (EE 0x8007C448) hangs it off the followed point by the unshaken
orientation. So when a script lets the camera go, the eye is at Spider-Man in one update while the orientation only begins to ease:
a cut that the orientation words do not show.
