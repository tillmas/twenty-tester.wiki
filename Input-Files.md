TT.py requires two input files (friend.csv and foe.csv), formatted examples of both of which are provided with the distribution.  This page describes the fields in these files and their use (both files use the same format and mechanic, simply differentiating one side of the combat from the other).

### Run Configuration File (runsetup.cfg) Fields

Included in v1.6d0.

### Friend and Foe Field Descriptions

Group - A simple differentiator, use letters or names	

Name - The name you wish the group to be known/reported by	

PrefType - The preferred combat type of the class, can be M, R or S (Melee, Ranged or Spells)	

Count - How many of this type alive for round 1	

AC - The unit's armor class	

HP - The unit's max hit points	

WHP - The hit points of the weakest unit (set to HP to initialize)	

IB - initiative bonus	

MATTCNT - Number of melee attacks (1 or 2)	

MAB - Melee attack roll bonus	

MDAM1 - Damage from melee attack 1 (ndX)	

MDAM2 - Damage from melee attack 2 (ndX)	

MDAMB - Melee damage bonus	

RATTCNT - ranged attack count (not implemented in 1.3)	

RAB - Ranged attack roll bonus	

RDAM1 - Damage from ranged attack 1 (ndX)		

RDAM2 - Damage from ranged attack 2 (ndX, not implemented in 1.3)		

RDAMB - Ranged damage bonus	

CTRIPDAM - Damage from cantrip (as ndX)	

SCOUNT1	- Spell count for spell 1

SDAM1 - Damage roll for spell 1 (as ndX)	

SCOUNT2 - Spell count for spell 2	

SDAM2 - Damage roll for spell 2 (as ndX)	

HEAL - Healing roll amount (as ndX)	

HEALCOUNT - number of heals available	

POS - starting position on the grid, set as 1 for friend and 7 for foe	

ALIVE - number alive counter for TT.py, user input ignored	

ORDER - used by TT.py in the initiative matrix, user input ignored.