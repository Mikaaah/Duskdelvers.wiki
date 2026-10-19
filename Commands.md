# Commands

The current command interface is a temporary development/testing path. It exposes three player-only commands; it does not create a generated expedition instance.

## `/duskdelvers enter`

Teleports the issuing player into the Chaos Caverns at the starter outpost. The command saves the player's dimension, position and view direction, then creates the starter outpost if needed. It fails if the player is already in the caverns or if the dimension cannot be loaded.

## `/duskdelvers exit`

Returns the player to the saved origin and restores position and view direction. If that dimension is unavailable or the saved data is invalid, it falls back to the Overworld spawn.

## `/duskdelvers status`

Prints the declared version and a short summary of the foundation state. It may not reflect every experimental source change.

## Delver's Compass

The source now includes an early compass item intended to start a run, return from the caverns, and cycle tiers while sneaking outside. This behavior is unvalidated development work; the command travel path above is the documented foundation interface. Do not rely on the compass for a production world.

## Notes

- Commands do not accept a target-player argument.
- Test in a disposable world and back up saves before trying development builds.
- If a command is unavailable, confirm Duskdelvers loaded and inspect the server log.

See [Getting Started](Getting-Started), [Current Status](Status) and [Chaos Caverns](Chaos-Caverns).