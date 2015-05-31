#SWTOR DPS Simulator
I had been annoyed for a while at the lack of tools in [Star Wars: The Old Republic](www.swtor.com) to allow people to optimize their dps (at least summy dps for now). As such, I decided somewhere near the May 20th 2015 to start writing a dps simulator for this game. 

##Goals
The Goals of the Simulator Project are threefold:
1. Reproduce parses uploaded to parsely.io (the damage portion and the dps with some manual delays added). Using those parses and actual simulations to obtain expected DPS along with some other metric (standard deviation and so forth).
2. Estimate DPS based on a parse with certain gear changes (Used to find optimal gearing)
3. Use Manually generated rotations to completely predict dps

###Current Status
1. About halfway done (half of the specs have been coded in (on the republic side, conversion still need to happen)
2. Predictions have been tested for Tactics and Plasmatech with reasonable results ([Tactics](https://github.com/tomcool420/swtor-simulator-matlab/blob/master/Simulations%20Results/Tactics_results.md) and [Plasma](https://github.com/tomcool420/swtor-simulator-matlab/blob/master/Simulations%20Results/Plasmatech_Results.md))
3. This has not been started yet

##Why MATLAB?
Originally i was going to write it in swift (or objective-c) but realized as this is a windows game this might make the code very obscure for a lot of people trying to help. My other options amongst the compiled fast languages were either C++ (lots to time to write stuff), C# which I would have needed to learn, Fortran (haha). Personally i am not a big fan of java so that was out too. Finally there was python and matlab. Both have the ups and downs but the visual debugger in MATLAB is much better than anything i know in python and thus my choice was made. Once everything is working, i might try to change it to something else, we'll see

