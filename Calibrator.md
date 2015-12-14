I want some code that works through calibration of the GDATools model automagically.

I need to calibrate for transmisivity first based on R squared,

then use the optimised transmisivity and:
, if it is a discharge model, calibrate for the Groundwater Bypass quantity (effectively a bias correction) on the absolute value of the mean error

then with the optimised Transmisivity and Groundwater Bypass Quantity:
, calibrate for the DischargeScaleFactor (effectively a scale factor) on the Nash Sutcliffe Efficincy (NSE) criteria

and output all the various goodness of fit measures, the optimised values and a plot.

### Current situation
Currently the code works for the specific case of FishCreek with hard-coded aquifer properties.

I need to also calibrate on ZoneStorageTime. This should be done as part of the first step.
So I changed the bousR2 function so that x is made up of Transmisivity and all of the zone's vadose time constants.
Used the SCEoptim function from the "hydromad" package. Gave the transmisivity a 0 to 1 x 10^6 range, and the vadose days 0-5 limits.
Note that the output parameter is different to "optimise" so subsequent code needed editing.
It took an hour to calibrate
Also tried along the way:
using the "optim" function rather than the optimise function. I selected the "L-BFGS-B" method which lets me set the upper and lower bounds of the parameters. I also set a paramater scale so that the Transmissivity and the vadose storage time parameters are on a similar scale. 
I failed to get the optim function to do more than one iteration.

Tried calibration of PupuMainSpring, got a good result, but when I put the values into Julian's excel, it did not return the same (though it was an improvement).

Tried SpringCreek