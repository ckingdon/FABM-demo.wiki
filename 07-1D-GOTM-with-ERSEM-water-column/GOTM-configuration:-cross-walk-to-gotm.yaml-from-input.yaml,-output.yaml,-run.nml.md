
** NOTE: This page is out of date and not accurate. **

This is a brief explanation of how variables and settings from input files for past versions of `gotm` or `famb0d` (input.yaml, run.nml, output.yaml) can be cross-walked to fit into more modern `gotm.yaml` configuration file. These settings have not yet been tested. I plan to test them in the upcoming GOTM-ERSEM 1D demonstration and will update this page with what I learn from that demonstration. Note that `gotm.yaml` is not used by `fabm0d`.

#### creating a template GOTM yaml configuration file

GOTM command options:
```CONSOLE
[~/../fabm-demo/gotm-npzd-co3]$ ./gotm -h
Usage: gotm [OPTIONS]

Options:

  -h, --help            print usage information and exit
  -v, --version         print version information
  -c, --compiler        print compilation options
  <yaml_file>           read configuration from file (default gotm.yaml)
  --output_id <string>  append to output file names - before extension
  --read_nml            read configuration from namelist files
  --write_yaml <file>   save yaml configuration to file
  --detail <level>      settings to include in saved yaml file (0: minimum, 1: common, 2: advanced)
  --write_schema <file> save configuration schema in xml format to file
```

``--write_yaml <file>``  
This will create a template that can be populated with settings that are appropriate for your model. It is easiest/safest to run this command in an empty directory. If there are other settings files (e.g. input.yaml, run.nml, etc) in the directory GOTM will read those files and attempt to carry out a model run.


```CONSOLE
[~/../gotm-npzd-co3/gotmyamltemplate]$ ../gotm --write_yaml gotm_template.yaml
 ------------------------------------------------------------------------
 GOTM started on 2020/12/22 at 13:43:57
 ------------------------------------------------------------------------
    init_gotm
 ------------------------------------------------------------------------
        configuring modules ....
    init_airsea_yaml
        done
    init_observations_yaml
    init_stokes_drift_yaml
        done
    init_turbulence_yaml
        done.
    init_meanflow_yaml
        done
    init_eqstate_yaml
        done.
 Your configuration has been written to gotm_template.yaml.
0
```
The 296-line template is shown at the bottom of this page.

#### run.nml
```FORTRAN
&model_setup
title='test'
start="1998-01-01 00:00:00"
stop="1999-01-01 00:00:00"
dt=1800
ode_method=3
repair_state=.false.
/

!-------------------------------------------------------
! swr_method: 
! 0 - calculate from cloud,time,lon,lat
! 1 - read from file, but calculate PAR incl. extinction
! 2 - read from file, assume values to be PAR
!-------------------------------------------------------

&environment
env_file='env_nns_annual.dat'    ! ignored, specified by input.yaml
swr_method=0
albedo_correction=.true.
latitude=54.0
longitude=9.0
cloud=0.0
par_fraction=1.0
depth=10.
par_background_extinction=0.05
apply_self_shading=.false.
/

&output
output_format=1
output_file='gotmoutput'  ! ignored, specified by output.yaml
nsave=0
add_environment=.true.
add_conserved_quantities=.false.
add_diagnostic_variables=.true.
/
```

#### input.yaml
Note that only variables related to the biogeochemical model should be placed here. You can not specify environmental forcing data here.

```YAML
wind_speed:
  constant_value: 10.0
#  file: dat_files/wind.dat   # relative path to file wind.dat
#  method: 2                  # method [0=constant, 2=from file; default=0]
#  column: 1                  # index of column to read from [default=1]
```

