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
