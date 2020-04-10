Here are some quick guidelines on how to use the Sgolay Filter tuning tool I had implemented:
	
1. download the repos:<br />
	https://github.com/robotology-playground/sensors-calib-inertial<br />
	https://github.com/dic-iit/link-angular-acceleration-estimator
	 
1. go to the path `<your-local-repos-path>/link-angular-acceleration-estimator/src/app/` and run the following commands:
```
>> run generatePaths.m;
>> run tuneSGolay;
```

1. This loaded some signal data example contained in `./loggedData/loggedData.mat`. You can eventually open that file to check the data structure and see how to format the inputs to the function `MathUtils.sgolayFilterParamsTuning()`, and opens a plot of the signal (red curve).

1. The format of the `MathUtils.sgolayFilterParamsTuning(time,signal,sensorName,Ylabel,filterParamsFile)` inputs is described below (N is the total number of samples):
    * `time`: 1xN (X axis data)
    * `signal`: 1xN (Y axis data)
    * `sensorName`: 'char' type. String used to set the window title.
    * `Ylabel`: label of the Y axis. It supports LaTeX syntax. A cell array of char vectors. For now     fill only one element because the multi-dimensional feature is not working properly. Example:     {`'\theta_i'}`.
    * `filterParamsFile`: name of the file where to save the tuned filter parameters.

1. Click on the plot.

1. Use the keys to tune manually and iteratively the filter, the result is displayed online. The key/command mapping is:
    * 1..9 : sets the filter order K.
    * p,m : respectively increment/decrement the filter order K.
    * ↓,↑ : respectively decrease/increase the filter window size F (the setp is set by ←,→).
    * ←,→ : respectively decrease/increase by one order of magnitude the step used when changing the     filter window size.
    * i : initialiaze the filter parameters to the default values: K=5, F=601.
    * s : save the current filter parameters.
    * l : load the last saved filter parameters.

1. The displayed curves colors are:
    * raw signal : plain red.
    * filtered signal (current) : plain blue.
    * filtered signal (previous) : dotted blue.

1. When the tuning is complete, save the filter parameters (press 's'), then quit the tool (press 'q').

1. The file `./filtParams.mat` will contain a structure with the saved filter parameters:
```
type: 'sgolay'
SgolayK: <order of the filter>
SgolayF: <size of the window in number of samples>
```