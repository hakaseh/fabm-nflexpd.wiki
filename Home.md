# How I installed, compiled, and ran GOTM-FABM-NFLEXPD

## Install
Open Terminal (the app) and create a new conda environment

`conda create --name fabm`

Install the essential packages

`conda install -c conda-forge cmake fortran-compiler netcdf-fortran`

Grab the GOTM-FABM source code (and I named it **gotm**, as the name **code** is too generic)

`git clone https://github.com/gotm-model/code.git ~/gotm`

Move to the gotm directory

`cd ~/gotm`

FABM [recommends](https://github.com/fabm-model/fabm/wiki/GOTM) to use the [latest stable version](https://github.com/gotm-model/code/releases) of GOTM. So we follow this by switching to the latest stable branch. Find out which branches are available

`git fetch` and `git branch -r`

Switch to the latest stable branch identified (v6.0 as of March 13, 2024)

`git checkout v6.0`

Move back to the home directory

`cd ~`

Grab the GOTM test case source code (again, I give a different name, gotm-cases, as the original name, cases, is too generic)

`git clone https://github.com/gotm-model/cases.git ~/gotm-cases`

Again, switch to the branch corresponding to the latest stable branch of GOTM

`cd ~/gotm-cases` and `git fetch` and `git branch -r`

Switch to the latest branch (v6.0 in my old case)

`git checkout v6.0`

Move back to the home directory

`cd ~`

Grab the NFLEXPD source code

`git clone https://github.com/OnurKerimoglu/fabm-nflexpd.git` 

## Compile
First create a build directory where you build the model

`mkdir ~/build`

Prepare the compilation

`cmake ~/gotm -DFABM_BASE=~/gotm/extern/fabm -DFABM_INSTITUTES="nflexpd" -DFABM_NFLEXPD_BASE=~/fabm-nflexpd`

Do the compilation

`make install`

## Run
Move to a test case (ows_papa in this example)

`cd gotm-cases/ows_papa`

Make a copy of a yaml file for NFLEXPD and name it fabm.yaml

`cp ~/fabm-nflexpd/testcases/fabm-nflexpd_cQ_IOQfixed_IOQ_DOQ_DOQfixed.yaml fabm.yaml`

Use Vi (or any other text editor) to switch on fabm

`vi gotm.yaml`

and reply **false** by **true** in

```
fabm:                                   # Framework for Aquatic Biogeochemical Models
   use: false                           # enable FABM [default=false]
```

Run a simulation

`~/build/gotm`