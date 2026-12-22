# Roblox Coin Collector Template

## Goal
This project is a ready-to-import starter kit for a simple Roblox coin collection game.
It gives Roblox Studio creators server scripts, a collectible coin script, and a coin counter UI they can drop into a baseplate and extend.
It saves new developers time when learning Roblox scripting or starting a first game.

## Existing Features
- `CoinSpawner.lua` spawns a configurable number of gold cylinder coins at random positions within a radius and height, and creates a default coin template in `ServerStorage` if none exists.
- Respawn loop that waits a configurable delay after a coin is collected and then spawns a new one.
- `SimpleSpawner.lua` offers a self-contained alternative: 15 coins on a square area, each with its own touch handler and three-second respawn.
- `Leaderboard.lua` creates a `leaderstats` folder with a `Coins` integer for every player and also handles players already present during Studio testing.
- Touch collection logic that identifies the player from the character, increments the Coins stat, and removes the coin.
- Collect effect in `CoinScript.lua`: five neon sparkle particles fly outward, a coin sound plays, and animations stop before the coin is destroyed.
- Coin animations in `CoinScript.lua`: continuous spin at 180 degrees per second and a gentle sine-wave float bob.
- `CoinGui.lua` builds a dark rounded coin counter in the corner with a coin icon and a pop animation whenever the score changes.
- Per-player touch debounce in `CoinScript.lua` to prevent double collection.
- README with Studio setup steps and an MIT license.

## Next Steps
1. **Fix the spawner event mismatch**
   `CoinScript.lua` fires a `BindableEvent` named `CoinSpawnerEvent`, but `CoinSpawner.lua` creates `CoinSpawner`.
   Rename one side and test both spawner variants so respawning works after collection.
2. **Add a shared configuration module**
   Move coin count, spawn area, respawn delay, and score values into one ModuleScript.
   Creators can tune the game from one place instead of editing several scripts.
3. **Add rounds and a timer**
   Build a game loop with a countdown, round start and end messages, and a round winner.
   A win condition gives players a reason to keep playing.
4. **Add a coin shop and upgrades**
   Let players spend coins on a magnet radius, speed boost, or a pet companion.
   A simple shop adds progression and makes the template a complete game example.
5. **Save progress with DataStores**
   Store lifetime coins and purchases using `DataStoreService` with safe retry and session locking.
   Persistence turns a demo into a usable game.
6. **Add coin types and rarities**
   Add common, rare, and bonus coins with different values, visuals, and spawn chances to make collection more varied and exciting.
7. **Add a leaderboard board and mobile-friendly UI**
   Show top players on a physical board and scale the coin counter for phones and tablets.
   This improves social play and reach on mobile devices.
8. **Add an automated setup script and tests**
   Provide a Studio command bar installer that builds the folder structure, coin template, and GUI, plus tests or a checklist for the spawn and collect flow.
