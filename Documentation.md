## METCOMP_utils.py
Function collection containing functions expected to be used in several scripts. Needs to be in the same directory as the script/notebook that is executed.

## GRIB2CSV.ipynb
Fetch archived GRIB-files and extract tabular data. Note: This may take several days if the interval/list of stations is large.

**Requirements:**
- METCOMP_utils.py
- Executed on Galaxy climate interactive JupyterLab

## Demo.ipynb
Simple demonstration how to read extracted tabular data and fetch historical LANTMET station data. Both these function can be found in METCOMP_utils.py. Simple plot example at the end.

**Requirements:**
- Executed GRIB2CSV example. (Also specified in Demo.ipynb)

## ParameterPlots.ipynb
Some visualisation examples. Correlation plots for LANTMET/MESAN parameters with confidence ellipse for each month. Error distribution histograms/boxplots for each month.

**Requirements:**
- METCOMP_utils.py
- Extracted MESAN .csv -files using GRIB2CSV. (Optional time interval)

## How to execute the notebooks in Galaxy climate interactive JupyterLab
- Log in to Galaxy/climate at https://climate.usegalaxy.eu/
- In the tool search bar, search for "Interactive Climate Notebook"
- Execute a new notebook
- In the panel menu choose user/Active InteractiveTools 
- Choose "Climate Interactive Tool", this should open your new notebook
- Upload all files from the GitHub repository into the notebook directory 
- Choose one of the notebooks to run 



