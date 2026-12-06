# The Vault

The Vault is a first-person escape game I built in Unreal Engine 5 for GAM 303 and revisited for my capstone. The player wakes up in a cryo chamber room, works through a series of locked rooms, and faces a boss on the way out. Seven collectible papers give the player a reason to search the facility before attempting the exit.

## Inside the Blueprints

- **Timed door puzzle.** Colored panels show the order of the switches. The door tracks the next expected input and gives the player five seconds to reach the next switch after a correct press.
- **Physics puzzle.** Throwing a blue block through the marked window opens the second door. I fixed an error on the successful throw so the player can continue through the level.
- **Exit condition.** After the boss encounter, the exit checks how many papers the player has collected. A player who missed one can backtrack, collect it, and return to finish the game.
