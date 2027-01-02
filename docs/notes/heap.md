# The heap and the level unload (SLUS_008.75)

## Heap

`Heap_initLists` 0x800650C8 lays out two heaps from `Heap_descriptor` 0x8009C5B8 (begin and end of each): heap 0 is 16 bytes, heap 1 runs
from 0x800C65E4 to 0x801FE000. A block is two words, then its data:

| word | live | free |
|---|---|---|
| 0 | its serial, from `Heap_serial` 0x800B5594 | the next free block by address |
| 1 | bytes << 4, heap in the low 4 bits | the same |

- `Heap_alloc` 0x800651C8 (bytes, heap, must succeed): first fit by address. Heap 0 is served from heap 1. Heap -1 up to 0xA0 bytes comes from a
  pool of 100 blocks at 0x8009C5C8 (stride 0xA8, heap bits 0xF, free list `Heap_poolFree` 0x800B5598), and from heap 1 when the pool is empty. A block is split
  when more than a header would remain. New data is filled with 0x33333333.
- `Heap_allocZeroed` 0x80058CE4 (bytes) is operator new; `Heap_delete` 0x80058D40 is operator delete.
- `Heap_free` 0x800654E8, `Heap_shrink` 0x80065584 (data, bytes). Both end in `Heap_insertFree` 0x80064FA0, which joins the free blocks it touches.
- `Heap_used` 0x800B55B0 and `Heap_freeList` 0x800B55B8 hold a word for each heap. `Heap_full` 0x800B558C is set while heap 1's use is at
  `Heap_limit` 0x800B5590, 10,000 bytes short of it all.
- `Heap_reportFailure` 0x80065708 (bytes, heap) draws the request and the last blocks on screen and loops on `VSync(0)` for ever.

## Level unload

`Level_unload` 0x8006BE28 (what stays: 0 nothing, 1 the level's files) stops the sounds, calls `Level_destroyObjects` 0x8006BD50, frees the texts and files
and sets a few words back. `Level_destroyObjects` empties eleven lists in order with `List_destroy` 0x8006BCD4, the player's (0x800B5268) first, then the
effects (0x8002DCF4) and texts (0x8001A404). An object with flag 0x20 at +0x46 stays: another object destroys it.

After a full unload 20 blocks and 545,100 bytes are left, the same after every level visited. The pause menu (0x80017FC8) is not among what it
frees: it takes 0x8800 and 0x1800 bytes (0x80069D44), its menu 0x488 and 0x34, and frees them only as it closes.

## Scripts that wait

`Script_queue` 0x8005A7F4 puts a script in one of 16 places at 0x80099FC0; `Script_runQueue` 0x8005A844 runs them all once a frame, after the objects and
before the pause check, also while the game is paused.
