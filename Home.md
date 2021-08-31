***This is a snapshot of some work I did at University of Michigan CIGLR while working with folks from NOAA-GLERL. Some links may be broken, and the work was not completed before I left. Please do not rely on this as a guide for using FABM/GOTM/ERSEM/etc. I've placed this here for my own reference.***

---

This wiki offers examples of how aquatic biogeochemical models can be linked to hydrodynamic models via [FABM](https://github.com/fabm-model/fabm), the Framework for Aquatic Biogeochemical Models ([Bruggeman & Bolding, 2014](References)). The NOAA-GLERL [FABM-demo repository ](https://github.com/ckingdon/FABM-demo) houses sample configuration and data files, while this wiki (which is a repository unto itself) provides coarse instructions and demonstrations of various FABM applications.

Several simple scenarios are presented and guidance will be sparse. Links to documentation with greater detail will be provided whenever possible. It is expected that users have some experience working in a [unix/linux command line environment](Shell and Operating System).

[FABM](https://github.com/fabm-model/fabm) coordinates interactions between a hydrodynamic host model and aquatic biogeochemical model(s).

In general, the hydrodynamic host model, the biogeochemical model, and FABM are compiled together.

The hydrodynamic host is set up and used as it would be if it were run independent of FABM and biogeochemical models, but with addition of configuration settings that incorporate the desired biogeochemical model. Often, the host hydrodynamic models use fortran namelist files like this [[run.nml|Model Inputs: 0D GOTM NPZD#runnml]] file, and/or yaml configuration files like [[gotm_crosswalk.yaml|GOTM configuration: cross walk to gotm.yaml from input.yaml, output.yaml, run.nml#gotm_crosswalk.yaml]].

Biogeochemical models are set up via [YAML configuration files](https://github.com/fabm-model/fabm/wiki/Setting-up-a-simulation#fabmyaml) to specify input parameters, initialization, and couplings. This is an example yaml configuration for a simple [[NPZD 0-D aquarium|Model Inputs: 0D GOTM NPZD#fabm-gotm-npzdyaml]] scenario.

The file and directory organization are only suggestions. Please feel free to name and arrange files and directories any way that you like.

Finally, this demonstration was carried out on the GLERL HPC (rh***2) circa Dec 2020, but may be useful for compiling and running FABM and related models on other systems.

