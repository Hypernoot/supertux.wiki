# Welcome to the Hume2/SuperTux wiki!
`Do you want to be a restaurator?`  
`No, really not.`  
`And do you know, what is restaurator?`  
`No.`  

`Is sentence nr.2 reasonable?`

## Current state of development
* There won't be as much time as before, so don't except fast changes.
* I make miscelaneous menu items for the Editor, because it will need many of them.
* I try to improve the forest island.

## Editor Upcomming Features
![Editor::current();](http://i.imgur.com/5uBpVNL.jpg)
* Copy mode
* A way to edit paths
* Level settings menu
* A way to create sectors, levels and levelsets
* A way to edit worldmaps?

### Known bugs
* Editor crashes when loading a level after playing a level.
 * Sector fails to load the player's current state.
* Editor fails to save the level when the directory exists in data/levels, but doesn't exist in .supertux2/levels.
* Objects with a string select menu sometimes crashes the game when trying to setting them.
* SuperTux registers only left clicks, so right clicks nor middle clicks work.

## Other Plans
Please note that I can make all these changes myself. Don't think that they're just suggestions that somebody could do.

### Object Tweaks
* Add rotating platforms
 * A normal rotating platform that rotates with constant speed
 * A rotating bridge that rotates only when pushed
 * A kind of rotating bridge that returns to its current state when Tux jumps off
 * Add Icefloe
 * A rotating hot rod that hurts Tux
* Add a forest jumpy sprite

### Tileset Tweaks
* Fix stone brick tiles
 * Background tiles should have border tiles.
 * The same with their foreground equivalents.
* Fix forest hole tiles
 * Will contain concave tiles.
 * Will contain slopes. (not solid)

## Random Ideas
* Penguins are tetrachromatic, so why do we have trichromatic lighting?  --Jára Cimrman
* Why do caves have paralactic backgounds? Are the caves big enough?
* Crap, crap, crap, why the hell do we store all the never used crap?
* I'm just wonder how is possible that we add still more tiles and we have still only one world.
* Why are many badguys mr? Does the mr. have any sense, when they are genderless?
* If someone wants to suggest a world, then he should make it whole first (with some example levels) and then show it to the others. I really hate all those crappy world suggestions and the discussion arround, so this is a possible way how to improve that.
 * Yes, you can work together with someone.
 * Creating it on your git branch is the best way to show it to the others.
 * If you can't do it, then please don't suggest any or work together with someone. There's no proper discussion without it.
 * If you don't know how to make new enemies or something, substitute it with something else and put there a note.
* Night sky is not a cave background.
* Why do we need an extra leveldot for forest island? Isn't the original one universal enough?
* The IDs of worldmap tiles are messed up properly.
* You eat a flower and a hat appears on your head. That makes very sense.
* The keys are a good idea. The letters on the keys those are a word after are put together... but what about more letters to create more words?
* The nightsky background: The reason why we can see clouds like this is just the perspevctive. We observe them like this when they are about 45 degrees above the horizont. However, in SuperTux, the coulds appear to be bellow the horizont, so they should be upside down.  --Jára Cimrman