#### output.yaml
```YAML
nc/gotm-npzd-carbonate-w_10-s_0-dic_2200:
   title: FABM 0d driver model simulation
   time_unit: dt                         
   time_step: 6                          
   variables:                            
      - source: *                        
#      - source: par                     
#      - source: temp                    
#      - source: salt                    
#      - source: wind                    
#      - source: carbonate_dic           
#      - source: carbonate_alk           
#      - source: carbonate_pH            
#      - source: carbonate_pCO2          
#      - source: carbonate_CarbA         
#      - source: carbonate_Bicarb        
#      - source: carbonate_Carb          
#      - source: carbonate_Om            
#      - source: carbonate_CO2_flux      
#      - source: npzd_nut                
#      - source: npzd_phy                
#      - source: npzd_zoo                
#      - source: npzd_det                
#      - source: npzd_PPR                
#      - source: npzd_NPR                
#      - source: npzd_PAR                
```
#### `gotm_crosswalk.yaml`
```YAML
title: test                                     #--run.nml--#  # simulation title used in output [default=GOTM simulation]
location:
   name: cross-walk: run.nml/input.yaml/output.yaml      # station name used in output [default=GOTM site]
   latitude: 54.0                               #--run.nml--#  # latitude [degrees North; min=-90.0; max=90.0; default=0.0]
   longitude: 9.0                               #--run.nml--#  # longitude [degrees East; min=-360.0; max=360.0; default=0.0]
   depth: 10.0                                  #--run.nml--#  # water depth [m; min=0.0; default=100.0]
time:
   start: 1998-01-01 00:00:00                   #--run.nml--#  # start date and time [yyyy-mm-dd HH:MM:SS; default=2017-01-01 00:00:00]
   stop: 1999-01-01 00:00:00                    #--run.nml--#  # stop date and time [yyyy-mm-dd HH:MM:SS; default=2018-01-01 00:00:00]
   dt: 1800.0                                   #--run.nml--#  # time step for integration [s; min=0.0; default=3600.0]
grid:
   nlev: 1                                      #--run.nml--#  # number of layers [min=1; default=100]
   method: 0                                    # layer thicknesses [0=equal by default with optional zooming, 1=prescribed relative fractions, 2=prescribed thicknesses; default=0]
   ddu: 0.0                                     # surface zooming [dimensionless; min=0.0; default=0.0]
   ddl: 0.0                                     # bottom zooming [dimensionless; min=0.0; default=0.0]
   file:                                        # file with custom grid [default=]
temperature:                                    # temperature profile used for initialization and optionally relaxation
   method: 2                                    # method [0=off, 1=analytical, 2=from file; default=0]
   file: dat_files/env_nns_annual.dat           #--run.nml--#  # path to file with series of profiles [default=]`
   column: 1                                    # index of column to read from [default=1]
   analytical:
      method: 1                                 # type of analytical initial temperature profile [1=constant, 2=two layers, 3=from salinity and buoyancy frequency; default=1]
      z_t1: 0.0                                 # upper layer thickness [m; min=0.0; default=0.0]
      t_1: 0.0                                  # upper layer temperature [Celsius; min=0.0; max=40.0; default=0.0]
      z_t2: 0.0                                 # lower layer thickness [m; min=0.0; default=0.0]
      t_2: 0.0                                  # lower layer temperature [Celsius; min=0.0; max=40.0; default=0.0]
      obs_NN: 0.0                               # constant buoyancy frequency [s^-2; min=0.0; default=0.0]
   relax:                                       # relax model temperature to observed/prescribed value
      tau: 1.00000000E+15                       # time scale for interior layer [s; min=0.0; default=1.00000000E+15]
salinity:                                       # salinity profile used for initialization and optionally relaxation
   method: 2                                    # method [0=off, 1=analytical, 2=from file; default=0]
   file: dat_files/env_nns_annual.dat           #--run.nml--#  # path to file with series of profiles [default=]`
   column: 2                                    # index of column to read from [default=1]
   analytical:
      method: 1                                 # type of analytical initial salinity profile [1=constant, 2=two layers, 3=from temperature and buoyancy frequency; default=1]
      z_s1: 0.0                                 # upper layer thickness [m; min=0.0; default=0.0]
      s_1: 0.0                                  # upper layer salinity [psu; min=0.0; max=40.0; default=0.0]
      z_s2: 0.0                                 # lower layer thickness [m; min=0.0; default=0.0]
      s_2: 0.0                                  # lower layer salinity [psu; min=0.0; max=40.0; default=0.0]
      obs_NN: 0.0                               # constant buoyancy frequency [s^-2; min=0.0; default=0.0]
   relax:                                       # relax model salinity to observed/prescribed value
      tau: 1.00000000E+15                       # time scale for interior layer [s; min=0.0; default=1.00000000E+15]
