Keys, door spends, and locks all have a color. In Ceditor, the default color for these when first placed is white. You can use the color selector to set the currently [focused](Focus) component's color, or enter a color's name, abbreviation, or numerical id with quicksetting by pressing C. (subject to change)
## Generic Colors
The colors White, Orange, Purple, Pink, Cyan, and Black have no special properties.
They can be on keys, door spends, and locks.
## Special Colors
### Master-likes
  * **Master**: When having a nonzero amount, can be activated/cycled to by pressing [X] to destroy a door while spending a Master Key instead of the normal spend. Master or Pure on a door can disallow this effect from happening.
  * **Quicksilver**: When having a nonzero amount, can be activated/cycled to by pressing [X] to "open" a copy of a door, without actually spending a copy or needing to meet requirements. The spend direction is based on Quicksilver keys, instead of door copies. Glitch is also changed by doing this. Quicksilver or Pure on doors makes them immune to this.
  * **Dynamite**: When having a nonzero amount, will always try to spend as many Dynamite keys to either fully open a door, or spend all Dynamite Keys. 1 Dynamite Key opens 1 copy of a door. Dynamite and Pure are immune.
### Aura colors
  * **Red**: Removes the Frozen effect from doors when you have at least 1 real Red key. Will require more Red keys the more Maroon keys you have.
  * **Green**: Removes the Eroded effect from doors when you have at least 5 real Green keys. Will require more Green keys the more Forest keys you have.
  * **Blue**: Removes the Painted effect from doors when you have at least 3 real Blue keys. Will require more Blue keys the more Navy keys you have.
### Dark Aura colors
  * **Maroon**: Applies the Frozen effect to doors when you have at least 1 real Maroon key. Will require more Maroon keys the more Red keys you have.
  * **Forest**: Applies the Eroded effect to doors when you have at least 5 real Forest keys. Will require more Forest keys the more Green keys you have.
  * **Navy**: Applies the Painted effect to doors when you have at least 3 real Navy keys. Will require more Navy keys the more Blue keys you have.
### Aura Breaker colors
  * **Ice**: Can open a Frozen door, counting all the colors on the door as Ice-colored. Does not change Glitch when opening a Frozen door.
  * **Mud**: Can open an Eroded door, counting all the colors on the door as Mud-colored. Does not change Glitch when opening an Eroded door.
  * **Graffiti**: Can open a Painted door, counting all the colors on the door as Graffiti-colored. Does not change Glitch when opening a Painted door.
### Miscellaneous
  * **Brown**: Starts [Cursed](Mechanics#Curse) by default.
  * **Pure**: Immune to all effects. Cursing a door with Pure will not change its color, but instead disallow it from being cursed by any other color.
  * **Glitch**: Changes color to the spend color of the last door opened.
  * **Stone**: At the start of a level, is equal to the amount of worlds you have completed.
  * **None**: Keys of this color do nothing. A key counter element of this color will display entirely blank. A lock of this color causes a crash (focal point-like error) when checked and unsatisfied (the key count checked will always be 0), and those checked to be satisfied will still not allow normal opens of the door. If there are other locks on the door/gate that are unsatisfied, the crash will not occur. Note that a gate is checked when the level is started and whenever any key count changes. Doors with none as a spend color cannot change none's key count, and cannot set glitch mimic to none.