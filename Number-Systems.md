IWLCEditor currently supports two number systems. Numbers are stored as a `PackedInt64Array`, and operated on from the `M` (`math.gd`) singleton. The active number system depends on mods active. Whenever the active number system is changed, any node with the `HasNumbers` group will have `convertNumbers()` called, where numbers will be converted to the new system.
# Complex
Numbers are stored as [a,b], and represent a + bi. Equivalent to Z[i].

The default. Has no ERROR state.
# Fractions
Numbers are stored as [a,b,c], and represent (a + bi)/c. Equivalent to Q[i].

Slower than the default, but not by too much. Has an ERROR state if the denominator ends up as zero.
# Planned Number Systems
- Quaternions maybe
## Prerequisites for future number systems
### Commutative addition
Adding up the cost of a combo door should not depend on the order the locks were defined.
### Superset of Complex
All vanilla mechanics should still work, so the system should be able to represent everything Complex can.
### Single representation
There should not be two differing ways to represent an equivalent value. That would be really inconvenient.
### Exactness
Values should not be approximate.