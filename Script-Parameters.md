In TT.py versions 1.5 and lower, the following parameters setup the analysis (version 1.5d0 is at line 105).

### ENCOUNTER SETUP

story = 'none', 'summary' and 'verbose' are OK answers

outfile = 'Test.txt' #output file - doesn't do anything right now

maxrounds = set low (<10) if you want to break up the combat, set high (>100) to fight to the death

OSC = 1 (DO NOT CHANGE)

MOSC = number of monte carlos

HPHR = hit point fraction at which point unit will give up attack to seek healing

critrule = which critical damage rule will be used (see critdam() for more)

NOTE: In the future, this will be replaced with an analysis setup file or command line input.