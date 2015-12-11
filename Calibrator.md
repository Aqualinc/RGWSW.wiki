I want some code that works through calibration of the GDATools model automagically.

I need to calibrate for transmisivity first based on R squared,

then use the optimised transmisivity and:
, if it is a discharge model, calibrate for the Groundwater Bypass quantity (effectively a bias correction) on the absolute value of the mean error

then with the optimised Transmisivity and Groundwater Bypass Quantity:
, calibrate for the DischargeScaleFactor (effectively a scale factor) on the Nash Sutcliffe Efficincy (NSE) criteria

and output all the various goodness of fit measures, the optimised values and a plot.