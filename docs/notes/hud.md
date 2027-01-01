# The HUD and the pause screen

Addresses are Spider-Man 1's (SLUS_008.75), then Enter Electro's (SLUS_013.78). Both games lay these out for a 512 by 240
screen and take their packets from the packet cursor (0x800B54B0, 0x800C248C).

## Hud_draw 0x80067D88, 0x80072B88
Called once from `Render_walk`. In order: `Hud_drawTimer` 0x800662E8, 0x80071364, centred from x 0xD6; the word "Demo" at
x 0x3A; `Hud_drawCompass` 0x800671AC, 0x800721E4, round x 0x1B0; the cartridge, its count, the health bar and the web
fluid tube, all left of x 0x80; and `Hud_drawBossBar` 0x80067768, 0x800727A0, from x 0x119 to 0x1E6.

## The pause screen
`Render_walk` ends with `Pause_drawBacking` 0x8006A6F0, 0x8007590C (only while paused) and `Pause_drawMenu` 0x80017AF4,
0x8001935C. Enter Electro has a second walk that ends with the same two.

- `Pause_drawBacking` turns every packet of the ordering table grey, then calls `Pause_drawEmblem` 0x8006A21C, 0x80075438.
- `Pause_drawEmblem` draws one half of a mesh twice, mirrored about x 256: 40 flat blended triangles and quads, red for
  the emblem and blue for what is round it. The vertices are (x from the centre, y) halfwords at 0x800A4C14, 0x800B27E8,
  the faces bytes at 0x800A4CF4. Every vertex with x 256 lies on the side of the screen and belongs to blue faces only.
- `Pause_drawMenu` runs in play too, for the demo caption and the game over text. Paused, it draws the menu box, its band over all 512 columns, and the streak behind the button line: `Bar_draw`
  0x8006D34C(x, y, width, height), one gouraud textured quad from x 0x200 to 0xF0, bright at the side of the screen.

# The Spider-Armor (Spider-Man 1)

A pickup of kind 0xD (`Powerup_take` 0x8001E514) calls `Player_setArmour` 0x800489D4(player, 1): the armour's strength goes to the
player's +0x5F8 (600, 200, 100 or 80 by difficulty), +0x5F0 and gp+0xA7C are set, and the HUD's face and health bar turn blue.

- `Costume_swapArmour` 0x80046EEC(on) exchanges the suit's 13 texture rects and CLUT rows (the list at 0x80099A18, which `Costume_set`
  fills) with those of the armour's file (gp+0xA88): each is read back from VRAM into the file's copy and the other one sent. gp+0xA80
  says which is in VRAM.
- Damage comes off +0x5F8 first; below zero `Player_setArmour(player, 0)` puts the suit back (`FUN_8004AF84`).
- `Player_destroy` 0x800484A0 at a level change (mode 3) keeps it in the game record: `Game_armour` 0x800A5701 and what is left of it,
  `Game_armourLeft` 0x800A56D8. The player made in the next level (`FUN_80047DF8`) puts it on again.

Pickups are type 5 nodes of `<level>.trg`, the kind at +2. `l1a4_t`, the last level of the bank, has one armour (node 349, at
1224, -1996, 2900), so `l2a1_t` can begin with a white suit and a blue HUD.
