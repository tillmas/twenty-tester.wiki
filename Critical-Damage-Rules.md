### Overview

Critical damage is resolved using the function critdam(), which is called when the attack roll (less bonus) is equal to 20.

critdam requires a two inputs.  The first is an integer that tells the function which critical roll rule you wish to use (see Rule Selection below).  The second parameter is a string that tells critdam what the damage dice for a unit are (passed as 'ndX' where n is the number of dice and X is the face count, e.g. 2d6)

### Rule Selection

The following integers represent the associated critical damage rules.  More house rules can be easily implemented by adding integers to the end and writing the rules within the function.

1 - represents the D&D5e critical damage rule presented in PHB p. 196.  The mechanic adds a single extra damage die of the type being rolled for damage.

2 - represents my house rule.  It rolls 2d10 as percentage dice, and the result is interpreted as follows: 50% chance of no extra damage, 35% chance of 1 extra die, 15% chance of 2 extra dice.
 