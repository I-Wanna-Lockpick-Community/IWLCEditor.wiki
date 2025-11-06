[[Doors]] have them and use them to check for an amount of keys and spend an amount of keys. They can also have 0 or multiple locks, requiring and spending nothing, or requiring all the locks to be fulfilled, and spending the sum of all the locks to the spend color. In CEditor you can choose the size of locks (limited to what sizes the game has), or, when a lock has a specific keycount, its size can be changed automatically.
# Lock Types
## Simple Locks
Satisfied when the sign of your key count of the relevant axis is equal to its sign and the magnitude of your key count of the relevant axis is higher than or equal to its magnitude. Cost is equal to its count.
## Blank Locks
Satisfied when your key count is 0. Costs 0.
## Blast Locks
Satisfied when the sign of your key count of the relevant axis is equal to the lock's sign. Cost is equal to your key count of the relevant axis.
### Partial Blast Locks
Satisfied when your key count (of the relevant axis if the denominator is axial) is a positive integer multiple of the denominator. Costs your keycount, multiplied by the fraction. If the cost would be fractional (for example if a quicksilver key is used), then it is rounded towards zero, although this interaction will be changed in the future and should not be used for IWLC levels.
When displaying partial blast locks with nonpositive axial denominators, the denominator and numerator are divided by the denominator's sign so that the denominator is positive, with the relevant symbol (X or +, black or white) displayed instead. For example, a ix/2i partial blast lock is displayed as +/2.
A partial blast lock with a denominator of 0 is not satisfiable, and costs 0.
## ALL Locks
Satisfied when your key count is nonzero. Cost is equal to your key count.
### Partial ALL Locks
Same as Partial Blast, except that any integer nonzero (including complex) multiples of the denominator will satisfy it. Note that this will only cost positive real keys unless a numerator is specified.
## Exact Locks
Satisfied when your key count of the relevant axis is exactly equal to the count. Cost is equal to its count.
# Lock Modifiers
## Remote Locks
Technically a different component than a lock, but shares many properties. If a lock is pulled away from a door, it is automatically converted into a Remote Lock connected to that door. A Remote Lock does not perform its check when its door is touched; instead, it checks your key counts when the lock is touched. The result of that check is saved to that lock, and that most recent result is what the door considers when you try to open it. At the start of the level, all Remote Locks perform a cost check, but their verdict is set to false. A remote lock may be connected to multiple doors. Remote locks can be cursed and auraed separately to their doors. Unaffected by signed door copies.
## Negated Locks
A Negated Lock is considered satisfied if you do not satisfy its usual requirement. Its cost is multiplied by -1.
## Armament
Locks with armaments are unaffected by curses and aura breakers. When standing within a gate with a lock armament, the special effect of the lock's color will be deactivated. A master lock with armament deactivates master keys, a red lock with armament deactivates red aura, etc. Curses are deactivated by their respective colors, but a pure lock with armament also deactivates all curses. A glitch lock with an armament counts as its mimic color for this purpose.