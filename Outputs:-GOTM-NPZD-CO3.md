### view BLANK.nc metadata in command shell
Use `ncdump` to view the NetCDF header and view variable names, units, etc.

To view all information about the header for NetCDF file named gotm-npzd-carbonate-*****.nc:
```CONSOLE
[~/fabm-demo/gotm-npzd-carbonate]$ ncdump -h gotm-npzd-carbonate.nc | less
```
To view only the variable names and units:
```CONSOLE
[~/fabm-demo/gotm-npzd-carbonate]$ ncdump -h gotm-npzd-carbonate.nc | grep -A 2 --no-group-separator "(.*) ;$"

```
#

### use R / RStudio to view NetCDF variables
plot_gotm-npzd-co3.R
The `ncdf4` library is used in this R script to read and plot variables from gotm-npzd.nc.

```Rscript

```
#

### PNG plots tkref: update
These PNGs and others are [here](https://github.com/NOAA-GLERL/FABM-demo/blob/main/02-gotm-npzd-co3/variable_plots).  

<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/02-gotm-npzd-co3/variable_plots/gotm-npzd-carbonate-w_10-s_DAT-dic_2100.png" width="600">