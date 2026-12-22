# Title music and the attract cycle (SLUS_008.75)

The shell's title step (overlay 0x80165498) starts the title music with `Music_play(0x43, 0xD, 0)` (0x8002B8B4):
CdlSetfilter, CdlDemute (0x0C), ReadS (0x1B) at the track's first sector. It records the first sector in `Music_sector`
0x800B4F10 and the last in `Music_endSector` 0x800B4F0C and sets `Music_playing` 0x800B4EE8. The title waits
for Start while `Music_playing` is non-zero; at zero it returns and the front end starts a demo.

`Sys_service` (0x8005E234, every frame) ends the music: once `CdSync(1)` reports the last command complete
and `CdLastCom()` (0x80086BF0, the byte `Cd_lastCommand` 0x800B3B31 that `CD_cw` stores) is GetlocP (0x11),
it reads the absolute position from the result (`Cd` result +5) into `Music_sector` unless Getstat shows a
seek (0x40), then fires the next GetlocP. When `Music_sector` reaches `Music_endSector` it clears
`Music_playing`, sends CdlMute (0x0B) and CdlSeekP (0x16) to the sector at 0x800B4EDC, never a Pause, so the drive's
seek is what stops the read, and after 30 frames (`0x800B4EE0`) replays a queued track.

`Music_stop` 0x8002B88C ends a playing track early: it copies `Music_sector` over `Music_endSector`, so the next
`Sys_service` takes the same Mute and Seek. It is called from 0x8002C33C, 0x80042E30, 0x80049BD0, 0x800593B4 and
0x8006E7AC.

The front end picks the demo from the table at overlay 0x80166618 indexed by the byte 0x800B4F30 (wraps at 4):
`dem1_t`, `dem3_t`, `dem2_t`, `dem4_t`; it writes the name to 0x800A568C and sets `Demo_playback` 0x800B5778.

`dem1` has no world. Its script `dem1_t.trg` names only `Dem1_L` (11,140 bytes in CD.WAD; `l1a1_l` is
346,996), `Dem1_O` and `Dem1_G` (7,848 bytes, two meshes), and the actors `henchman`, `thug`, `expgrnd`:
the henchmen and Spider-Man fight on black. `Dem2_L` is as small (16,740 bytes, not yet seen running); `dem3` draws a
rooftop (`Dem3_L` 165,892 bytes); `dem4` loads `L5A5_L` and `L5A5_O` from the game's own level.
