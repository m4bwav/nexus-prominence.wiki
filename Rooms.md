Ten rooms, left to right; each door chains to the next. Difficulty climbs as you go: guards start unaware, then hunt you, then come in shooting. Every room has a Nexus weapon lying near the entrance, and ammo and med cabinets wait before the hard rooms. Rooms differ in size, and the camera pans to reach every corner.

| # | Room | Set | Enemies (alert) | Stations | Floor pickup | Difficulty |
|---|---|---|---|---|---|---|
| 1 | Street checkpoint | Small room, wide window over the red city | 2 agents with rifles, backs turned at the far barrier (unaware): ambush | Ammo | R_NN57 pistol | Easy |
| 2 | Wanted hall | Wanted posters, display case, floor hatches | 3 agents on the poster wall; the sword scout walks in by a side door (unaware): walk-in | - | M_SwordNexus | Easy |
| 3 | Controls office | Desks, cabinets, "CONTROLS" door | 2 agents, 1 support at the desks, facing their screens, holding cover (unaware) | - | R_NM46 SMG | Easy |
| 4 | Cargo bay | Strapped crates, pallets, striped floor | 2 riot guards in front, 2 agents and a soldat behind on the crates (hunting): shield wall | Med cabinet, grenade ammo | Shield_RiotLight | Hard |
| 5 | Sniper loft | Ladder and ledge snipers | 1 sniper scout who camps the ledge, 1 sword scout who rushes, 2 agents in cover (hunting) | - | R_Hrifle_NFAL | Medium |
| 6 | Shutter garage | Roll-up shutter, vending machine, concrete pylons, generator set | 2 engineers at the console, 1 agent by the shutter (unaware): breather | Ammo | R_NZucker | Medium |
| 7 | Spotlight corridor | Long, narrow, red spotlights, little cover | 4 agents down the corridor, a riot guard blocking the middle (combat): gauntlet | Med cabinet, ammo | R_Nc762 rifle | Hard |
| 8 | Locker room | Tight room, lockers | 1 riot guard, 2 agents who rush you (combat): close quarters | - | M_SwordNexus | Medium |
| 9 | Break room | Tables, counter, menu board | 2 agents, 1 support, 1 scientist on break (unaware): false calm | Med cabinet | R_NS-V.10 | Hard |
| 10 | Control tower | Monitor wall, server racks | 2 soldats holding the far desks, 1 riot guard, 1 engineer, then backup (combat): last stand | Med cabinet, ammo, grenade ammo | R_Hrifle_NFAL | Very hard (finale) |

The player start is in room 1. In the Workshop build room 1 also holds the Playground control room, a white booth seen through the back wall. In development (build zl, not on the Workshop yet) it is gone: the street checkpoint shows its whole red skyline, and there is no spawn or stage menu inside the map.

![Room 1 of build zl, the street checkpoint with no control room window (editor render; the booth only ever showed in game)](https://raw.githubusercontent.com/m4bwav/nexus-prominence/main/renders/room-1-2026-11-14zl.jpg)

## Weapons

Enemies carry the game's own Nexus weapons: rifles at the street checkpoint, pistols and SMGs in the hall, riot guards with `Shield_RiotLight` and a pistol, soldats with `R_Hrifle_NFAL`, scouts and a few later agents with `M_SwordNexus`. Support, engineers and scientists keep their default weapons.

## Set pieces you can shoot

- Room 2: the display case glass shatters.
- Room 7: the lamps go dark.
- Room 10: the monitor wall cracks screen by screen.

## Planned, not confirmed in play

These are in the map but not yet seen working in game:

- Reinforcements from spawn-only doors: room 4 a three-agent rappel team, room 7 four agents from two vents, room 10 a final squad (agents, riot guards and soldats) from a vent and two rappel lines.
- In development (build zk, not on the Workshop yet): these three waves arrive mid-fight instead of after the room is empty, and every room sends a small squad of backup through its side doors once the guards thin out. Rooms 1-3 send theirs only after the alarm. Backup per room: 2, 3, 3, 3, 2, 3, 3, 2, 4, 4. Build zl follows the film more closely: backup only in rooms 2, 4, 7 and 10, where the film shows enemies walking in; the other rooms keep their side doors shut, and the street checkpoint is exactly 2 agents.
- In development (build zq, round 7, not on the Workshop yet): no room holds more enemies than the film, backup included. Placed + backup per room: 2, 4, 3, 7, 4, 3, 5, 3, 4, 5. The rappel team, the corridor vents and the tower wave are gone; backup comes only through the side doors of rooms 2, 4, 7 and 10 (the hall's one scout once the alarm is up).

![Rooms 4, 7 and 10 of build zk, where the reinforcement waves arrive](https://raw.githubusercontent.com/m4bwav/nexus-prominence/main/renders/rooms-4-7-10-2026-11-14zk.jpg)
- Timed spike strips on hazard-striped plates in rooms 6 and 7.

If you see them work, or not, say so in the Workshop comments or the [issues](https://github.com/m4bwav/nexus-prominence/issues).

## Surfaces (build zm, in development)

From build zm the walls and floors are no longer flat colour: they carry tiling outlined metal wall panels and floor slabs in the same gray-and-red look, and the crates are modelled crates with framed edges. Not on the Workshop yet.

![Room 4 of build zm, the cargo bay with tiled floor and wall panels](https://raw.githubusercontent.com/m4bwav/nexus-prominence/main/renders/room-4-2026-11-14zm.jpg)

Since build-zp each room is staged as its own fight (toggle `StagedFights` in the generator): where each enemy stands and faces, its alertness, weapon and one game behaviour (Camper, HoldCover, Defensive, Hunter, Runner). Not played yet. Plan of every room from above: ![Fight plan, build zp](https://raw.githubusercontent.com/m4bwav/nexus-prominence/main/renders/fights-2026-11-14zp.png)

## Props, film counts and own walls (builds zq to zs, in development)

None of these builds is on the Workshop yet and none has been played; each sits behind its own toggle in the generator.

- **Build zq (round 7):** no room holds more enemies than the film, backup included (2, 4, 3, 7, 4, 3, 5, 3, 4, 5). The garage console, both vending machines and the break room fridge are modelled props; the office's red window is as tall as the film's. Toggles `FilmTotals`, `MoreModelledProps`, `FilmRedFields`.

![Room 3 of builds zp and zq, the controls office with the taller red window](https://raw.githubusercontent.com/m4bwav/nexus-prominence/main/renders/room-3-zp-vs-zq-2026-11-14zq.jpg)

- **Build zr (round 8):** the spotlight corridor is dark red instead of near black, and the shutter garage is red-brown, both graded from the film. Toggle `FilmSeams`.

![Room 7 of builds zq and zr, the spotlight corridor lifted to dark red](https://raw.githubusercontent.com/m4bwav/nexus-prominence/main/renders/room-7-zq-vs-zr-2026-11-14zr.jpg)

- **Build zs (round 9):** the walls are the map's own panels, no longer the editor sample room's mesh. The sample's collider stays, so room sizes, doors and the camera are the same. Toggle `MapWalls`.

![Room 1 of build zs, the street checkpoint drawn with the map's own walls](https://raw.githubusercontent.com/m4bwav/nexus-prominence/main/renders/room-1-map-walls-2026-11-14zs.jpg)

Every toggle, the round that added it, its default and how to undo it: [toggle table](https://github.com/m4bwav/nexus-prominence/blob/main/ai-docs/notes/2026-11-14-toggle-table.md).
