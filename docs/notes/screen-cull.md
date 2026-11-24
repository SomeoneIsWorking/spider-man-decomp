# Spider-Man screen window and culls (SLUS_008.75)

`View_publish` (0x80075D0C, called once per frame from `Render_walk` at 0x8002BE0C) takes the camera and the
screen window `w` (u16 fields) and stores the window pointer at gp+0x1124 (`Screen_window`, 0x800B5918).

| field | what |
|---|---|
| w[0] | right |
| w[1] | bottom |
| w[2] | left |
| w[3] | top |
| w[4], w[5] | near z, far z |
| w[6] | lens divisor |
| w[7] | H, written: `(((w[0] - w[2]) / 2 << 12) / w[6] << 12) / [gp+0x1140]` |
| w[8], w[9] | OFX `(w[0] + w[2]) >> 1`, OFY, written |

It then builds the frustum planes at 0x800AA8DC.. from the half-width `(w[0] - w[2]) / 2`, the half-height and H,
rotates them by the camera, and calls `SetGeomScreen(w[7])` and `SetGeomOffset(w[8], w[9])`. Every field is read
zero-extended, so a window wider than the retail centre allows needs `w[2] = 0`: OFX moves with the span.

## Readers of the window's x bounds

Each is hand-written assembly that transforms a vertex list (RTPS per vertex), stores SXY and view z, and ORs a
6-bit outcode: bit 0 `right < sx`, bit 1 `sx < left`, bit 2 `bottom < sy`, bit 3 `sy < top`, bit 4 `z < near`,
bit 5 `far < z`; a vertex behind the eye (z < 0) inverts bits 0-3. The returned AND of all outcodes rejects a
polygon list wholly outside one edge. `right` and `left` are loaded by `lw` and `andi 0xFFFF`.

| function | caller | note |
|---|---|---|
| `Clip_outcodes` 0x8007C2AC | 0x80077D64 (from `ObjectList_draw`) | flag 0x10 on a vertex takes a billboard path (NCLIP, GPF) |
| 0x8007B628 | 0x80077A48 | plain list; IR to `[0x800B58F4]`, SXY and z to `[0x800B58F0]` |
| 0x8007B798 | 0x80077C08 | 12.4 packed vertices; flag bit 1 reuses a cached vertex, bit 0 caches one at `[0x800B5940]` |
| 0x8007B9CC | 0x80077C08 | as 0x8007B798 with 16-bit vertices |
| 0x8007BE90 | 0x80077B9C, 0x80077E5C | |

### Flagged words

`Project_flagged_offset` 0x8007F278 (from 0x80077B00; a list moved by the x, y, z offsets at a2, translation
cleared), `Project_flagged12` 0x8007BBD4 and `Project_flagged16` 0x8007BD04 (from 0x80077CC4; the 12.4 and 16-bit
lists, caching flag-bit-0 vertices down from `[0x800B5940]` and taking flag-bit-1 ones from 0x1F8003F8 minus their
first word) write one word per vertex to the scratchpad at 0x1F800000, view z at +6. The word is SXY with:

| bit | meaning |
|---|---|
| 0-13, 16-29 | sx, sy; bits 13 and 29 are their signs, read as left of x 0 and above y 0 |
| 14, 30 | `~(SXY - word0)`: beyond right, beyond bottom (word 0 is `bottom << 16 \| right`, subtracted as one word) |
| 15, 31 | from `IR3 - (far + 0x80000000)`; bit 31 set is nearer than far |

They return the AND of the words. 0x80077B00 drops the list on any of 0x6000E000, 0x80077CC4 on 0x60006000; both
then call `Faces_write_flagged` 0x8007F394. A face is dropped when its four words AND to bit 31 clear or to any of
0x6000E000, when its first word has neither side bit (0xC0), or when the two NCLIPs over the words shifted left by 2 (vertices
0-2, then 1-3) both face away (`[0x1F8002D4]` mirrors the winding). It is written as an F3/F4/FT3/FT4/G3/G4/GT3/GT4 packet (flags 0x10 triangle,
1 textured, 0x800 gouraud through the colour table `[0x800B5914]`) with the words themselves as its vertices,
depth-cued by `(max z - [0x1F800284]) << [0x1F800294]`, sorted at max z plus a bias (`[0x1F8002C4]`, `[0x1F8002B4]`,
`[0x1F800344]` by flags 0x2000/0x4000), and followed by the fog face 0x8007CD44 when that depth and `[0x1F800354]`
allow.

The subdivision face writers 0x8007D978 / 0x8007DDC8 build the same words for split vertices from window word 0,
loaded at 0x8007D1E0 into s4 beside 0xBFFFBFFF in s5.

A wider screen that keeps OFX at 256 needs left below 0. Every reader above rejects a vertex left of x 0; in the
flagged words the left test is the coordinate's own sign bit, so no word value can express a negative left edge.
