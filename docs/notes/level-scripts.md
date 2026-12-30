# Level scripts and scripted moves (SLUS_008.75)

Read from the code and from `l5a1_t.trg` 2026-12-30.

## `<level>.trg`

`_TRG`, a version word, the node count (+8) and one file offset a node (+0xC). The game keeps the node pointers at gp+0xBCC. A node
begins with its type; its links are a count and that many node numbers.

| type | what | links at | then |
|---|---|---|---|
| 1 | object: kind at +2 (0xCB a timer or trigger, 0x139 Venom, 0x192 a pane of glass) | +6 | flags to 0xFF, position (three words, on four bytes), angles, the object's own script |
| 3 | place | +2 | position |
| 6 | script | +2 | on four bytes: the hash of the mesh that starts it when he touches it (0: started by a link), then ops for `Level_runScript` 0x8005C7EC, ending 0xFFFF |
| 8 | restart point | +2 | position, name, ops |
| 12 | camera place | +2 | position, orientation |

Script op 3 starts the links (makes the objects, runs the scripts), 0xA signals linked objects that exist (object op 0x4281 waits for it), 0xBA goes to the linked camera place in that many fields, 0xA0 sets the
camera mode, 0xA3 locks control, 0xC7 starts a scripted move, 0xBF shows or hides level pieces by name.

## A timer

A kind 0xCB object whose script is `0x4280 n, 0x4100`: wait `n`, start the links. The update 0x8003E5BC counts `n` (+0x22C) down by the
fields of the tick (+0x80) and runs on in the tick after the one that found it at 0. So a wait lasts longer than `n`: at two fields a
tick `n + 2` at least, at three up to `n + 5`. A scene made of a chain of such timers takes longer the longer its frames are.

The chase through the building in `l5a1_t` (node 70, started by the flat mesh in the broken window at z 4510) depends on it: node 76
starts a chain of 38 timers that ends in node 209, the camera back behind him, while his own list runs him to the right by the street
camera, jumps him out of the lower window and swings him after Venom. On a console emulator at the retail rate, with Venom in the scene, 165 of its
frames last three fields: the camera comes back 1614 fields after the start, 4 after the jump. With every frame two fields it
comes back at 1557, 42 before the jump; he turns with the camera, runs into the side wall and crawls up it.

## A scripted move

Op 0xC7 (and object op 0x470E) hands the player a list, `FUN_80049D54`: +0x1A8 is set until it ends, +0x1B4 points into it, +0x1AC counts
fields since the last entry. An entry is the fields to wait (-1: none), an action and its words. `FUN_80049ED0` plays it from
`Player_readStick`, in his pad record: he moves as if the player pressed the buttons, by the camera's drawn yaw.

| action | words | |
|---|---|---|
| 1 | place | put there |
| 2 | place | run there; the list waits for the arrival |
| 3 | button, fields | hold a button of the pad record (8 left, 9 right, 10 up, 11 down, 16 jump, 17 web, 7 R2) |
| 5 | place, speed | carried there; the list waits |
| 6 | animation, fields | |
| 9 | fields | the list waits |
| 0xF | animation | the list waits for its end |
| 0x11 | | jump when on a wall |
| 0xFF | | end |

Enter Electro's word for +0x1A8 is +0x190.
