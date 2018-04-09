**1. Installation Instructions**

In order to run the game, you must have three things in a folder together. The build .exe file for the game. This the the executable It must also contain a BuildName_Data folder, this has the build info for the unity engine to read at run time. Finally, you must have the UnityPlayer.dll, which is a necessary folder in order for your system to detect and run a Unity executable correctly. Double click the .exe in order to run the game.

**2. Functionality**

This project is a 2D platformer. The player moves horizontally on the screen and can jump onto platforms throughout the map. There are enemies randomly spawned in different areas of the map, each seeking to damage the player by contact. In order to damage the enemies, the player must input the Z key while near an enemy. Each level contains a timer and a certain number of enemy waves. Once a level is cleared, a victory screen is prompted and the player can select to quit or move on to the next level. If the level is not cleared in time, a game over screen is prompted. The game over screen is also prompted when the player’s health falls to 0.
  
**3. Tutorial**

_Keyboard Controls_

Run Left - Left Arrow Key

Run Right - Right Arrow Key

Jump - Spacebar

Attack - Z

_XBOX Controls_

Run Left - Shift Analog Stick to the Left

Run Right - Shift Analog Stick to Right

Jump - A Button

Attack - X Button

_Objective_

The main objective of the game is to kill waves of enemies on a certain level within the given time limit. There will be a given number of waves on each level and every enemy will be spawned at random areas of the map and pursue the player. If the player is able to successfully fulfill the objective, they will move on to the next level. If the player dies or time runs out, it will result in a “Game Over.”

**4. Unreliable Inputs**

_Run_

The player may stop moving from time to time while running in a certain direction. The run animation is still active. In order to release from this, the player has to either run in the opposite direction or jump.

_Jump_

The spacebar key may need to be input multiple times in order for the jump to occur.
