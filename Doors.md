Doors are rectangular, solid objects which may have any number of [[Locks]]. When the player touches a door, if their key counts satisfy the conditions of all of the locks on that door, the door opens (referred to as a normal open). A door has a "spend color", and when it opens, each lock spends its cost onto that spend color, even if the lock is a different color.

# Mechanics

## Copies
Doors are only fully destroyed once their copy count is 0. The requirements and spend amounts of locks are changed based on the sign and axis of the copy being opened. Master and Dynamite Keys change the copy amount of a door without opening it, and Quicksilver Keys open a door without changing its copy amount.

## Auras
A door can be frozen, crumbled, and/or painted. See the [Aura](Colors#Aura-colors), [Dark Aura](Colors#Dark-Aura-colors), and [Aura Breaker](Colors#Aura-Breaker-colors) colors. An auraed door cannot be normally opened, and is immune to [master-likes](Colors#Master-likes).

# Types

## Simple
A simple door has exactly 1 lock. This lock is automatically positioned and scaled to cover the interior of the door, and its configuration is automatically set.

## Combo
A combo door can have any number of locks. Locks on combo doors are manually positioned, and can be one of a few set sizes (unless the Nonstandard Lock Sizes mod is active). Their configuration can be chosen manually.

## Gates
Gates do not have a spend color, and cannot be affected or opened in any way. At the start of the level and whenever any keycounts change, all gates are checked. If all locks on a gate are found to be satisfied, then the gate will become partially transparent and intangible. If locks become unsatisfied again, they will regain opacity and become tangible again. If a gate attempts to become tangible while overlapping the player, then it will wait until it is no longer overlapping the player before doing so. Gates are also checked when connected [Remote Locks](Locks#Remote-Locks) change verdicts.