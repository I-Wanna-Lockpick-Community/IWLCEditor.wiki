# Star
When a color is starred, its key count cannot be changed in any way, until it is unstarred.

# Curse
Having a positive number of real keys of a cursed color creates a curse aura of that color around the player. Upon nearing non-immune [[Doors]] or [Remote Lock](Locks#Remote-Locks), all colors on the door or remote lock will be temporarily converted to the curse color. With a negative number of real keys of a curse color, a negative curse aura of the color appears around the player, and nearing doors or remote locks cursed to that color will revert their curse. Note that a negative curse aura of one color cannot uncurse something cursed a different color, but a positive curse aura of a color can override any other curse, except for the pure curse. If the base colors of all parts on a door are the same, then attempting to curse the door with that color will uncurse it instead.

If you have nonzero real counts of multiple cursed colors, then the active aura is the one you have a higher absolute value real count of. If there is a tie for the highest, then there is no aura. Parts that were glitch colored will not receive any updates to their mimic color while cursed.

When something is cursed to a [Mimic Color](Colors#Mimic-Colors), it starts as mimicking the curse color, updating as normal. The curse's mimic changes independently to any mimic colored parts that may be "below" it. When something is cursed to [Pure](Colors#Miscellaneous), its colors are not overwritten, but it cannot be cursed again until the pure curse is removed. Other curses cannot override the pure curse.

# Mimic
Parts colored to a [Mimic Color](Colors#Mimic-Colors) will initially start as their respective color, but every time its mimic condition is triggered, it will change to mimic a different color. Parts under a curse at the time of the trigger will not change mimics.

# Glistening
All colors have an additional glistening key count. Glistening keys add to both your glistening and normal key counts. Glistening locks spend from your glistening count, while other locks do not. Key counts of lower magnitude than or opposite sign to glistening counts will be set to the glistening count, separately in both axes. In other words, the glistening count acts as a signed "lower bound" on your key count.