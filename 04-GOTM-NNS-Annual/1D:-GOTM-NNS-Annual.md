**hydrodynamic model**: [GOTM homepage](https://gotm.net/portfolio/) | [GOTM code](https://github.com/gotm-model/code)  
**biogeochemical models**:  none   
**FABM-demo files**: [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-nnsa)  

The [Northern North Sea Annual](https://gotm.net/cases/northern_ns_annual/) example is one of GOTM's realistic [ocean test cases](https://gotm.net/portfolio/ocean/). GOTM provided the configuration files used here in their [github repo](https://github.com/gotm-model/cases/tree/master/nns_annual).
    
- [[Compiling the gotm Binary]]
- [[Model Inputs: 1D GOTM NNSA]]
- [[Outputs: 1D GOTM NNSA]]

Relevant files for this scenario can be found in [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa). The goal is to run a non-biogeochemical-linked GOTM simulation that is more complex than the simplest [[1D: GOTM Couette flow]] case. After this, the [[1D: GOTM with NPZD]] scenario adds the FABM NPZD biogeochemical model example.
#

Note that the files provided by GOTM in their test cases repository seem to be an accumulation of files used in past and current versions of GOTM. That is, ***some*** files are outdated, redundant, unnecessary, and/or refer to past configuration formats (i.e. .nml files). Ideally, only the necessary files for the configurations used in these demonstration scenarios will be preserved in the associated [NOAA-GLERL FABM-demo repo](https://github.com/NOAA-GLERL/FABM-demo).
