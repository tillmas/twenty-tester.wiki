# Features for TTv1.4 Jumping Jackal

## Due to a problem, Jumping Jackal release was deleted.  1.5 will fix these problems.

### Melee Combat

Allows attack bonus

Allows any damage die

Allows damage bonus (separate from attack bonus)

Allows multi attack (either on or off, [known issue](https://github.com/tillmas/twenty-tester/issues/7))

Models a flexible [critical damage](https://github.com/tillmas/twenty-tester/wiki/Critical-Damage-Rules) rule, but does not model critical fumbles.

Does not model damage type

Does not model resistance/immunity

Does not model temporary effects (rage, spell stacking)

### Ranged combat

Allows attack bonus

Allows any damage die

Allows damage bonus (separate from attack bonus)

Models multi attack

Models a flexible [critical damage](https://github.com/tillmas/twenty-tester/wiki/Critical-Damage-Rules) rule, but does not model critical fumbles.

Does not model damage type

Does not model resistance/immunity

Does not model temporary effects (colossus slayer, spell stacking)

### Spell combat

Does not model spells with an attack roll

Does not model saving throws

Allows 2 spells and one cantrip

Models fixed spell slots for two spells

Does not model non combat spells (see healing)

### Healing

Models multiple repetitions of the same healing

Models one kind of healing

Does not model a bonus (e.g. 2d4 +2)

Does not model spell healing AND potion healing

Does not allow healing of anyone but self

### Simulation

Does not allow multi-threading

Limits rounds if desired

Monte Carlo approach

Can simulate any die required (passed as ndX)

Can accept non-playing entries into friend and foe input files (so that they can be updated without losing previous inputs)
