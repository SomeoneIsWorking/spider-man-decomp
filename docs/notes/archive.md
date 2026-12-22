# The disc archive (both titles)

`CD.WAD` holds every asset and module, `CD.HED` its directory: one entry after another, each a NUL-ended name padded with
NULs to a multiple of four bytes, then the file's byte offset in `CD.WAD` and its size (little-endian words). A 0xFF byte
ends the list. SLUS_008.75 has 616 entries, SLUS_013.78 634.

## `title.bmr`, the title screen's painting

245768 bytes: 512x240 pixels of raw BGR555, eight bytes more than the pixels, shown at 4:3. Columns 510 and 511 hold the
first pixels of the next row (in row 0 two stray words), and the bottom row is off-colour noise, so the picture is
510x239. The painting has "PRESS START" in it.