surface:
   fluxes:                                      # heat and momentum fluxes
      method: 0                                 # method to calculate fluxes from meteorology [0=use prescribed fluxes, 1=Kondo (1975), 2=Fairall et al. (1996); default=0]
      heat:                                     # prescribed total heat flux (sensible, latent and net back-radiation)
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [W/m^2; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      tx:                                       # prescribed momentum flux in West-East direction
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [Pa; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      ty:                                       # prescribed momentum flux in South-North direction
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [Pa; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
   meteo:
      u10:                                      # wind speed in West-East direction @ 10 m
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      v10:                                      # wind speed in South-North direction @ 10 m
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      airp:                                     # air pressure
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [Pa; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      airt:                                     # air temperature @ 2 m
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [Celsius or K; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      hum:                                      # humidity @ 2 m
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
         type: 1                                # humidity metric [1=relative humidity (%), 2=wet-bulb temperature, 3=dew point temperature, 4=specific humidity (kg/kg); default=1]
      cloud:                                    #--run.nml--# may be same as cloud=0.0 setting # cloud cover
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [fraction; min=0.0; max=1.0; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      swr:                                      #--run.nml--# options are not the same # shortwave radiation
         method: 0                              #--run.nml--#  # method [0=constant, 2=from file, 3=from time, location and cloud cover; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [W/m^2; min=0.0; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      precip:                                   # precipitation
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
         flux_impact: false                     # include effect on fluxes of sensible heat and momentum [default=false]
      calc_evaporation: false                   # calculate evaporation from meteorological conditions [default=false]
   longwave_radiation:                          # net longwave radiation
      method: 1                                 # method [0=from file, 1=Clark, 2=Hastenrath, 3=Bignami, 4=Berliand, 5=Josey-1, 6=Josey-2; default=1]
      file:                                     # path to file with time series [default=]
      column: 1                                 # index of column to read from [default=1]
   albedo:                                      #--run.nml--# may be related to albedo_correction=.true. setting
      method: 1                                 # method to compute albedo [0=constant, 1=Payne (1972), 2=Cogley (1979); default=1]
      constant_value: 0.0                       # constant value to use throughout the simulation [fraction; min=0.0; max=1.0; default=0.0]
   roughness:
      charnock: false                           # use Charnock (1955) roughness adaptation [default=false]
      charnock_val: 1400.0                      # empirical constant for roughness adaptation [dimensionless; min=0.0; default=1400.0]
      z0s_min: 0.02                             # hydrodynamic roughness (minimum value if Charnock adaptation is used) [m; min=0.0; default=0.02]
bottom:
   h0b: 0.05                                    # physical bottom roughness [m; min=0.0; default=0.05]
light_extinction:                               #--run.nml--# is this where light column from env_nns_annual.dat is specified??
           #--run.nml--# is this where light column from env_nns_annual.dat is specified??
           # or, par_background_extinction ??, or both??
   method: 1                                    # water type [1=Jerlov type I, 2=Jerlov type 1 (upper 50 m), 3=Jerlov type IA, 4=Jerlov type IB, 5=Jerlov type II, 6=Jerlov type III, 7=custom; default=1]
   A:                                           # non-visible fraction of shortwave radiation
      method: 0                                 # method [0=constant, 2=from file; default=0]
      constant_value: 0.7                       # value to use throughout the simulation [fraction; min=0.0; max=1.0; default=0.7]
      file:                                     # path to file with time series [default=]
      column: 1                                 # index of column to read from [default=1]
   g1:                                          # e-folding depth of non-visible shortwave radiation
      method: 0                                 # method [0=constant, 2=from file; default=0]
      constant_value: 0.4                       # value to use throughout the simulation [m; min=0.0; default=0.4]
      file:                                     # path to file with time series [default=]
      column: 1                                 # index of column to read from [default=1]
   g2:                                          # e-folding depth of visible shortwave radiation
      method: 0                                 # method [0=constant, 2=from file; default=0]
      constant_value: 8.0                       # value to use throughout the simulation [m; min=0.0; default=8.0]
      file:                                     # path to file with time series [default=]
      column: 1                                 # index of column to read from [default=1]
turbulence:
   turb_method: 3                               # turbulence closure [0=convective adjustment, 2=first-order, 3=second-order, 100=cvmix; default=3]
   tke_method: 2                                # turbulent kinetic energy equation [1=algebraic length scale equation, 2=differential equation for tke (k-epsilon style), 3=differential equation for q^2/2 (Mellor-Yamada style); default=2]
   len_scale_method: 8                          # dissipative length scale [1=parabolic, 2=triangular, 3=Xing and Davies (1995), 4=Robert and Ouellet (1987), 5=Blackadar (two boundaries) (1962), 6=Bougeault and Andre (1986), 7=Eifler and Schrimpf (ISPRAMIX) (1992), 8=dynamic dissipation rate equation, 9=dynamic Mellor-Yamada q^2 l-equation, 10=generic length scale (GLS); default=8]
   stab_method: 1                               # stability functions [1=constant, 2=Munk and Anderson (1954), 3=Schumann and Gerz (1995), 4=Eifler and Schrimpf (1992); default=1]
   turb_param:
      cm0_fix: 5.47700000E-01                   # value of cm0 [dimensionless; min=0.0; default=5.47700000E-01]
      Prandtl0_fix: 0.74                        # turbulent Prandtl-number [dimensionless; min=0.0; default=0.74]
      cw: 100.0                                 # constant of the wave-breaking model [dimensionless; min=0.0; default=100.0]
      compute_kappa: false                      # compute von Karman constant from model parameters [default=false]
      kappa: 0.4                                # von Karman constant [dimensionless; min=0.0; default=0.4]
      compute_c3: true                          # compute c3 (E3 for Mellor-Yamada) from steady-state Richardson number [default=true]
      Ri_st: 0.25                               # desired steady-state Richardson number [dimensionless; min=0.0; default=0.25]
      length_lim: true                          # apply Galperin et al. (1988) length scale limitation [default=true]
      galp: 0.27                                # coefficient for length scale limitation [dimensionless; min=0.0; default=0.27]
      const_num: 5.00000000E-04                 # constant eddy diffusivity [m^2/s; min=0.0; default=5.00000000E-04]
      const_nuh: 5.00000000E-04                 # constant heat diffusivity [m^2/s; min=0.0; default=5.00000000E-04]
      k_min: 1.00000000E-10                     # minimum turbulent kinetic energy [m^2/s^2; min=0.0; default=1.00000000E-10]
      eps_min: 1.00000000E-12                   # minimum dissipation rate [m^2/s^3; min=0.0; default=1.00000000E-12]
      kb_min: 1.00000000E-10                    # minimum buoyancy variance [m^2/s^4; min=0.0; default=1.00000000E-10]
      epsb_min: 1.00000000E-14                  # minimum buoyancy variance destruction rate [m^2/s^5; min=0.0; default=1.00000000E-14]
mimic_3d:                                       # effects of horizontal gradients
   ext_pressure:                                # external pressure
      mode: 0                                   # formulation [0=horizontal gradient in surface elevation, 1=horizontal velocities at given height above bed, 2=vertically averaged horizontal velocities; default=0]
      dpdx:                                     # pressure in West-East direction
         method: 0                              # method [0=constant, 1=from tidal constituents, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
         AmpM: 0.0                              # amplitude of 1st harmonic [dimensionless; default=0.0]
         PhaseM: 0.0                            # phase of 1st harmonic [s; default=0.0]
         AmpS: 0.0                              # amplitude of 2nd harmonic [dimensionless; default=0.0]
         PhaseS: 0.0                            # phase of 2nd harmonic [s; default=0.0]
      dpdy:                                     # pressure in South-North direction
         method: 0                              # method [0=constant, 1=from tidal constituents, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
         AmpM: 0.0                              # amplitude of 1st harmonic [dimensionless; default=0.0]
         PhaseM: 0.0                            # phase of 1st harmonic [s; default=0.0]
         AmpS: 0.0                              # amplitude of 2nd harmonic [dimensionless; default=0.0]
         PhaseS: 0.0                            # phase of 2nd harmonic [s; default=0.0]
      h:                                        # height above bed
         method: 0                              # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m; min=0.0; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      PeriodM: 44714.0                          # period of 1st tidal harmonic (eg. M2-tide) [s; default=44714.0]
      PeriodS: 43200.0                          # period of 2nd tidal harmonic (eg. S2-tide) [s; default=43200.0]
   int_press:                                   # internal pressure
      dtdx:                                     # temperature gradient in West-East direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [Celsius/m; default=0.0]
         file:                                  # path to file with series of profiles [default=]
         column: 1                              # index of column to read from [default=1]
      dtdy:                                     # temperature gradient in South-North direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [Celsius/m; default=0.0]
         file:                                  # path to file with series of profiles [default=]
         column: 1                              # index of column to read from [default=1]
      dsdx:                                     # salinity gradient in West-East direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [psu/m; default=0.0]
         file:                                  # path to file with series of profiles [default=]
         column: 1                              # index of column to read from [default=1]
      dsdy:                                     # salinity gradient in South-North direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [psu/m; default=0.0]
         file:                                  # path to file with series of profiles [default=]
         column: 1                              # index of column to read from [default=1]
      t_adv: false                              # horizontally advect temperature [default=false]
      s_adv: false                              # horizontally advect salinity [default=false]
   zeta:                                        # surface elevation
      method: 0                                 # method [0=constant, 1=from tidal constituents, 2=from file; default=0]
      constant_value: 0.0                       # value to use throughout the simulation [m; default=0.0]
      file:                                     # path to file with time series [default=]
      column: 1                                 # index of column to read from [default=1]
      period_1: 44714.0                         # period of 1st harmonic (eg. M2-tide) [s; default=44714.0]
      amp_1: 0.0                                # amplitude of 1st harmonic [m; default=0.0]
      phase_1: 0.0                              # phase of 1st harmonic [s; default=0.0]
      period_2: 43200.0                         # period of 2nd harmonic (eg. S2-tide) [s; default=43200.0]
      amp_2: 0.0                                # amplitude of 2nd harmonic [m; default=0.0]
      phase_2: 0.0                              # phase of 2nd harmonic [s; default=0.0]
   w:                                           # vertical velocity
      max:                                      # maximum velocity
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      height:                                   # height of maximum velocity
         method: 1                              # method [1=constant, 2=from file; default=1]
         constant_value: 0.0                    # value to use throughout the simulation [m; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      adv_discr: 6                              # vertical advection scheme [1=first-order upstream, 3=third-order upstream-biased polynomial, 4=third-order TVD with Superbee limiter, 5=third-order TVD with MUSCL limiter, 6=third-order TVD with ULTIMATE QUICKEST limiter; default=6]
velocities:                                     # observed/prescribed horizontal velocities
   u:                                           # velocity in West-East direction
      method: 0                                 # method [0=off, 2=from file; default=0]
      file:                                     # path to file with series of profiles [default=]
      column: 1                                 # index of column to read from [default=1]
   v:                                           # velocity in South-North direction
      method: 0                                 # method [0=off, 2=from file; default=0]
      file:                                     # path to file with series of profiles [default=]
      column: 1                                 # index of column to read from [default=1]
   relax:                                       # relax model velocities towards observed/prescribed value
      tau: 1.00000000E+15                       # time scale [s; min=0.0; default=1.00000000E+15]
      ramp: 1.00000000E+15                      # duration of initial relaxation period [s; min=0.0; default=1.00000000E+15]
stokes_drift:                                   # observed/prescribed Stokes drift
   us:                                          # Stokes drift in West-East direction
      method: 0                                 # method [0=off, 2=from file, 3=exponential profile, 4=empirical theory-wave of Li et al., 2017; default=0]
      file:                                     # path to file with series of profiles [default=]
      column: 1                                 # index of column to read from [default=1]
   vs:                                          # Stokes drift in South-North direction
      method: 0                                 # method [0=off, 2=from file, 3=exponential profile, 4=empirical theory-wave of Li et al., 2017; default=0]
      file:                                     # path to file with series of profiles [default=]
      column: 1                                 # index of column to read from [default=1]
   dusdz:                                       # Stokes drift shear in West-East direction
      method: 0                                 # method [0=off, 2=from file, 3=compute from us; default=0]
      file:                                     # path to file with series of profiles [default=]
      column: 1                                 # index of column to read from [default=1]
   dvsdz:                                       # Stokes drift shear in South-North direction
      method: 0                                 # method [0=off, 2=from file, 3=compute from vs; default=0]
      file:                                     # path to file with series of profiles [default=]
      column: 1                                 # index of column to read from [default=1]
   exponential:                                 # exponential Stokes drift profile defined by surface value and decay depth
      us0:                                      # Surface Stokes drift in West-East direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      vs0:                                      # Surface Stokes drift in South-North direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      ds:                                       # Stokes drift decay depth
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 5.0                    # value to use throughout the simulation [m; min=0.0; default=5.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
   empirical:                                   # approximate Stokes drift from empirical wave spectrum following Li et al., 2017
      uwnd:                                     # Surface wind for Stokes drift in West-East direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
      vwnd:                                     # Surface wind for Stokes drift in South-North direction
         method: 0                              # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0                    # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                                  # path to file with time series [default=]
         column: 1                              # index of column to read from [default=1]
eq_state:                                       # equation of state
   mode: 2                                      # formula [1=UNESCO, 2=Jackett et al. (2005); default=2]
   method: 1                                    # implementation [1=full with in-situ temperature/density, 2=full with potential temperature/density, 3=linearized at T0,S0,p0, 4=linearized at T0,S0,p0,dtr0,dsr0; default=1]
   T0: 10.0                                     # reference temperature [Celsius; min=-2.0; default=10.0]
   S0: 35.0                                     # reference salinity [psu; min=0.0; default=35.0]
   p0: 0.0                                      # reference pressure [Pa; default=0.0]
   dtr0: -0.17                                  # thermal expansion coefficient [kg/m^3/K; default=-0.17]
   dsr0: 0.78                                   # saline expansion coefficient [kg/m^3/psu; default=0.78]
restart:
   load: false                                  # initialize simulation with state stored in restart.nc [default=false]
output:
    nc/gotm-npzd-carbonate_gotmyaml:            #--output.yaml--#  # path of output file, excluding extension
      format: netcdf                            # format [text, netcdf; default=netcdf]
      title: FABM 0d driver model simulation    #--output.yaml--#  # title [default=GOTM simulation]
      time_unit: dt                             #--output.yaml--#  # time unit [second, hour, day, month, year, dt=model time step; default=day]
      time_step: 6                              #--output.yaml--#  # number of time units between output [min=1; default=1]
      time_method: point                        # treatment of time dimension [point=instantaneous, mean, integrated; default=point]
      variables:                                #--output.yaml--#
      - source: *                               # variable name in model
      #- source: par
      #- source: temp
      #- source: salt
      #- source: wind
      #- source: carbonate_dic
      #- source: carbonate_alk
      #- source: carbonate_pH
      #- source: carbonate_pCO2
      #- source: carbonate_CarbA
      #- source: carbonate_Bicarb
      #- source: carbonate_Carb
      #- source: carbonate_Om
      #- source: carbonate_CO2_flux
      #- source: npzd_nut
      #- source: npzd_phy
      #- source: npzd_zoo
      #- source: npzd_det
      #- source: npzd_PPR
      #- source: npzd_NPR
      #- source: npzd_PAR
fabm:                                    # Framework for Aquatic Biogeochemical Models
   use: true                             # enable FABM [default=false]
   freshwater_impact: true               # enable dilution/concentration by precipitation/evaporation [default=true]
   feedbacks:                            # feedbacks to physics
      shade: false                       #--run.nml--#  # interior light absorption [default=false]
      albedo: true                       #--run.nml--#  # surface albedo [default=false]
      surface_drag: true                 # surface drag [default=false]
   repair_state: false                   # clip state to minimum/maximum boundaries [default=false]
   numerics:
      ode_method: 3                      #--run.nml--#  # time integration scheme applied to source terms [1=Forward Euler, 2=Runge-Kutta 2, 3=Runge-Kutta 4, 4=first-order Patanker, 5=second-order Patanker, 7=first-order modified Patanker, 8=second-order modified Patanker, 10=first-order extended modified Patanker, 11=second-order extended modified Patankar; default=1]
      split_factor: 1                    # number of substeps used for source integration [min=1; max=100; default=1]
      w_adv_discr: 6                     # vertical advection scheme for settling/rising [1=first-order upstream, 3=third-order upstream-biased polynomial, 4=third-order TVD with Superbee limiter, 5=third-order TVD with MUSCL limiter, 6=third-order TVD with ULTIMATE QUICKEST limiter; default=6]
      cnpar: 1.0                         #--run.nml--# par_fraction=1.0 ?? # "implicitness" of diffusion scheme [fraction; min=0.0; default=1.0]
      #--#
   input:
       wind_speed:                       #--input.yaml--#  see pml/carbonate.F90  # name of the variable as known to FABM
        file: dat_files/wind.dat
        method: 2                        # method [0=constant, 2=from file; default=0]
        column: 1                        # index of column to read from [default=1] 
        #constant_value: 10.0             # value to use throughout the simulation [default=0.0]
```

#### `gotm_template.yaml`
<details><summary>gotm_template.yaml: click to see the 296 line template</summary>
<p>

```YAML
title: GOTM simulation             # simulation title used in output [default=GOTM simulation]
location:
   name: GOTM site                 # station name used in output [default=GOTM site]
   latitude: 0.0                   # latitude [degrees North; min=-90.0; max=90.0; default=0.0]
   longitude: 0.0                  # longitude [degrees East; min=-360.0; max=360.0; default=0.0]
   depth: 100.0                    # water depth [m; min=0.0; default=100.0]
time:
   start: 2017-01-01 00:00:00      # start date and time [yyyy-mm-dd HH:MM:SS; default=2017-01-01 00:00:00]
   stop: 2018-01-01 00:00:00       # stop date and time [yyyy-mm-dd HH:MM:SS; default=2018-01-01 00:00:00]
   dt: 3600.0                      # time step for integration [s; min=0.0; default=3600.0]
grid:
   nlev: 100                       # number of layers [min=1; default=100]
   method: 0                       # layer thicknesses [0=equal by default with optional zooming, 1=prescribed relative fractions, 2=prescribed thicknesses; default=0]
   ddu: 0.0                        # surface zooming [dimensionless; min=0.0; default=0.0]
   ddl: 0.0                        # bottom zooming [dimensionless; min=0.0; default=0.0]
   file:                           # file with custom grid [default=]
temperature:                       # temperature profile used for initialization and optionally relaxation
   method: 0                       # method [0=off, 1=analytical, 2=from file; default=0]
   file:                           # path to file with series of profiles [default=]
   column: 1                       # index of column to read from [default=1]
   analytical:
      method: 1                    # type of analytical initial temperature profile [1=constant, 2=two layers, 3=from salinity and buoyancy frequency; default=1]
      z_t1: 0.0                    # upper layer thickness [m; min=0.0; default=0.0]
      t_1: 0.0                     # upper layer temperature [Celsius; min=0.0; max=40.0; default=0.0]
      z_t2: 0.0                    # lower layer thickness [m; min=0.0; default=0.0]
      t_2: 0.0                     # lower layer temperature [Celsius; min=0.0; max=40.0; default=0.0]
      obs_NN: 0.0                  # constant buoyancy frequency [s^-2; min=0.0; default=0.0]
   relax:                          # relax model temperature to observed/prescribed value
      tau: 1.00000000E+15          # time scale for interior layer [s; min=0.0; default=1.00000000E+15]
salinity:                          # salinity profile used for initialization and optionally relaxation
   method: 0                       # method [0=off, 1=analytical, 2=from file; default=0]
   file:                           # path to file with series of profiles [default=]
   column: 1                       # index of column to read from [default=1]
   analytical:
      method: 1                    # type of analytical initial salinity profile [1=constant, 2=two layers, 3=from temperature and buoyancy frequency; default=1]
      z_s1: 0.0                    # upper layer thickness [m; min=0.0; default=0.0]
      s_1: 0.0                     # upper layer salinity [psu; min=0.0; max=40.0; default=0.0]
      z_s2: 0.0                    # lower layer thickness [m; min=0.0; default=0.0]
      s_2: 0.0                     # lower layer salinity [psu; min=0.0; max=40.0; default=0.0]
      obs_NN: 0.0                  # constant buoyancy frequency [s^-2; min=0.0; default=0.0]
   relax:                          # relax model salinity to observed/prescribed value
      tau: 1.00000000E+15          # time scale for interior layer [s; min=0.0; default=1.00000000E+15]
surface:
   fluxes:                         # heat and momentum fluxes
      method: 0                    # method to calculate fluxes from meteorology [0=use prescribed fluxes, 1=Kondo (1975), 2=Fairall et al. (1996); default=0]
      heat:                        # prescribed total heat flux (sensible, latent and net back-radiation)
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [W/m^2; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      tx:                          # prescribed momentum flux in West-East direction
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [Pa; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      ty:                          # prescribed momentum flux in South-North direction
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [Pa; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
   meteo:
      u10:                         # wind speed in West-East direction @ 10 m
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      v10:                         # wind speed in South-North direction @ 10 m
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      airp:                        # air pressure
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [Pa; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      airt:                        # air temperature @ 2 m
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [Celsius or K; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      hum:                         # humidity @ 2 m
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
         type: 1                   # humidity metric [1=relative humidity (%), 2=wet-bulb temperature, 3=dew point temperature, 4=specific humidity (kg/kg); default=1]
      cloud:                       # cloud cover
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [fraction; min=0.0; max=1.0; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      swr:                         # shortwave radiation
         method: 0                 # method [0=constant, 2=from file, 3=from time, location and cloud cover; default=0]
         constant_value: 0.0       # value to use throughout the simulation [W/m^2; min=0.0; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      precip:                      # precipitation
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
         flux_impact: false        # include effect on fluxes of sensible heat and momentum [default=false]
      calc_evaporation: false      # calculate evaporation from meteorological conditions [default=false]
   longwave_radiation:             # net longwave radiation
      method: 1                    # method [0=from file, 1=Clark, 2=Hastenrath, 3=Bignami, 4=Berliand, 5=Josey-1, 6=Josey-2; default=1]
      file:                        # path to file with time series [default=]
      column: 1                    # index of column to read from [default=1]
   albedo:
      method: 1                    # method to compute albedo [0=constant, 1=Payne (1972), 2=Cogley (1979); default=1]
      constant_value: 0.0          # constant value to use throughout the simulation [fraction; min=0.0; max=1.0; default=0.0]
   roughness:
      charnock: false              # use Charnock (1955) roughness adaptation [default=false]
      charnock_val: 1400.0         # empirical constant for roughness adaptation [dimensionless; min=0.0; default=1400.0]
      z0s_min: 0.02                # hydrodynamic roughness (minimum value if Charnock adaptation is used) [m; min=0.0; default=0.02]
bottom:
   h0b: 0.05                       # physical bottom roughness [m; min=0.0; default=0.05]
light_extinction:
   method: 1                       # water type [1=Jerlov type I, 2=Jerlov type 1 (upper 50 m), 3=Jerlov type IA, 4=Jerlov type IB, 5=Jerlov type II, 6=Jerlov type III, 7=custom; default=1]
   A:                              # non-visible fraction of shortwave radiation
      method: 0                    # method [0=constant, 2=from file; default=0]
      constant_value: 0.7          # value to use throughout the simulation [fraction; min=0.0; max=1.0; default=0.7]
      file:                        # path to file with time series [default=]
      column: 1                    # index of column to read from [default=1]
   g1:                             # e-folding depth of non-visible shortwave radiation
      method: 0                    # method [0=constant, 2=from file; default=0]
      constant_value: 0.4          # value to use throughout the simulation [m; min=0.0; default=0.4]
      file:                        # path to file with time series [default=]
      column: 1                    # index of column to read from [default=1]
   g2:                             # e-folding depth of visible shortwave radiation
      method: 0                    # method [0=constant, 2=from file; default=0]
      constant_value: 8.0          # value to use throughout the simulation [m; min=0.0; default=8.0]
      file:                        # path to file with time series [default=]
      column: 1                    # index of column to read from [default=1]
turbulence:
   turb_method: 3                  # turbulence closure [0=convective adjustment, 2=first-order, 3=second-order, 100=cvmix; default=3]
   tke_method: 2                   # turbulent kinetic energy equation [1=algebraic length scale equation, 2=differential equation for tke (k-epsilon style), 3=differential equation for q^2/2 (Mellor-Yamada style); default=2]
   len_scale_method: 8             # dissipative length scale [1=parabolic, 2=triangular, 3=Xing and Davies (1995), 4=Robert and Ouellet (1987), 5=Blackadar (two boundaries) (1962), 6=Bougeault and Andre (1986), 7=Eifler and Schrimpf (ISPRAMIX) (1992), 8=dynamic dissipation rate equation, 9=dynamic Mellor-Yamada q^2 l-equation, 10=generic length scale (GLS); default=8]
   stab_method: 1                  # stability functions [1=constant, 2=Munk and Anderson (1954), 3=Schumann and Gerz (1995), 4=Eifler and Schrimpf (1992); default=1]
   turb_param:
      cm0_fix: 5.47700000E-01      # value of cm0 [dimensionless; min=0.0; default=5.47700000E-01]
      Prandtl0_fix: 0.74           # turbulent Prandtl-number [dimensionless; min=0.0; default=0.74]
      cw: 100.0                    # constant of the wave-breaking model [dimensionless; min=0.0; default=100.0]
      compute_kappa: false         # compute von Karman constant from model parameters [default=false]
      kappa: 0.4                   # von Karman constant [dimensionless; min=0.0; default=0.4]
      compute_c3: true             # compute c3 (E3 for Mellor-Yamada) from steady-state Richardson number [default=true]
      Ri_st: 0.25                  # desired steady-state Richardson number [dimensionless; min=0.0; default=0.25]
      length_lim: true             # apply Galperin et al. (1988) length scale limitation [default=true]
      galp: 0.27                   # coefficient for length scale limitation [dimensionless; min=0.0; default=0.27]
      const_num: 5.00000000E-04    # constant eddy diffusivity [m^2/s; min=0.0; default=5.00000000E-04]
      const_nuh: 5.00000000E-04    # constant heat diffusivity [m^2/s; min=0.0; default=5.00000000E-04]
      k_min: 1.00000000E-10        # minimum turbulent kinetic energy [m^2/s^2; min=0.0; default=1.00000000E-10]
      eps_min: 1.00000000E-12      # minimum dissipation rate [m^2/s^3; min=0.0; default=1.00000000E-12]
      kb_min: 1.00000000E-10       # minimum buoyancy variance [m^2/s^4; min=0.0; default=1.00000000E-10]
      epsb_min: 1.00000000E-14     # minimum buoyancy variance destruction rate [m^2/s^5; min=0.0; default=1.00000000E-14]
mimic_3d:                          # effects of horizontal gradients
   ext_pressure:                   # external pressure
      mode: 0                      # formulation [0=horizontal gradient in surface elevation, 1=horizontal velocities at given height above bed, 2=vertically averaged horizontal velocities; default=0]
      dpdx:                        # pressure in West-East direction
         method: 0                 # method [0=constant, 1=from tidal constituents, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
         AmpM: 0.0                 # amplitude of 1st harmonic [dimensionless; default=0.0]
         PhaseM: 0.0               # phase of 1st harmonic [s; default=0.0]
         AmpS: 0.0                 # amplitude of 2nd harmonic [dimensionless; default=0.0]
         PhaseS: 0.0               # phase of 2nd harmonic [s; default=0.0]
      dpdy:                        # pressure in South-North direction
         method: 0                 # method [0=constant, 1=from tidal constituents, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
         AmpM: 0.0                 # amplitude of 1st harmonic [dimensionless; default=0.0]
         PhaseM: 0.0               # phase of 1st harmonic [s; default=0.0]
         AmpS: 0.0                 # amplitude of 2nd harmonic [dimensionless; default=0.0]
         PhaseS: 0.0               # phase of 2nd harmonic [s; default=0.0]
      h:                           # height above bed
         method: 0                 # method [0=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m; min=0.0; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      PeriodM: 44714.0             # period of 1st tidal harmonic (eg. M2-tide) [s; default=44714.0]
      PeriodS: 43200.0             # period of 2nd tidal harmonic (eg. S2-tide) [s; default=43200.0]
   int_press:                      # internal pressure
      dtdx:                        # temperature gradient in West-East direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [Celsius/m; default=0.0]
         file:                     # path to file with series of profiles [default=]
         column: 1                 # index of column to read from [default=1]
      dtdy:                        # temperature gradient in South-North direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [Celsius/m; default=0.0]
         file:                     # path to file with series of profiles [default=]
         column: 1                 # index of column to read from [default=1]
      dsdx:                        # salinity gradient in West-East direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [psu/m; default=0.0]
         file:                     # path to file with series of profiles [default=]
         column: 1                 # index of column to read from [default=1]
      dsdy:                        # salinity gradient in South-North direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [psu/m; default=0.0]
         file:                     # path to file with series of profiles [default=]
         column: 1                 # index of column to read from [default=1]
      t_adv: false                 # horizontally advect temperature [default=false]
      s_adv: false                 # horizontally advect salinity [default=false]
   zeta:                           # surface elevation
      method: 0                    # method [0=constant, 1=from tidal constituents, 2=from file; default=0]
      constant_value: 0.0          # value to use throughout the simulation [m; default=0.0]
      file:                        # path to file with time series [default=]
      column: 1                    # index of column to read from [default=1]
      period_1: 44714.0            # period of 1st harmonic (eg. M2-tide) [s; default=44714.0]
      amp_1: 0.0                   # amplitude of 1st harmonic [m; default=0.0]
      phase_1: 0.0                 # phase of 1st harmonic [s; default=0.0]
      period_2: 43200.0            # period of 2nd harmonic (eg. S2-tide) [s; default=43200.0]
      amp_2: 0.0                   # amplitude of 2nd harmonic [m; default=0.0]
      phase_2: 0.0                 # phase of 2nd harmonic [s; default=0.0]
   w:                              # vertical velocity
      max:                         # maximum velocity
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      height:                      # height of maximum velocity
         method: 1                 # method [1=constant, 2=from file; default=1]
         constant_value: 0.0       # value to use throughout the simulation [m; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      adv_discr: 6                 # vertical advection scheme [1=first-order upstream, 3=third-order upstream-biased polynomial, 4=third-order TVD with Superbee limiter, 5=third-order TVD with MUSCL limiter, 6=third-order TVD with ULTIMATE QUICKEST limiter; default=6]
velocities:                        # observed/prescribed horizontal velocities
   u:                              # velocity in West-East direction
      method: 0                    # method [0=off, 2=from file; default=0]
      file:                        # path to file with series of profiles [default=]
      column: 1                    # index of column to read from [default=1]
   v:                              # velocity in South-North direction
      method: 0                    # method [0=off, 2=from file; default=0]
      file:                        # path to file with series of profiles [default=]
      column: 1                    # index of column to read from [default=1]
   relax:                          # relax model velocities towards observed/prescribed value
      tau: 1.00000000E+15          # time scale [s; min=0.0; default=1.00000000E+15]
      ramp: 1.00000000E+15         # duration of initial relaxation period [s; min=0.0; default=1.00000000E+15]
stokes_drift:                      # observed/prescribed Stokes drift
   us:                             # Stokes drift in West-East direction
      method: 0                    # method [0=off, 2=from file, 3=exponential profile, 4=empirical theory-wave of Li et al., 2017; default=0]
      file:                        # path to file with series of profiles [default=]
      column: 1                    # index of column to read from [default=1]
   vs:                             # Stokes drift in South-North direction
      method: 0                    # method [0=off, 2=from file, 3=exponential profile, 4=empirical theory-wave of Li et al., 2017; default=0]
      file:                        # path to file with series of profiles [default=]
      column: 1                    # index of column to read from [default=1]
   dusdz:                          # Stokes drift shear in West-East direction
      method: 0                    # method [0=off, 2=from file, 3=compute from us; default=0]
      file:                        # path to file with series of profiles [default=]
      column: 1                    # index of column to read from [default=1]
   dvsdz:                          # Stokes drift shear in South-North direction
      method: 0                    # method [0=off, 2=from file, 3=compute from vs; default=0]
      file:                        # path to file with series of profiles [default=]
      column: 1                    # index of column to read from [default=1]
   exponential:                    # exponential Stokes drift profile defined by surface value and decay depth
      us0:                         # Surface Stokes drift in West-East direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      vs0:                         # Surface Stokes drift in South-North direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      ds:                          # Stokes drift decay depth
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 5.0       # value to use throughout the simulation [m; min=0.0; default=5.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
   empirical:                      # approximate Stokes drift from empirical wave spectrum following Li et al., 2017
      uwnd:                        # Surface wind for Stokes drift in West-East direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
      vwnd:                        # Surface wind for Stokes drift in South-North direction
         method: 0                 # method [0=off, 1=constant, 2=from file; default=0]
         constant_value: 0.0       # value to use throughout the simulation [m/s; min=0.0; default=0.0]
         file:                     # path to file with time series [default=]
         column: 1                 # index of column to read from [default=1]
eq_state:                          # equation of state
   mode: 2                         # formula [1=UNESCO, 2=Jackett et al. (2005); default=2]
   method: 1                       # implementation [1=full with in-situ temperature/density, 2=full with potential temperature/density, 3=linearized at T0,S0,p0, 4=linearized at T0,S0,p0,dtr0,dsr0; default=1]
   T0: 10.0                        # reference temperature [Celsius; min=-2.0; default=10.0]
   S0: 35.0                        # reference salinity [psu; min=0.0; default=35.0]
   p0: 0.0                         # reference pressure [Pa; default=0.0]
   dtr0: -0.17                     # thermal expansion coefficient [kg/m^3/K; default=-0.17]
   dsr0: 0.78                      # saline expansion coefficient [kg/m^3/psu; default=0.78]
restart:
   load: false                     # initialize simulation with state stored in restart.nc [default=false]
output:
```

</p>
</details>
