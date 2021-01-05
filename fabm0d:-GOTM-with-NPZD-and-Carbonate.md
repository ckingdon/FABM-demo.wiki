
**hydrodynamic model**: GOTM [model](https://gotm.net/portfolio/) and [code](https://github.com/gotm-model/code)  
**biogeochemical models**: NPZD [code](https://github.com/fabm-model/fabm/blob/master/src/models/gotm/npzd.F90) and  Carbonate Chemistry [code](https://github.com/fabm-model/fabm/blob/master/src/models/pml/carbonate/carbonate.F90)
#

This is an extension of the [[fabm0d: GOTM with NPZD]] demonstration.

In this scenario the PML Carbonate Chemistry model ([[Blackford & Burkill 2002, Blackford & Gilbert 2007, Artioli et al 2012|References]]) is coupled with the NPZD model ([[Fennel & Neumann 1996, Burchard et al. 2005\|References]]). There is no need to re-build the `fabm0d` binary executable as it will be reused from the GOTM-NPZD demonstration.

***Note***: the carbonate model demonstrated here is included with FABM as an example. An updated version of this model is included as a sub-module of [ERSEM](https://www.pml.ac.uk/Modelling_at_PML/Models/ERSEM) ([[Butenschon et al 2016|References]]).

* [[Model Inputs: GOTM NPZD CO3]]  
* [[Key Functions and Coupling: GOTM NPZD CO3]]  
* [[Outputs: GOTM NPZD CO3]]  
#

  
  
  
  
  
| | | | |
|-|-|-|-|
| hydrodynamic | GOTM | [model](https://gotm.net/portfolio/) | [code](https://github.com/gotm-model/code) |
| biogeochemical | NPZD |[[Fennel & Neumann 1996, Burchard et al. 2005\|References]] | [code](https://github.com/fabm-model/fabm/blob/master/src/models/gotm/npzd.F90) |
| biogeochemical | Plymouth Marine Laboratory's Carbonate | | [code](https://github.com/fabm-model/fabm/blob/master/src/models/pml/carbonate/carbonate.F90) |
