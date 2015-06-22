## Or how I learned to stop feeling and learned to love math
Most everyone that is relatively serious about optimizing their gear falls into 2 categories:

* telling someone that their gear would be better after a couple of changes, having them try it for 3 parses and 1 run and then having them come back saying it's suboptimal
* being the person told about the different optimized gear being better and not believing it

Personally i have, at different times fallen into both categories (although lately much more in the first one).
These codes are made to deterministically prove which gear is best with a couple of caveats:
* It is meant for sustained damage (most of the fights really)
* If you want the APM to match, you will probably manually have to add some delays in the code to have it match up with your ability lag

## General concepts of the optimizer
There are two different (for now) optimizers available. The first is called OptimizerOne and allows for 1 stat to be optimized (it can be whichever one you want). Each point you add to the stat will take a point away from a dependent stat you setup. For example, if you want to check the effect off critical rating on your gear, you would set the dependent variable to be power (because they usually occupy the same spot on gear). Alacrity, on the other hand, is usually traded for main stat as that is usually what augments are.

There is a second optimizer called OptimizerTwo, which allows for two independent variables. In this case you should make sure that the independent variables and the dependent ones are different (more in the examples)

### Classes with passive sub-30% damage boosts (see Dirty Fighting, Serenity)
Since the code runs set rotations (that you can select from parsely.io). The problem is, when you increase alacrity, you decrease the damage/apm. This means that the number of attacks in the sub 30% region will be reduced (artificially reducing dps). To counter this, the optimizers have an option to run a pre calculation (100 parses) to get an average damage dealt and use that as total damage. This has created a much more accurate damage profile.

## Using the Optimizer
In this section, i will explain how to use the optimizer along with some of the results obtained from the calculations. I will start with OptimizerOne as OptimizerTwo is mostly an extension of it.
### OptimizerOne
Before running the optimizer, a couple of setup tasks have to be done beforehand. I will use the one of my parses and my gear as an example. Luna's gear can be found in under the gear folder and since I was using the old 4pc in that parse, I will be loading the stats set using the old 4 pc set bonus (the simulator does not care about energy but the new 6pc would just have more stats).
####Stats
```MATLAB
base_stats=json.loadjson('gear/Luna_base_4pc.json');
```

In that previous line of code, the stats were loaded from the file into a variable called base_stats. (as a side note, if you want to create your own gear sets, that file can be used as an example and can be found [here](https://github.com/tomcool420/swtor-simulator-matlab/blob/master/gear/Luna_base_4pc.json) )
####Rotation
Once the stats are loaded, you also need to choose a rotation (i would recommend a very good rotation but not necessarily the one with the best crits). In my case i'll select this rotation: [http://parsely.io/parser/view/37799/0](http://parsely.io/parser/view/37799/0). 
```MATLAB
df=ParselyParser(37799,0);
NOTE: Sometimes Parsely does not have the first ability in the rotation.
It is up to you to perform a sanity check
```
This loads the parse 0 from uploaded file 37799 (see the url to the parse). The parser returns a warning to check the first couple of abilities on the parse because sometimes parsely seems to eat the first ability (i've only seen it happen in Dirty Fighting and Virulence) 
But let's perform the Sanity Check:
```MATLAB
df(1:5)

ans = 

    '1,000,000 Health'    'Shattered Armor'    'XS Freighter Flyby'    'Shrap Bomb'    'Hemorrhaging Blast'
```
As you can see in this case, the vital shot seems to not appear before the shrap bomb. It is a relatively easy fix:
```MATLAB
df(2)=df(3); %copy the XS Freighter Flyby to the place of the Shattered Armor (which is tossed away anyway)
df(3)={'Vital Shot'}; %Replace the XS Freighter Flyby in position 3 with Vital Shot
df(1:5)

ans = 

    '1,000,000 Health'    'XS Freighter Flyby'    'Vital Shot'    'Shrap Bomb'    'Hemorrhaging Blast'
```
####Variable to optimize
Let's try to optimize alacrity. We're going to optimize alacrity and for each point of alacrity we're adding, we're going to remove one point of power. 
```MATLAB
opts = opts=Simulator.OptimizerOptions('alacrity_rating','cunning',0,900,25);
```
In the above provided setup we are going to vary alacrity from 0 to 900 with increments of 25 (not necessarily a realistic increment but smaller increments give smoother curves - at a cost of more compute time). A more realistic increment would be 120 (one enhancement) to 900 with increments of 52 (one augment).

####Options for the rotation
One last setup step is to figure out the options for the code:
```MATLAB 
ropts = Rot.RotOptions() % Default set of options will not continue past the target HP, 1mil HP 
```
While the standard options are certainly valid, I find that the following options are usually better:
```MATLAB
ro = Rot.RotOptions(1,1e6)
```
Which lets the parser continue past the target HP
####Putting it all together
Now that we have everything setup, it's time to run the code:

```MATLAB
[mx,me,v]=Simulator.OptimizerOne(base_stats,opts,df,str2func('Rot.DirtyFighting'),ro,1,300);
```
**INPUTS**
* base_stats are the stats we loaded previously
* opts are the optimizer options
* df is the rotation downloaded (and in this case adjusted) from parsely
* str2func('Rot.DirtyFighting') is the actually function we want to optimize
* ro are the rotation options
* 1 (in this case) means we want to pre calculate an average damage (0 = don't do it)
* 300 is the number of parses to complete PER set of stats 

**OUTPUTS**
* mx represents the maximums for each of the stats ([1 n] array) (not always reliable due to RNG)
* me represents the means for each ([1 n] array)
* v is the value of the independent variable ('alacrity_rating' in our case) at each data point. 

**PLOTING THE OUTPUT**
The results can easily be displayed using the matlab built in functions such as plot and error bar
