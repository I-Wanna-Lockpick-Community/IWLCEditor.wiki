[[Doors]] and [[Gates]] have them and use them to check for an amount of keys and spend an amount of keys. They can also have 0 or multiple locks, requiring and spending nothing, or requiring all the locks to be fulfilled, and spending the sum of all the locks to the spend color. In CEditor you can choose the size of locks (limited to what sizes the game has), or, when a lock has a specific keycount, its size can be changed automatically.
A lock can also be moved away from the door in CEditor to turn it into a [[Remote Lock]], and it can be [[Negated]] to instead need you to NOT fulfill its requirement to open successfully.
## Simple Locks
Need you to have equal or more keys than the amount of locks. Equal or less if negative.
## Blank Locks
Need you to have 0 real and imaginary keys.
## Blast Locks
Need you to have at least 1 key of its sign. Spends all your keys of that sign.
### Partial Blast Locks
Check if... uhh i think ill leave this part to apia/mathcookie
## ALL Locks
Requires your key count to be nonzero and spend all of it.
### Partial ALL Locks
Similar to Partial Blast, except it checks if your entire key count is divisible by the denominator, including complex multiples.
## Exact Locks
Need you to have the EXACT amount of keys on the locks axis.