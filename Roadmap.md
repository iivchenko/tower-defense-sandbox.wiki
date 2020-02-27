### v0.1 - Prototype/Bones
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

### v0.2 - Camera, Action!
- Screen resolution change
- Implement camera: zoom, movement; As a base for different screen resolutions and base for the Android device
- Populate Settings Screen with resolution change functionality
- Port game to Linux
- Port game to Android

### v0.3 - New level
- Game editor
  - Level Structure
  - Number of waves
  - Wave generation strategy
  - Enemy types
  - Turret types
  - Start amount of pixels 
  - Start level from the Game Editor screen
  - Level validation 
    - At least one Spawner
    - At least one Receiver
    - All spawners and receivers are accessible by enemies
- Update 'Game Play Screen'
	- Introduce game level select screen
		- Played statistics (win/loose/overall time/record time)
		- Level name
		- Level mini map

### v0.4 - New threat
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

### v0.5 - Don't run so fast!
- Implement game time forces - pause, speed up, slow down
- When game is not active - automatically pause it

### v0.9 - Hardcore
- New game mode
	- Procedural level genertion
	- Intelligent wave generation - AI take advantage based on its resources and resource of the player

### v1.0 Polish game
- Provide more advanced game colors
- Provide in game sounds
	- Main Menu peacfull music
	- In game hard music tracks
- Polish game entities
	- Provide more advanced graphics, animation, colors
	- Provide sounds
- Game Settings
	- Sounds volume
	- Music volume
	- Resolution