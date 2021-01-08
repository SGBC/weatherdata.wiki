## METCOMP_utils.py
Function collection containing functions expected to be used in several scripts. Needs to be in the same directory as the script/notebook that is executed.

## Sampling
**Examine_MESAN_files.py**

**MESAN_Recording.py**

**METCOMP_utils.py**

**Test_MESAN_RECORDING.py**

## GRIB

**GRIB2CSV.ipynb**
Fetch archived GRIB-files and extract tabular data. Note: This may take several days if the interval/list of stations is large.

***Requirements:***
- METCOMP_utils.py
- Executed on Galaxy climate interactive JupyterLab

**Demo.ipynb**
Simple demonstration how to read extracted tabular data and fetch historical LANTMET station data. Both these functions can be found in METCOMP_utils.py. Simple plot example at the end.  

***Requirements:***
- Executed GRIB2CSV example. (Also specified in Demo.ipynb)

## Visualizations

**AvarageDailyErrors.ipynb**
Plots diurnal absolute errors for all stations. 

**Analysis_Tools.ipynb**
General statistical visualizations. 

**CorrelationTable.ipynb**
Creates table with Pearson's correlation coefficients for all stations. 

**MeanErrorSTDTable.ipynb**
Creates table with mean and standard deviation of absolute error for each station.

**ParameterPlots.ipynb**
Some visualisation examples. Correlation plots for LANTMET/MESAN parameters with confidence ellipse for each month. Error distribution histograms/boxplots for each month. 

***Requirements:***
- METCOMP_utils.py
- Extracted MESAN .csv -files using GRIB2CSV. (Optional time interval)

**correlation.ipynb**
Creates scatter plot for all parameters and data points. 

## How to execute the notebooks in Galaxy climate interactive JupyterLab
- Log in to Galaxy/climate at https://climate.usegalaxy.eu/
- In the tool search bar, search for "Interactive Climate Notebook"
- Execute a new notebook
- In the panel menu choose user/Active InteractiveTools 
- Choose "Climate Interactive Tool", this should open your new notebook
- Upload all files from the GitHub repository into the notebook directory 
- Choose one of the notebooks to run 



