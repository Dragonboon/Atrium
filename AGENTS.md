# Atrium: agent entry point

Scope: entire repository. Atrium is a portable Godot **4.7.2-stable** 3D authoring
addon for rooms, dungeons and building blockouts. The addon path is still
`addons/room_creator/`; existing plugin/class names are compatibility contracts.
The host supplies art, gameplay, controllers and navigation.

## Start with the affected owner

1. Inspect the authorized branch, HEAD, `git status --short`, `README.md`,
   addon `plugin.cfg` and `.github/workflows/godot-ci.yml`. Preserve user edits.
2. Record acceptance, source/state owner, reused mechanism, missing behavior,
   affected saved data/API and the smallest proof fixture before coding.
3. Trace config → planner → layout/validation → compiler → authoring UndoRedo →
   save/reopen. Read only applicable sections of the
   [detailed contract](docs/AGENT_CONTRACT.md); their constraints remain binding.

| Task | Start at | Proof |
| --- | --- | --- |
| Single rooms and native export | `addons/room_creator/`, `RoomAuthoring3D`, `RoomBlueprint` | `tests/room_creator_smoke.gd`, `tests/room_authoring_lifecycle_smoke.gd` |
| Topology, sockets, corridors, yaw | `addons/room_creator/src/next/dungeon/` | Relevant `tests/dungeon_*_smoke.gd`; physical capsule checks |
| Houses, algorithms, floors, stairs | `addons/room_creator/src/next/building/`, [building guide](docs/PROCEDURAL_BUILDINGS.md) | `tests/atrium_generation_smoke.gd`, `tests/atrium_stairs_smoke.gd` |
| Dock, picking, locks, overrides, stamping | `addons/room_creator/src/editor/`, dungeon authoring facade | [Editor workspace](docs/EDITOR_WORKSPACE.md), `tests/editor_integration/plugin.gd` |
| Scope and limitations | `README.md`, [detailed contract](docs/AGENT_CONTRACT.md) | Current implementation/tests; roadmap entries need independent proof |

## Preserve these boundaries

- One source layout; dock/preview/bake are derived views, not independent models.
  Prefer native Godot and existing helpers to parallel managers.
- Validate a duplicate before committing through UndoRedo. Failure must preserve
  source, user children, locks and prior valid preview/bake. Multi-floor edits
  must validate the whole building, including stair access.
- Keep reciprocal stable sockets, real doorway offsets, local deterministic RNG,
  bounded attempts and physically traversable geometry. OBB clearance is
  insufficient proof of capsule passage.
- Current multi-floor generation uses cardinal procedural shells; single-floor
  yaw/off-grid remains separate. Do not promise arbitrary 3D stacking.
- Preserve serialized fields, enum IDs, UIDs, defaults and fingerprints. Schema
  changes require migration fixtures; never mutate shared presets as session state.
- Generated preview/bake nodes stay transient without edited-scene ownership.
  Explicit native export writes a separate deliverable; exporting again replaces
  that target. Do not replace the user's `examples/dungeon_authoring.tscn` to
  make tests pass or imply arbitrary native edits flow back into source.
- Keep `addons/room_creator/` independently installable. Root tests, docs and
  example assets must not become required runtime dependencies.

## Progressive verification

Run from the repository root with the pinned engine:

```sh
godot --version
godot --headless --path . --editor --quit
godot --headless --path . --script res://tests/atrium_generation_smoke.gd
godot --headless --path . --script res://tests/atrium_stairs_smoke.gd
```

Choose affected smoke scripts first; use the workflow for the full geometry/editor
matrix. Source/geometry changes require deterministic fixtures, rejection rollback,
real capsule passage and save/reopen as relevant. Editor changes also require
graphical UndoRedo and plugin disable/re-enable checks. Packaging changes require
an addon-only host. Docs-only changes need path/link review, not runtime retests.
Static import, headless assertions and graphical/physical checks prove different
things; report precisely which occurred.

## Deliver a reviewable result

Implement a failing reproduction and smallest coherent fix. Trace real scene and
signal wiring; name references are not integration proof. New shared abstractions
need two independent use cases. Avoid unrelated refactors and speculative options.
Check invalid resources, repeated actions, teardown and user-owned data where
affected. Never claim measured performance or platform support without evidence.

Update affected public docs/contracts, report exact checks and limitations, and
publish only within authorization. For authorized main updates, record the starting
SHA, recheck HEAD and preserve concurrent work without force pushes. CI claims
must refer to the actual final commit.
