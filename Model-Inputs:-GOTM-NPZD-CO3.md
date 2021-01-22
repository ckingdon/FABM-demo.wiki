## fabm/src/drivers/0d/fabm0d.F90
This page refers to the [[Model Inputs: 0D GOTM NPZD]] and [[Test Run: 0D GOTM NPZD]] for descriptions of several the procedures and required input files.

As in the case with the GOTM-NPZD example, `fabm0d.F90` reads the the input files, initializes the model, then begins the process of coordinating interaction between hydrodynamic and biogeochemical models.

required files: `fabm-model-npzd-carbonate.yaml`, `run.nml`, `input.yaml`, `output.yaml`, `env_nns_annual.dat`, `wind.dat`
#

#### prepare working directory and inputs
Make a working directory and create a symbolic link to `fabm0d` in it. Copy input and configuration files from [0d-gotm-npzd-co3](https://github.com/NOAA-GLERL/FABM-demo/tree/main/0d-gotm-npzd-co3) to this directory. The [FABM-demo zip file](https://github.com/NOAA-GLERL/FABM-demo/archive/main.zip) contains all example data and configuration files.

```console
[~/fabm-demo]$ mkdir gotm-npzd-co3

[~/fabm-demo]$ cd gotm-npzd-co3/

[~/fabm-demo/gotm-npzd-co3]$ ln -s ../bin/fabm0d .

[~/fabm-demo/gotm-npzd-co3]$ ls -Ggh

-rwxr-xr-x 1 394K Dec  1 20:21 env_nns_annual.dat
lrwxrwxrwx 1   13 Dec  1 20:27 fabm0d -> ../bin/fabm0d
-rwxr-xr-x 1 2.4K Dec 22 15:44 fabm-gotm-npzd-carbonate.yaml
-rwxr-xr-x 1   89 Dec 22 15:32 input.yaml
-rwxr-xr-x 1  722 Jan  4 22:25 output.yaml
-rwxr-xr-x 1  757 Dec 22 15:42 run.nml
-rwxr-xr-x 1 218K Dec 14 02:43 wind.dat
```
#
#### run.nml
This namelist file is the same as [[run.nml|Model Inputs: 0D GOTM NPZD#runnml]] from the previous example.
#

#### fabm-gotm-npzd-carbonate.yaml
See the description for [[fabm-gotm-npzd.yaml|Model Inputs: 0D GOTM NPZD#fabm-gotm-npzdyaml]] from the previous example.

Adding the `pml/carbonate` model looks like this:

```YAML
instances:
  carbonate:
    model: pml/carbonate
    parameters:
      alk_param: true      # compute alkalinity as linear function of salinity, default = true
      alk_offset: 520.1    # offset for alkalinity as linear function of salinity (mEq m-3), default = 520.1
      alk_slope: 51.24     # scale factor for alkalinity as linear function of salinity (mEq m-3), default = 51.24
      pCO2a: 367.0         # mole fraction of atmospheric CO2 (ppm), default = 0.0
    initialization:
      dic: 2200.0          # total dissolved inorganic carbon (mmol m-3)
  npzd:
    model: gotm/npzd
    parameters:
      p0: 0.0225           # background phytoplankton concentration (mmol m-3), default = 0.0225
      z0: 0.0225           # background zooplankton concentration (mmol m-3), default = 0.0225
      kc: 0.03             # specific light extinction of phytoplankton and detritus (m2 mmol-1), default = 0.03
      i_min: 25.0          # minimum light intensity in euphotic zone (W m-2), default = 25.0
      rmax: 1.0            # maximum specific growth rate of phytoplankton (d-1), default = 1.0
      gmax: 0.2            # maximum specific grazing rate of zooplankton (d-1), default = 0.5
      iv: 1.1              # Ivlev grazing constant (m3 mmol-1), default = 1.1
      alpha: 1.35          # half-saturation nutrient concentration for phytoplankton (mmol m-3), default = 0.3
      rpn: 0.01            # loss rate of phytoplankton to nutrients (d-1), default = 0.01
      rzn: 0.01            # loss rate of zooplankton to nutrients (d-1), default = 0.01
      rdn: 0.003           # detritus remineralization rate (d-1), default = 0.003
      rpdu: 0.02           # phytoplankton mortality in euphotic zone (d-1), default = 0.02
      rpdl: 0.1            # phytoplankton mortality below euphotic zone (d-1), default = 0.1
      rzd: 0.02            # zooplankton mortality (d-1), default = 0.02
      w_p: -1.0            # vertical velocity of phytoplankton (<0 for sinking) (m d-1), default = -1.0
      w_d: -5.0            # vertical velocity of detritus  (<0 for sinking) (m d-1), default = -5.0
    initialization:
      nut: 4.5             # nutrients (mmol m-3)
      phy: 1e-15           # phytoplankton (mmol m-3)
      zoo: 1e-15           # zooplankton (mmol m-3)
      det: 4.5             # detritus (mmol m-3)
    coupling:
      dic: carbonate/dic   # total dissolved inorganic carbon (mmol m-3)
```

#### input.yaml
This file is used to prescribe model-dependent input variables for the specified biogeochemical models. These inputs can be depth-dependent (>0D) or -independent (0D).

```YAML
wind_speed:                
#  constant_value: 10.0
#  method: 0   # method [0=constant, 2=from file; default=0]
  file: wind.dat
  method: 2   # method [0=constant, 2=from file; default=0]
  column: 1
```
#

#### wind.dat
Structured in the same manner as [[env_nns_annual.dat|Model Inputs: 0D GOTM NPZD#env_nns_annualdat]], this file contains hourly observations of the local wind speed. If other models are coupled it should be possible to add columns to create a file that holds multiple input variables. `input.yaml` would be adjusted to reflect the addition of variables.

```CONSOLE
[~/../gotm-npzd-co3/in_dat]$ head wind.dat && echo .. && tail wind.dat
1998-01-01 00:00:00 8.07                                              
1998-01-01 01:00:00 7.89                                              
1998-01-01 02:00:00 7.84                                              
1998-01-01 03:00:00 7.68                                              
1998-01-01 04:00:00 7.51                                              
1998-01-01 05:00:00 7.35                                              
1998-01-01 06:00:00 7.27                                              
1998-01-01 07:00:00 7.54                                              
1998-01-01 08:00:00 7.69                                              
1998-01-01 09:00:00 7.69                                              
..                                                                    
1998-12-31 15:00:00 7.46                                              
1998-12-31 16:00:00 7.46                                              
1998-12-31 17:00:00 7.46                                              
1998-12-31 18:00:00 7.46                                              
1998-12-31 19:00:00 7.46                                              
1998-12-31 20:00:00 7.46                                              
1998-12-31 21:00:00 7.46                                              
1998-12-31 22:00:00 7.46                                              
1998-12-31 23:00:00 7.46                                              
1999-01-01 00:00:00 7.46                                              
```

#### output.yaml
This yaml file is the same as [[output.yaml|Model Inputs: 0D GOTM NPZD#outputyaml]] from a previous example.
#

#### env_nns_annual.dat
This dat file is the same as [[env_nns_annual.dat|Model Inputs: 0D GOTM NPZD#env_nns_annualdat]] from a previous example.
#

https://github.com/fabm-model/fabm/wiki/GOTM#setting-up-a-simulation-with-fabm-support

```console
WARNING! input.yaml: Variable "temp" is not present in any biogeochemical model.
        Reading temp from:
            env_nns_annual.dat
```
