# Introduction

The player controls a character that collects coins in a maze-like map. The player collects these coins and eats fruit while being tracked by ghosts. Players and ghosts can shoot in the direction they are facing. The ghosts track the player until the player eats fruit. After the user eats fruit, the ghosts will move around in a pattern and will be edible by the player. When the player eats all of the items in the map, he advances to the next level. 

# Details

The player starts in the center and uses the arrow keys or WASD to move around the map to collect items. The player can also shoot by pressing the space bar. Each coin is worth one point, each ghost (shot or eaten) is worth 5 points, and each fruit is worth 10 points. Completing a level grants you an additional 100 points. The game will contain three designed levels, each one more difficult than the previous one.

# Sketch

![](C:\Users\cwise\OneDrive\Documents\BJU\Semester 2\CpS 209\Packing Man\Packing Man Drawing.jpg)

# Levels

* C-Level
  * Title screen
  * Runs on a Windows 10 platform
  * GUI interface built using C# and either Urho or UWP
  * Works on 1024x768
  * About screen
  * Scoring
  * Difficulty Levels
  * Cheat mode
  * Help screen
  * Model View separation
* B-Level
  * Load/Save functionality
  * Animation and sound
* A-Level
  * Cross platform build
  * Customizable Pacman
* Bonus
  * Networked multiuser capability