# Commands

Duskdelvers 0.2.0 adds command-based expedition controls and the Delver's Compass. The latest GitHub Actions build passed. In-game behavior has not been independently validated; use a new disposable test world because generated regions persist after leaving.

## /duskdelvers start <1-5>

Creates an expedition at the selected tier. The source allocates a run ID, builds a seeded route of 5–9 rooms and starts tier-scaled encounters.

## /duskdelvers enter

Opens the older fixed Chaos Caverns starter outpost from the 0.1 foundation.

## /duskdelvers status

Shows active run and encounter-pool information.

## /duskdelvers exit

Returns the player to the saved origin.

## Delver's Compass

The craftable compass starts a run with a right-click, returns the player from a run, and cycles tiers I–V with a sneaking right-click outside the caverns. Validate these flows in a disposable world.

## Notes

- Commands are player-only and require the necessary cheats or operator permission.
- A successful build is not gameplay verification.
- Check the [current status](Status) and [latest Actions results](https://github.com/Mikaaah/Duskdelvers/actions) before testing.

See [Getting Started](Getting-Started), [Chaos Caverns](Chaos-Caverns) and the [Roadmap](Roadmap).