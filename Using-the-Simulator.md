#Requirements:
[MATLAB](http://www.mathworks.com/products/matlab/) is required to run the simulation. the parallel computing toolbox can be used to speed up the simulations.

#Usage
The final goal is to make it as easy to use as possible. That being said, I am used to MATLAB and programming in general. To install the package, simply download it and open the directory in MATLAB.  
##Gear
the character gear is in a json format and currently they are in the 'gear' folder.
```JSON
{
	"TechBonus": 1990.148,
	"RangedBonus": 1216.047,
	"CritChance": 0.2936,
	"Surge": 0.6719,
    "Alacrity": 0.0833,
	"MinMH": 739,
	"MaxMH": 1109,
	"MinOH": 0,
	"MaxOH": 0,
	"Accuracy": 0.1,
	"FR_proc": 890,
	"SA_proc": 890,
	"adrenal_amt": 750,
	"pc2": 1,
	"pc4": 1,
	"pc6": 1,
	"old2pc": 0,
	"old4pc": 0
}
```
Most of the statistics are relatively easy to understand. pc2/pc4/pc4 correspond to the setup bonuses. old2pc and old4pc are the old 2/4pc set bonuses.

##Rotations 
The game can download a rotation directly from a parsely.io parse:
```MATLAB
rotation=ParselyParser(33049,0);
```
This would download the rotation and save it into the rotation variable

Under the +Rot folder you will find a bunch of functions that will take the saved variable as input.
This is still very much a WIP but they can be called as such 
```MATLAB
[r,dps,apm,times,mx,mn]=Rot.TacticsRotation(rotation,loops,pub,stats,delay)
```
loops would be the number of iterations you want to run the simulation for (~1/s). The other arguments are really for future use
- r structure representing an average parse
- dps array of all the dps
- dmg total damage of each run
- times times to elapsed
- mx best parse
- mn worst parse

There are multiple ways to get information out of the returns
```MATLAB
r.PrintStats
```
will print basic stats
```MATLAB
r.PrintDetailedStats
```
will print detailed stats per ability
```MATLAB
r.PrintActivations
```
will print all the ability activations
```MATLAB
r.PrintDamage
```
will print ALL the damaging effects counted