hydrodynamic model: GOTM [model](https://gotm.net/portfolio/) and [GOTM code](https://github.com/gotm-model/code)  
biogeochemical models: NPZD [code](https://github.com/fabm-model/fabm/blob/master/src/models/gotm/npzd.F90) and PML Carbonate [code](https://github.com/fabm-model/fabm/blob/master/src/models/pml/carbonate/carbonate.F90)

This scenario is an extension of the [[fabm0d: GOTM with NPZD]]. Here, the PML Carbonate model is coupled with the NPZD model. There is no need to re-build the `fabm0d` binary executable as it will be reused from the GOTM-NPZD demonstration.

* [[Model Inputs and Test Run: GOTM NPZD CO3]]  
* [[Key Functions: GOTM NPZD CO3]]  
* [[Outputs: GOTM NPZD CO3]]  