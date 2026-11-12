The map is generated, not hand-placed. `Editor/NexusProminenceBuilder.cs` is a Unity editor script that builds all ten rooms in the community SceneTools project. Edit its tables and run it again to change the map.

## What you need

- Unity 2019.2.6f1, the version SceneTools uses.
- The SceneTools project: [MPN-Modders/MPN_SceneTools](https://github.com/MPN-Modders/MPN_SceneTools). The madnesswright-scenes skill in [madnesswright](https://github.com/m4bwav/madnesswright) covers setting it up.
- Python with Pillow, for the decals and the preview.
- A madnesswright clone next to this repository, for `mpn.py`.

## Repository layout

| Path | What it is |
|---|---|
| `Editor/NexusProminenceBuilder.cs` | The generator. The `Rooms` table at the top holds rooms, sizes, cover and enemies. |
| `Editor/NexusBatch.cs` | `SyncAndBuild`: SYNCH VISUALS on room 1, save, compressed bundle build, for batch mode. |
| `Editor/NexusShots.cs` | `Render`: one picture per room, and with `-corners` a check that the camera reaches every corner. |
| `tools/make_decals.py` | Draws the wall signs and splats into the template's texture folder. |
| `tools/make_preview.py` | Builds the Workshop preview from the room shots. |
| `NexusProminence/info.txt` | The mod's name and description. The built `.sobj` goes beside it and is not committed. |
| `workshop/` | The Workshop description, preview and change notes. |

## Build in the editor

1. Copy the three files in `Editor/` into `<SceneTools>/Assets/Editor/`.
2. Run `python tools/make_decals.py <SceneTools>/Assets/Templates/NexusProminence/Tex`. Without it the signs and splats are skipped with a warning.
3. Menu **Madness > Templates > Build Nexus Prominence _PG**. It writes `Assets/Scenes/NexusProminence_PG.unity` (asset label `nexusprominence`) and materials under `Assets/Templates/NexusProminence/`. It asks before overwriting.
4. Select `Room_01_StreetCheckpoint`, press SYNCH VISUALS and look through each room.
5. Lint the scene: `mpn.py scene-lint Assets/Scenes/NexusProminence_PG.unity`.
6. **Madness > AssetBundle > Build**, then copy `nexusprominence.sobj` into `NexusProminence/`.
7. `mpn.py check-mod NexusProminence`, then `mpn.py deploy NexusProminence`.

## Build in batch mode

```sh
Unity.exe -batchmode -quit -projectPath <SceneTools> -executeMethod NexusProminenceBuilder.Build
Unity.exe -batchmode -quit -projectPath <SceneTools> -executeMethod NexusBatch.SyncAndBuild
```

Then lint, check and deploy as above. `NexusShots.Render -shotDir <dir> -corners` renders the rooms and logs OK or OUT for each corner.

## Toggles

The generator has switches for the newer additions, so each can be turned off and rebuilt: `JuiceBreakables` for the shootable set pieces and `JuiceEncounters` for the reinforcements and spike strips. [juice-changes.md](https://github.com/m4bwav/nexus-prominence/blob/main/juice-changes.md) lists each change and how to revert it.

## Playtest checklist

- Spawn in the street room; the camera borders hold in every room.
- Every chained door leads to the next room and back; the spare doors still spawn.
- The red wall band sits at waist height on the back wall.
- Enemies reach every area; each room can be cleared.
- `mpn.py log` shows no FAILED or ERROR line for the mod.
