### Files

At least three setup files must be present in the directory with TTDriver.py in order to run the script (in addition to TT.py).  These must be named Friend.csv, Foe.csv and runsetup.cfg.  The format of both Friend/Foe is the same, and is covered [here](https://github.com/tillmas/twenty-tester/wiki/Input-Files).  Examples are provided with the repository.  The setup file specified (in csv format) the sequence of runs that will be sent to the test routine.

### Run Setup

The format of run setup.cfg requires one line (row) per run through the simulation.  The parameters can change from row to row (allowing for a DOE approach).  Ensure that the header row is not changed, or the input will not be properly parsed by TTDriver.

The fields in the file correspond to the input requirements from v1.5 (and older).

run - a numerical index for the run
story -  none, summary or verbose (currently only outputs to the screen)
friendfile - the name of the friend file for that run
foefile - the name of the foe file for that run
outfield - the name of the output file for that run
maxrounds - the upper limit for the number of rounds of combat (set low to simulate retreat)
MOSC - maximum outer step count (the number of monte carlo iterations)
HPHR - hit point healing ratio (the fraction of full hit points at which units heal)
critrule - an integer about how critical hits should be handled (see page [here](https://github.com/tillmas/twenty-tester/wiki/Critical-Damage-Rules))

### Running

Once the input files are set and the run parameters are to your liking, simply execute TTDriver.py  via Python or IPython (either from a terminal or inside your IDE).  The results will be saved to the files you specify in the setup file.  Typical run times are several minutes for an encounter with ~50 creatures.