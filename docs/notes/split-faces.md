# Near faces drawn in pieces

Read from the code 2026-12-24. Addresses are Spider-Man 1 (SLUS_008.75), then Enter Electro (SLUS_013.78), whose code is the same but for its
globals. The plain face writer splits a face near the eye into a grid of small ones, which hides how the console's flat texture mapping bends a
large polygon.

| function | Spider-Man 1 | Enter Electro |
|---|---|---|
| `Split_setup`: saves the writer's registers, picks the cell count in a2 (at most 17, at least 7 when it falls below 8) and 0x1000 / a2 | 0x8007D170 | 0x800897B0 |
| `Split_fillFirst`: the grid of a triangle, or of a quad's first half | 0x8007D4A0 | 0x80089AE0 |
| `Split_fillSecond`: a quad's second half | 0x8007D4E8 | 0x80089B28 |
| `Split_fill`: the loop both end in | 0x8007D33C | 0x8008997C |
| `Split_sealTriangle`, `Split_sealQuad` | 0x8007D57C, 0x8007D5C0 | 0x80089BBC, 0x80089C1C |

The grid is at 0x1F800000: rows 0x80 apart, columns 0x10. A vertex has its flagged SXY word (`screen-cull.md`) at +0, u and v at +8 and its
colour at +0xC. Its view z is kept in a table beside the code, for the faces sorted piece by piece (face flag 0x400).

`Split_fill` puts the three corners' view positions in the rotation matrix as its columns, their texture coordinates and colours in the light
and colour matrices, and projects a weight vector for each vertex. So:

- the corners are the whole view units the vertex pass stored (IR, for the 16-bit lists shifted down by 4), not the projection's own;
- the weights step by 0x1000 / a2 cut to a whole number, and only the last corner is set exactly;
- u and v are cut to whole texels;
- the word is clamped (x to -0x1FE..0x3FE, y to 0x1FE at most).

A piece's corner can then lie one or two pixels off the face, most for a near one. The seals move each inner vertex of an outer edge one pixel
outward, which covers the crack to the next face on the console's pixels.

Corners: the fills take projected vertices at v1 plus s0, s2, s1 (first half) or s3, s2, s1 (second), and their texture coordinates in the
unsplit packet at t7, t8, t9. s6 bit 30 says the face has a texture, bit 31 that it has colours.

## Faces cut at the picture's edges

Read from the code 2026-12-30. `Clip_faces` (0x80077EC8; Enter Electro 0x80084508) takes a list with a vertex nearer than 0x8B. A face with flag
0x80 is cut at the near plane and the four edges of the picture and handed on as a polygon of 3 to 8 corners in 0x14-byte entries: SXY, view z,
view x and y, colour, texels. `Clip_write` (0x80079334; 0x80085974) divides by hand (H from the window, centre 0x100, 0x78) and shares the polygon out:

| corners | pieces |
|---|---|
| 3 | triangle 0 1 2 |
| 4 | quad 0 1 3 2 |
| 5 | triangle 0 1 2, quad 0 2 4 3 |
| 6, 8 | quads from corner 0 |
| 7 | quads from corner 0, triangle 0 5 6 |

`Clip_writeTriangle` (0x80079574) and `Clip_writeQuad` (0x80079DB8) make a 4 by 4 grid of vertices from index 0xDC of the projected and view
tables, 16 face records of 8 words on the stack with the face's own flags less 0xF000 (a quad also less 0x10), and call the plain face writer on them.

A face without flag 0x80, or one whose normal's y is below -3999 (a floor), goes to the plain writer whatever its corners' depths: the GTE's
divide saturates below half of H, so a corner nearer than that lands short of its place.
