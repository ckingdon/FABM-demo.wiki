#### gotm-npzd.nc metadata and variables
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

#### use R / RStudio to view NetCDF
The `ncdf4` library is used in this R script (contributed by Mark Rowe) to read and plot variables from gotm-npzd.nc.

```