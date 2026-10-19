# Commands

The source now defines a command-based foundation travel path and an early expedition start command. The build for the expedition implementation commit failed, so verify a successful build before trying these in a test instance. These commands have not been verified in-game.

## /duskdelvers enter

Teleports the issuing player to the Chaos Caverns starter outpost. The code saves the player's dimension, position and view direction and creates the outpost if needed.

## /duskdelvers start <1-5>

Starts an expedition with a selected tier from 1 to 5. Source code allocates a run ID, plans and builds rooms, and begins room encounters. This flow is unvalidated and should not be used in a valuable world.

## /duskdelvers exit

Returns the player to saved origin data when available, falling back to the Overworld spawn if the stored dimension is unavailable.

## /duskdelvers status

Reports the active expedition state when run data exists; otherwise it points to the start command. The declared mod version is still 0.1.0-alpha.

## Delver's Compass

The source intends the compass to start or exit a run with a right-click and cycle tiers with a sneaking right-click outside the caverns. This behavior is not confirmed in-game.

## Notes

- Commands are player-only; they do not take a target-player argument.
- Use a disposable test world and keep backups.
- Check the [current status](Status) and the [latest Actions results](https://github.com/Mikaaah/Duskdelvers/actions) before testing.

See [Getting Started](Getting-Started), [Chaos Caverns](Chaos-Caverns) and the [Roadmap](Roadmap).