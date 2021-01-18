### view NetCDF file gotm-npzd.nc metadata in command shell
Use `ncdump` to view the NetCDF header and view variable names, units, etc.

To view all information about the header for NetCDF file named gotm-npzd.nc:
```CONSOLE
[~/../fabm-demo/gotm-npzd]$ ncdump -h gotm-npzd.nc | less
```
To view only the variable names and units:
```CONSOLE
[~/../fabm-demo/gotm-npzd]$ ncdump -h gotm-npzd.nc | grep -A 2 --no-group-separator "(.*) ;$"

        double time(time) ;
                time:long_name = "time" ;
                time:units = "seconds since 1998-01-01 00:00:00" ;
        float lon(lon) ;
                lon:units = "degrees_east" ;
                lon:long_name = "longitude" ;
        float lat(lat) ;
                lat:units = "degrees_north" ;
                lat:long_name = "latitude" ;
        float par(time, lat, lon) ;
                par:units = "W/m^2" ;
                par:long_name = "par" ;
        float temp(time, lat, lon) ;
                temp:units = "Celsius" ;
                temp:long_name = "temperature" ;
        float salt(time, lat, lon) ;
                salt:units = "1e-3" ;
                salt:long_name = "salinity" ;
        float npzd_nut(time, lat, lon) ;
                npzd_nut:units = "mmol m-3" ;
                npzd_nut:long_name = "npzd nutrients" ;
        float npzd_phy(time, lat, lon) ;
                npzd_phy:units = "mmol m-3" ;
                npzd_phy:long_name = "npzd phytoplankton" ;
        float npzd_zoo(time, lat, lon) ;
                npzd_zoo:units = "mmol m-3" ;
                npzd_zoo:long_name = "npzd zooplankton" ;
        float npzd_det(time, lat, lon) ;
                npzd_det:units = "mmol m-3" ;
                npzd_det:long_name = "npzd detritus" ;
        float npzd_PPR(time, lat, lon) ;
                npzd_PPR:units = "mmol m-3 d-1" ;
                npzd_PPR:long_name = "npzd gross primary production rate" ;
        float npzd_NPR(time, lat, lon) ;
                npzd_NPR:units = "mmol m-3 d-1" ;
                npzd_NPR:long_name = "npzd net community production rate" ;
        float npzd_PAR(time, lat, lon) ;
                npzd_PAR:units = "W m-2" ;
                npzd_PAR:long_name = "npzd photosynthetically active radiation" ;
        float total_nitrogen_calculator_result(time, lat, lon) ;
                total_nitrogen_calculator_result:units = "mmol m-3" ;
                total_nitrogen_calculator_result:long_name = "total_nitrogen_calculator result" ;
        float attenuation_coefficient_of_photosynthetic_radiative_flux_calculator_result(time, lat, lon) ;
                attenuation_coefficient_of_photosynthetic_radiative_flux_calculator_result:units = "m-1" ;
                attenuation_coefficient_of_photosynthetic_radiative_flux_calculator_result:long_name = "attenuation_coefficient_of_photosynthetic_radiative_flux_calculator result" ;
        float int_change_in_total_nitrogen(time, lat, lon) ;
                int_change_in_total_nitrogen:units = "mmol m-3*m" ;
                int_change_in_total_nitrogen:long_name = "integrated change in total_nitrogen" ;
```
#

### use R / RStudio to view NetCDF variables
The `ncdf4` library is used in this R script to read and plot variables from gotm-npzd.nc.

```Rscript
# based on sample code from Mark Rowe and https://www.r-bloggers.com/2016/08/a-netcdf-4-in-r-cheatsheet/

# NetCDF library
require(ncdf4)

# setup working environment and read NetCDF file
setwd("~/projects/fabm-demo/gotm-npzd/varplots")
ncfn = "~/projects/fabm-demo/gotm-npzd/gotm-npzd.nc"
nc = nc_open(ncfn, readunlim = FALSE) # read NetCDF file into R object 'nc'

# get details about NetCDF file
print(nc)  # show all attributes
nc$nvars # number of variables
nc$ndims # number of dimensions
nc$dim$time$len # dimension of time variable
names(nc$var) # list variables in nc

# details on npzd_nut variable
nc$var$npzd_nut$name
nc$var$npzd_nut$longname
nc$var$npzd_nut$units

# make array of dates in POSIX format
# env_nns_annual.dat started at 1999-01-01 00:00:00 and has record for each hour until 1999-01-01 00:00:00
seconds = ncvar_get(nc, "time") # time in NetCDF is in seconds
date = as.POSIXct("1998-01-01", tz="GMT") + seconds # add POSIX prefix to date array to make proper dates

# plot single variable
var = "npzd_phy"
vunits = ncatt_get(nc,var,"units")
vunits = vunits$value
values = ncvar_get(nc,var, start = c(1,1,1), count=c(1,1,-1))
plot(date,values,type="l",main=var,ylab=paste(var,'[',vunits,']',sep=' '))

# loop: plot all variables
varnames = names(nc$var) # get variables from nc
par(ask=TRUE) # setting for "Hit <Return> to see next plot"
for(ni in 1:length(varnames)){
  
  var = varnames[ni]
  values = ncvar_get(nc, var, start=c(1,1,1), count=c(1,1,-1))
  vunits = ncatt_get(nc,var,"units"); vunits = vunits$value
  
  # uncomment png() and graphics.off() to create .png files
  #png(file=paste0(var,".png"), width=4, height=4, units="in", pointsize = 10, res=300) 
  plot(date,values,type="l",main=var,ylab=paste(var,'[',vunits,']',sep=' '))
  #graphics.off() # uncomment to create .png file
}

par(ask=FALSE) # disable "Hit <Return> to see next plot"
```
#

### PNG plots
These PNGs and others are [here](https://github.com/NOAA-GLERL/FABM-demo/blob/main/0d-gotm-npzd/variable_plots).  

<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/0d-gotm-npzd/variable_plots/npzd_nut.png" width="400">
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/0d-gotm-npzd/variable_plots/npzd_phy.png" width="400">
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/0d-gotm-npzd/variable_plots/npzd_zoo.png" width="400">
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/0d-gotm-npzd/variable_plots/npzd_det.png" width="400">
