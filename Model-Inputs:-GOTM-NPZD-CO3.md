required files: `<fabm-model-config>.yaml`, `run.nml`, `input.yaml`, `output.yaml`, `env_nns_annual.dat`, `wind.dat`




input.yaml
used to prescribe variable inputs for biogeochemical models (depth-dependent or -independent)

https://github.com/fabm-model/fabm/wiki/GOTM#setting-up-a-simulation-with-fabm-support

```console
WARNING! input.yaml: Variable "temp" is not present in any biogeochemical model.
        Reading temp from:
            env_nns_annual.dat
```