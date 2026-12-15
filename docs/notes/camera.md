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

psx-spider-man `titles/spiderman1/camera_blend.cpp` blends the eye and +0x1E4 in each 60 fps in-between at
`Camera_buildView` and composes the replayed tick's shake on top.
