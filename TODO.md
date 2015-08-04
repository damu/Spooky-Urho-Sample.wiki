* simple enemy visibility with a raytrace to the player, viewing angle and distance. They walk towards where they have seen the player last. - partly done
* enemy animation, footstep sound and attacking the player
* something to do with the enemies as opposed to just running and hiding, like rocks lying around that can be picked up and thrown for distraction (with physical grabbing and "swinging" instead of just clicking).
* GUI for the inventory (with throwable items for distracting enemies, maybe batteries for flashlight and maybe more).
* Lua scripting, for example for the map generation. Also possible for enemy AI or to script inventory items.
* HP system. 2-3 enemy hits should kill the player. Also drop damage (cave holes). HP recovering items like bandages.

Later:  
* better AI that uses pathfinding with navigation mesh, has more visibility checks like multiple raytraces and has varying degrees of "having noticed something". Also reacts to the player light and player sounds.