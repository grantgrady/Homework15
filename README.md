## Homework 15: Scene Flow & Conditional Logic

### How Scenes Are Supposed to Connect

The game is designed to use three scenes that form a complete playable loop. The Loading scene is the first scene that appears when the game launches. It contains a player character and a football object tagged as "Pickup." When the player touches the football, the Loading scene should load the GameScene.

The GameScene contains the main gameplay with the player, five obstacles, and five collectibles. The game monitors two conditions during gameplay. If the player collects all coins and reaches a score of fifty, the GameScene should load the WinScene. If the player's health reaches zero from touching enemies, the GameScene should load the LoseScene.

Both the WinScene and LoseScene contain a "Play Again" button. When clicked, this button should load the Loading scene again, restarting the entire game loop. This allows the player to play multiple rounds without restarting the application.

All scenes must be added to the Build Settings window for scene loading to work properly. The Loading scene is set as scene index zero, making it the first scene that loads when the game starts.

### Current Issues: Scenes Not Connecting Properly

While the individual game mechanics work correctly within the GameScene, the scene transitions between Loading, Game, Win, and Lose scenes are not fully functional in the current build.

**What works:**
- The GameScene loads and runs correctly when opened directly
- Player movement, enemy, health system, and scoring all function properly
- The Loading scene displays correctly with the player and football object

**What is not working:**
- Touching the football in the Loading scene does not load the GameScene
- The Condition Collision connection between the player and football is not triggering the LoadLevelAction
- Win and lose conditions in the GameScene do not load the end scenes
