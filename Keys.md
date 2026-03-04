Keys are collectable objects that have a color, a number, and a type. A Key is collected when the player touches it. Keys cause changes to the player's key counts (For this page, "Key" with an uppercase K is the component, "key" with a lowercase k refers to the counts).

# Key Types

## Simple Keys
When a standard Key is collected, it adds its number to your key count of that color.

## Exact Keys
Sets your key count of that color to its number, regardless of what it was before.

## Rotor Keys
  * **Signflip**: Multiplies your key count of that color by -1.
  * **Positive Rotor**: Multiplies your key count of that color by i.
  * **Negative Rotor**: Multiplies your key count of that color by -i.

## Star Keys
Applies or removes the [Star](Mechanics#Star) effect from a color, depending on subtype.

## Curse Keys
Applies or removes the [Cursed](Mechanics#Curse) effect from a color, depending on subtype.

# Key Modifiers

## Infinite Keys
A Key with the Infinite modifier will not disappear when collected. Instead, it will remain active, and once the player is no longer touching it, touching it again will re-collect it.
### Partial Infinite Keys
A Partial Infinite Key has a number N next to the infinity sign. When collected, it will become intangible until N-1 more key collects. In a sense, they are only present 1/N of the time.