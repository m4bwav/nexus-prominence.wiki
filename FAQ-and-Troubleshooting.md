## The map is not in the Playground terminal

- Check the branch: only `releasebeta` loads mods (Steam, Properties, Betas).
- Check it is enabled: gear icon at the bottom left of the main menu, select Nexus Prominence, tick ENABLED, Apply, restart the game.
- Read `Mods/mods.log` under `%USERPROFILE%\AppData\LocalLow\Gibbing Tree\Madness Project Nexus`. It says whether the game found the `NexusProminence` folder and loaded its `.sobj`. With madnesswright cloned, `mpn.py log` reads it for you.

## I got an update but nothing changed

Resubscribe or restart the game; Steam replaces the files only then.

## A door does not connect, a room cannot be cleared, a wall is in an odd place

This is an early test build, and these are the reports it needs. Post them in the Workshop comments or the [issues](https://github.com/m4bwav/nexus-prominence/issues), with the room number from [Rooms](Rooms).

## Do the reinforcements and spike strips work?

Not confirmed in play yet. The game's code says the waves fire, but in the Workshop build they only come once most of the room is cleared; build zk (in development) brings them in mid-fight and adds backup through every side door. Build zq (round 7) keeps backup only where the film shows it and sizes every room to the film's count. See [Rooms](Rooms#planned-not-confirmed-in-play).

## Does it use art from the video?

No. The rooms are built from simple shapes with the game's own shader and proxies. Only the route and the look follow the video.

## Can I change the map?

Yes: edit the `Rooms` table in the generator and rebuild. See [Build from source](Build-from-Source).
