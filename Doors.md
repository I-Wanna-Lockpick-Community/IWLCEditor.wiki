Doors are rectangular, solid objects which may have any number of [[Locks]]. When the player touches a door, all locks on the door are checked from the currently active door copy direction. If they are all satisfied, then a normal open occurs. A normal open adds up all the costs of the locks on the door, and applies it to the player's keycount of the spend color, multiplied by the currently active door copy direction, and one copy in that direction will be subtracted. Once a door reaches zero copies, it opens completely, and disappears.

# Mechanics
Listed in the order they appear in the focus dialog.

## Spend Color
This is the color that will be spent, and that [glitch mimic](Mechanics#Glitch) will be set to, upon a normal open.

## Auras
A door can be frozen, crumbled, and/or painted. See the [Aura](Colors#Aura-colors), [Dark Aura](Colors#Dark-Aura-colors), and [Aura Breaker](Colors#Aura-Breaker-colors) colors. An auraed door cannot be normally opened, and is immune to [master-likes](Colors#Master-likes).

## Copies
A door can have any number of copies. The currently active door copy direction is the direction of copies in the axis seen by the lens of truth if there are any copies in that axis, or the direction of copies in the other axis if there are not. Lock numbers are multiplied by the door copy direction.
### Zero-copy doors
If a door starts with zero copies, then attempting a normal or [dynamite](Colors#Master-likes) open on the door will completely open it without checking any locks (though [glitch mimic](Mechanics#Glitch) will still be set), and copies can be added in any direction with [Master](Colors#Master-likes).

# Types

## Simple
A simple door has exactly 1 lock. This lock is automatically positioned and scaled to cover the interior of the door, and its configuration is automatically set.

## Combo
A combo door can have any non-negative integer number of locks. Locks on combo doors are manually positioned, and can be one of a few set sizes (unless the Nonstandard Lock Sizes mod is active). Their configuration can be chosen manually.

## Gates
Gates do not have a spend color, and cannot be affected or opened in any way. At the start of the level and whenever any keycounts change, all gates are checked. If all locks on a gate are found to be satisfied, then the gate will become partially transparent and intangible. If locks become unsatisfied again, they will regain opacity and become tangible again. If a gate attempts to become tangible while overlapping the player, then it will wait until it is no longer overlapping the player before doing so. Gates are also checked when connected [Remote Locks](Locks#Remote-Locks) change verdicts.