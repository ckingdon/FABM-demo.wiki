**hydrodynamic model**: [GOTM homepage](https://gotm.net/portfolio/) | [GOTM code](https://github.com/gotm-model/code)  
**biogeochemical models**: [NPZD code](https://github.com/fabm-model/fabm/blob/master/src/models/gotm/npzd.F90) | [Carbonate Chemistry code](https://github.com/fabm-model/fabm/blob/master/src/models/pml/carbonate/carbonate.F90)  
**FABM-demo files**: [0d-gotm-npzd-co3](https://github.com/NOAA-GLERL/FABM-demo/blob/main/0d-gotm-npzd-co3)  

This is an extension of the [[0D: GOTM with NPZD]] demonstration. In this scenario the PML Carbonate Chemistry model ([[Blackford & Burkill 2002, Blackford & Gilbert 2007, Artioli et al 2012|References]]) is coupled with the NPZD model ([[Fennel & Neumann 1996, Burchard et al. 2005\|References]]). There is no need to re-build the `fabm0d` binary executable as it will be reused from the GOTM-NPZD demonstration.

* [[Model Inputs: 0D GOTM NPZD CO3]]  
* [[Key Functions and Coupling: 0D GOTM NPZD CO3]]  
* [[Outputs: 0D GOTM NPZD CO3]]  

Files for this demonstration can be found in the [0d-gotm-npzd-co3](https://github.com/NOAA-GLERL/FABM-demo/blob/main/0d-gotm-npzd-co3) directory, which is part of the the associated [FABM-demo](https://github.com/NOAA-GLERL/FABM-demo) repository.                                                                               

***Note***: The carbonate model demonstrated here is included with FABM as a legacy example. An updated version of this model is included as a sub-module of [ERSEM](https://www.pml.ac.uk/Modelling_at_PML/Models/ERSEM) ([[Butenschon et al 2016|References]]).
