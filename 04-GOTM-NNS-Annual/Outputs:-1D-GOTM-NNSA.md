#### View Model NetCDF Variables
Use [`ncdump -h`](https://github.com/NOAA-GLERL/FABM-demo/wiki/Required-Software-and-Useful-Tools#netcdf-tools) to look at the variables in `nnsa.nc`.

[plot_nnsa.R](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-nnsa/plot_nnsa.R) is self-explanatory. It reads the variables `temp`, `salt`, `rho`, and `u` from the NetCDF file and generates plots for those variables.

#### Example Plots
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-nnsa/variable_plots/nnsa.png" width="600">


