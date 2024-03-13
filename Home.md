# How I installed, compiled, and ran GOTM-FABM-NFLEXPD



* Open Terminal (the app) and create a new conda environment

`conda create --name fabm`

* Install the essential packages

`conda install -c conda-forge cmake fortran-compiler netcdf-fortran`

* Prepare the compilation

`cmake ~/gotm -DFABM_BASE=~/gotm/extern/fabm -DFABM_INSTITUTES="nflexpd" -DFABM_NFLEXPD_BASE=~/fabm-nflexpd`

* Do the compilation

`make install`

* Move to a test case (ows_papa in this example)

`cd gotm-cases/ows_papa`

* Make a copy of a yaml file for NFLEXPD and name it fabm.yaml

`cp ~/fabm-nflexpd/testcases/fabm-nflexpd_cQ_IOQfixed_IOQ_DOQ_DOQfixed.yaml fabm.yaml`

Use Vi (or any other text editor) to switch on fabm

`vi gotm.yaml`

and

```
fabm:                                   # Framework for Aquatic Biogeochemical Models
   use: true                           # enable FABM [default=false]
```

* Run a simulation

`~/build/gotm`