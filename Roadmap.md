### v0.1 - Prototype/Bones [DONE]
- Screens
	- Main Menu screen
		- Game Play screen (empty, with back button)
			- HUD (Resources/Lives)
			- Game Over screen
				- To Main Menu button
				- Restart button
			- Victory screen
				- To Main Menu button
				- Restart button
		- Game Editor screen (empty, with back button)
		- Game Settings (empty, with back button)
- Three basic/simple turrets
- Three basic/simple enemies (Standard, Fast, Hard)
- Enemy spawner  with simple and predefined spawning strategy (10 waves)
- Resource earning system
- Game versioning

### v0.2 - Camera, Action! [DONE]
- Screen resolution change
- Implement camera: zoom, movement; As a base for different screen resolutions and base for the Android device
- Port game to Android

### v0.3 - Don't run so fast! [DONE]
- Implement game time forces - pause, speed up, slow down
- When game is not active - automatically pause it
- F# refactoring

### v0.4 - Hardcore [DONE]
- New game mode
  - Procedural level generation
  - Intelligent wave generation - AI take advantage based on its resources and resource of the player
- Debug mode
  - Remove level from the original games (windows/android)
  - Add level and ability to start custom level to the Editor 

### v0.4.1 - Polishing Hardcore [IN-PROGRESS]
- Bug fix
- Game balance improvement
- Android/Desktop user experience improvement

### v0.5 - New threat
- New turrets
  - Over time damage Turret
  - Armor reduce Turret
- New enemies
  - Armored enemy
- Provide more advanced path finding algorithm for enemies
- Enable usage of several spawners [Editor]
- Enable more complex paths [Editor]
- Provide 10 standard levels and include them to the game package
- Provide accurate balance for the game (turret costs, enemy waves, etc.)

### v1.0 Polish game
- Provide more advanced game colors
- Provide in game sounds
  - Main Menu peaceful music
  - In game hard music tracks
- Polish game entities
  - Provide more advanced graphics, animation, colors
  - Provide sounds
  - Move game grid from front to back