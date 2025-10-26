Keys are collectable objects that have a color, a number, and a type. A Key is collected when the player touches it. Keys cause changes to the player's key counts (For this page, "Key" with an uppercase K is the component, "key" with a lowercase k refers to the counts).

# Key Types

## Simple Keys
When a standard Key is collected, it adds its number to your key count of that color.

## Exact Keys
Sets your key count of that color to its number, regardless of what it was before.

## Signflip Keys
Multiplies your key count of that color by -1.

## Rotor Keys
Multiplies your key count of that color by i.

## Signflip Rotor Keys
Multiplies your key count of that color by -i.

## Star Keys
Applies the "Starred" effect to a key color. While a key color is Starred, its count cannot be changed. Locks will still check that key count, but any changes that would occur to that key count are ignored.

## Unstar Keys
Removes the "Starred" effect from a key color.

## Curser Keys
Applies the "Cursed" effect to a key color. While a key color is Cursed, and the real component of your count of that key color is positive, doors that the player gets near will themselves be Cursed, changing their locks and spend color to match the cursed color. If the real component of your count of that key color is negative, it removes the curse of that color instead. If you have multiple cursed colors, whichever one you have the largest absolute value of applies (if tied, no door curse occurs).

## Decurser Keys
Removes the "Cursed" effect from a key color.

# Key Modifiers

## Infinite Keys
A Key with the Infinite modifier will not disappear when collected. Instead, it will remain active, and once the player is no longer touching it, touching it again will re-collect it.