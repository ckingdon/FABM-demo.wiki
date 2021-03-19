[FABM](https://github.com/fabm-model/fabm) coordinates interactions between a hydrodynamic host model and aquatic biogeochemical model(s). Broadly ...

In general, the hydrodynamic host model, the biogeochemical model, and FABM are compiled together.

The hydrodynamic host is set up and used as it would be if it were run independent of FABM and biogeochemical models, but with addition of configuration settings that incorporate the desired biogeochemical model. Often, the host hydrodynamic models use fortran namelist files like this [[run.nml|Model Inputs: 0D GOTM NPZD#runnml]] file, and/or yaml configuration files like [[gotm_crosswalk.yaml|GOTM configuration: cross walk to gotm.yaml from input.yaml, output.yaml, run.nml#gotm_crosswalk.yaml]].

Biogeochemical models are set up via [YAML configuration files](https://github.com/fabm-model/fabm/wiki/Setting-up-a-simulation#fabmyaml) to specify input parameters, initialization, and couplings. This is an example yaml configuration for a simple [[NPZD 0-D aquarium|Model Inputs: 0D GOTM NPZD#fabm-gotm-npzdyaml]] scenario.


