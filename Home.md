This wiki offers examples of how aquatic biogeochemical models can be linked to hydrodynamic models via [FABM](https://github.com/fabm-model/fabm), the Framework for Aquatic Biogeochemical Models ([Bruggeman & Bolding, 2014](References)). The NOAA-GLERL [FABM-demo repository ](https://github.com/NOAA-GLERL/FABM-demo) houses sample configuration and data files, while this wiki (which is a repository unto itself) will provide instructions and demonstrations of various FABM applications.

Several simple scenarios are presented. The guidance provided may be coarse and/or sparse. Links to documentation with greater detail will be provided whenever possible. It is expected that users have some experience working in a [*nix command line environment](Shell and Operating System).

The instructions related to file and directory organization are only suggestions. Please feel free to name and arrange files and directories any way that you like.

[FABM](https://github.com/fabm-model/fabm) coordinates interactions between a hydrodynamic host model and aquatic biogeochemical model(s). Broadly ...

In general, the hydrodynamic host model, the biogeochemical model, and FABM are compiled together.

The hydrodynamic host is set up and used as it would be if it were run independent of FABM and biogeochemical models, but with addition of configuration settings that incorporate the desired biogeochemical model. Often, the host hydrodynamic models use fortran namelist files like this [[run.nml|Model Inputs: 0D GOTM NPZD#runnml]] file, and/or yaml configuration files like [[gotm_crosswalk.yaml|GOTM configuration: cross walk to gotm.yaml from input.yaml, output.yaml, run.nml#gotm_crosswalk.yaml]].

Biogeochemical models are set up via [YAML configuration files](https://github.com/fabm-model/fabm/wiki/Setting-up-a-simulation#fabmyaml) to specify input parameters, initialization, and couplings. This is an example yaml configuration for a simple [[NPZD 0-D aquarium|Model Inputs: 0D GOTM NPZD#fabm-gotm-npzdyaml]] scenario.

Finally, this guide is written for users of the GLERL HPC (rh***2) circa Dec 2020, but *may* be useful for compiling and running FABM and related models on other systems.

