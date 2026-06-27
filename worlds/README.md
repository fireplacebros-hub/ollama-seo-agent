# worlds

TruScript scripts for TruWorlds.

## generic-castle.truscript

Builds a plain, square medieval castle in the world the script is attached to:

- a square curtain wall with crenellated battlements,
- a tower at each of the four corners,
- a gatehouse (wooden door + stone lintel) in the front wall,
- a central keep, and
- a flag on top of each tower and the keep.

### Running it

Attach the script to an object in a TruWorlds world and run the world. All the
geometry is built from anchored `Part`s parented to the `world` global, so it
appears immediately and does not move.

### Assumptions about the host

TruScript itself is host-agnostic (see the language spec), so this script relies
on the conventional TruWorlds host types and globals:

- `world` — the world the script runs in (used as the parent for parts),
- `Part` — a building block with `Name`, `Anchored`, `Size`, `Position`,
  `Color`, and `Parent` members,
- `Vector3` — position/size, and `Color3` — RGB colour with components in `0..1`.

If your host names these differently, adjust the `block` helper near the top —
every part is created through it, so that is the only place that touches the
host API.

### Customising

The constants at the top of the script (`HALF`, `WALL_H`, `TOWER_H`, `KEEP_H`,
`GATE_W`, …) control the size of everything. Change them to make the castle
bigger, taller, or wider; the rest of the script scales off them.
