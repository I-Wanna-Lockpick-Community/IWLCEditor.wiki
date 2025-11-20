Keys, door spends, and locks all have a color. In Ceditor, the default color for these when first placed is white. You can use the color selector to set the currently [focused](Editor-Concepts#Focus) component's color, or enter a color's name, abbreviation, or numerical id with quicksetting by pressing C. (subject to change)
## Generic Colors
The colors White, Orange, Purple, Pink, Cyan, and Black have no special properties.
## Special Colors
### Master-likes
  * **Master**: When having a nonzero amount, can be activated/cycled to by pressing [X] to destroy a door while spending a Master Key instead of the normal spend. Master or Pure on a door can disallow this effect from happening.
  * **Quicksilver**: When having a nonzero amount, can be activated/cycled to by pressing [X] to "open" a copy of a door, without actually spending a copy or needing to meet requirements. The spend direction is based on Quicksilver keys, instead of door copies. Glitch is also changed by doing this. Quicksilver or Pure on doors makes them immune to this.
  * **Dynamite**: When having a nonzero amount, will always try to spend as many Dynamite keys to either fully open a door, or spend all Dynamite Keys. 1 Dynamite Key opens 1 copy of a door. Dynamite and Pure are immune.
### Aura colors
  * **Red**: Removes the Frozen effect from doors when you have a positive number of real Red keys, and at least 1 more real Red key than real Maroon keys.
  * **Green**: Removes the Eroded effect from doors when you have a positive number of real Green keys, and at least 5 more real Green keys than real Forest keys.
  * **Blue**: Removes the Painted effect from doors when you have a positive number of real Blue keys, and at least 3 more real Blue keys than real Navy keys.
### Dark Aura colors
  * **Maroon**: Applies the Frozen effect to doors when you have a positive number of real Maroon keys, and at least 1 more real Maroon key than real Red keys.
  * **Forest**: Applies the Eroded effect to doors when you have a positive number of real Forest keys, and at least 5 more real Forest keys than real Green keys.
  * **Navy**: Applies the Painted effect to doors when you have a positive number of real Navy keys, and at least 3 more real Navy keys than real Blue keys.
### Aura Breaker colors
Aura Breaking is equivalent to a normal open of a door, with all colors on the door interpreted to be the corresponding Aura Breaker Color, except that it does not set [glitch mimic](Mechanics#Glitch).
  * **Ice**: If you have a nonzero number of Ice keys, all doors with a Frozen Aura and no others can be aura-broken by your Ice keys.
  * **Mud**: If you have a nonzero number of Mud keys, all doors with a Crumbled Aura and no others can be aura-broken by your Mud keys.
  * **Graffiti**: If you have a nonzero number of Graffiti keys, all doors with a Painted Aura and no others can be aura-broken by your Graffiti keys.
### Miscellaneous
  * **Brown**: Starts [Cursed](Mechanics#Curse) by default.
  * **Pure**: Immune to all effects. Cursing a door with Pure will not change its color, but instead disallow it from being cursed by any other color.
  * **Glitch**: See [Glitch](Mechanics#Glitch)
  * **Stone**: At the start of a level, is equal to the amount of worlds you have completed.
  * **None**: Keys of this color do nothing. A key counter element of this color will display entirely blank. A lock of this color causes a crash (a focal point-like error) when checked to be unsatisfied (the key count checked will always be 0), and those checked to be satisfied will still not allow normal opens of the door. If there are other locks on the door/gate that are unsatisfied, the crash will not occur. Note that a gate is checked when the level is started and whenever any key count changes. Doors with none as a spend color cannot change none's key count, and cannot set [glitch mimic](Mechanics#Glitch) to none.