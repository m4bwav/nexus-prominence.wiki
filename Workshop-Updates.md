Nexus Prominence is Workshop item [3837705778](https://steamcommunity.com/sharedfiles/filedetails/?id=3837705778), tag playground.

## Rules

- **Real change notes every time.** Each update says what changed for the player since the last one, never "Update" or blank. They become the entry on the item's Change Notes tab. The repository keeps them in `workshop/change-notes-<date><letter>.txt`.
- **Keep the page in step.** Any change a player can see updates `workshop/description.txt` in the same pull request.
- **Fresh pictures.** When what a player sees changes, render the rooms again from the new build (`NexusShots.Render`), rebuild the preview with `tools/make_preview.py` (run in a folder holding `shots/`), and replace the gallery. Check the live page afterwards in a browser.
- **Played first.** A build goes to the Workshop only after the owner has played it and said so.

## Uploading

The uploader is madnesswright's [WorkshopUpload](https://github.com/m4bwav/madnesswright/blob/main/examples/WorkshopUpload/README.md) (`wsup.exe`). It takes the mod folder, the preview, the title, the description file, the tags, the item id and the change notes file, all as absolute paths. Its `previews` command replaces the gallery: `wsup.exe previews <id> <notes> --clear <count> <shots...> youtube:<video id>`.

## Example notes

From `workshop/change-notes-2026-11-11q.txt`:

```text
Nexus Prominence update

Garage (room 6):
- The concrete pylons are now proper tapered blocks with a red band and white stripe, like the film, instead of stacked boxes.
- The gas generator is a full generator set: skid, fuel tank, control face with dials, grille, wheels and an exhaust pipe up the wall, with the gas can and hose beside it.
Nothing to do: resubscribe or restart the game to pick it up.
```
