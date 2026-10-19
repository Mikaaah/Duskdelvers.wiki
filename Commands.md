# Commands

The current build exposes three commands under /duskdelvers. They are temporary testing controls, not the planned portal or expedition flow.

## /duskdelvers enter

Teleports the issuing player into the Chaos Caverns at the starter outpost. Before travel, Duskdelvers stores the player's current dimension, position, and view direction. The outpost is generated once if it is not already present in that world.

The command fails if the player is already inside the caverns or if the dimension is unavailable. If the dimension fails to load, inspect server logs for datapack or world-generation errors.

## /duskdelvers exit

Returns the player to the saved origin and restores their position and view direction. If the saved dimension is unavailable or the return data is invalid, the command falls back to the Overworld spawn. Return data is cleared after travel.

## /duskdelvers status

Prints the mod version and a brief summary of the foundation features and planned systems.

## Notes

- These commands are for players; they do not accept a target-player argument.
- Use a test world and keep a backup when trying development builds.
- If a command is unavailable, confirm Duskdelvers loaded and check the server log for errors.

See [Getting Started](Getting-Started) and [Chaos Caverns](Chaos-Caverns).