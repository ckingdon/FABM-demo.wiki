[FABM](https://github.com/fabm-model/fabm) coordinates interactions between a hydrodynamic host model and aquatic biogeochemical model(s). Broadly ...

FABM, the host model, and biogeochemical model are compiled together.

The hydrodynamic host is set up and used as it would be if it were run independent of FABM and biogeochemical models. Often, these models use fortran namelist files like [this](https://github.com/NOAA-GLERL/FABM-demo/blob/main/01-gotm-npzd/run.nml).

Biogeochemical models are set up via [YAML configuration files](https://github.com/fabm-model/fabm/wiki/Setting-up-a-simulation#fabmyaml) to specify input parameters, initialization, and couplings.

