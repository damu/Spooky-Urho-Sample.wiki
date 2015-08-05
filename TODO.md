* simple enemy visibility with a raytrace to the player, viewing angle and distance. They walk towards where they have seen the player last. - partly done
* enemy animation, footstep sound and attacking the player
* something to do with the enemies as opposed to just running and hiding, like rocks lying around that can be picked up and thrown for distraction (with physical grabbing and "swinging" instead of just clicking).
* GUI for the inventory (with throwable items for distracting enemies, maybe batteries for flashlight and maybe more).
* Lua scripting, for example for the map generation. Also possible for enemy AI or to script inventory items.
* HP system. 2-3 enemy hits should kill the player. Also drop damage (cave holes). HP recovering items like bandages.
* more mineshaft world parts, like drops, caves build for storage, maybe not rectangular parts like 30°C turns for a more natural feeling
* human player model
* better AI that uses pathfinding with navigation mesh, has more visibility checks like multiple raytraces and has varying degrees of "having noticed something". Also reacts to the player light and player sounds.
* maybe something else as a game goal as to collect all flags, like an maze exit.
* better lighting like the flashlight having multiple really weak point lights without shadow that are raytraced in flashlight direction to fake indirect illumination, could be expensive.