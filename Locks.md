[[Doors]] have them and use them to check for an amount of keys and spend an amount of keys. They can also have 0 or multiple locks, requiring and spending nothing, or requiring all the locks to be fulfilled, and spending the sum of all the locks to the spend color. In CEditor you can choose the size of locks (limited to what sizes the game has), or, when a lock has a specific keycount, its size can be changed automatically.
# Lock Types
## Simple Locks
Need you to have equal or more keys than the amount of locks. Equal or less if negative.
## Blank Locks
Need you to have 0 real and imaginary keys.
## Blast Locks
Need you to have at least 1 key of its sign. Spends all your keys of that sign.
### Partial Blast Locks
Replaces the Blast Lock if the denominator is nonzero.
First divides your real key count by the real part of the denominator, and your imaginary key count by the imaginary part, and checks if they're equal.
If a part of the denominator is equal to 0, it does not check for a division there, nor does it check if the quotients are equal.
Then it spends the amount of the quotient, multiplied by the numerator.
## ALL Locks
Requires your key count to be nonzero and spend all of it.
### Partial ALL Locks
Similar to Partial Blast, except it checks if your entire key count is divisible by the whole denominator, including complex multiples.
## Exact Locks
Need you to have the EXACT amount of keys on the locks axis.
# Lock Modifiers
## Remote Locks
Locks may be moved away from their doors to turn them into Remote Locks. A Remote Lock does not perform its check when its door is touched; instead, it checks your key counts when the lock is touched, the result of that check is saved to that lock, and that most recent result is what the door considers when you try to open it. At the start of the level, all Remote Locks perform a cost check, but their verdict is set to false.
## Negated Locks
A Negated Lock is considered satisfied if you do not satisfy its usual requirement instead of if you do.
## Pure Armament
If a lock has a Pure Armament, curses will not change the color of that lock.
## Master Armament
If a lock has a Master Armament, then the lock's requirements and spending are ignored when opening the door normally, but _are_ considered when trying to use Master or Dynamite Keys on its door.