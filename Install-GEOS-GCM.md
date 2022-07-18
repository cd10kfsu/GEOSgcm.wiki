### Install GEOS EMSA-baselibs
#### Code structure of EMSA-baselibs
EMSA-baselibs includes low-level libs (e.g., NetCDF, jpeg) that are used by GEOSgcm. We need to be installed before installing GEOSgcm.

After `git clone` the ESMA-baselibs, for each lib, it generates three blank files `.config`, `.install`, `.check` 



#### Verison tested
1. System info: 
    - Ubuntu 20.04 LTS (Linux_x86) + gnu version 11.2.0 (gcc, gfortran, g++) + openmpi 4.1.2
2. EMSA-baselibs tested: 
    - v6.2.14,
    - v7.1.0, 
    - v7.2.0.

#### Downloading steps
1. Obtain ESMA Baselibs **v6.2.14** from https://github.com/GEOS-ESM/ESMA-Baselibs
```
git clone --recurse-submodules -b v6.2.14 https://github.com/GEOS-ESM/ESMA-Baselibs.git
```
This will create a directory `ESMA-Baselibs`.
2. Enter `ESMA-Baselibs`, and download libraries not held on github
```
cd ESMA-Baselibs
make download
```



#### Compiling steps
1. set environment variables. Create file `setenv_esma.sh`, which is
```
#!/bin/bash

export CC=gcc
export CXX=g++
export F77=gfortran
export F90=gfortran
export FC=gfortran
export MPICC=mpicc
export MPICXX=mpic++
export MPIFC=mpif90
export ES_CC=gcc
export ES_CXX=g++
export ES_FC=gfortran

printenv CC CXX F77 F90 FC MPICC MPICXX MPIFC ES_CC ES_CXX ES_FC
```
Then in the current terminal page, type
```
source setenv_esma.sh
```
#### Checking steps

### Install GEOSgcm




### download MKL
1. required `MPL`
2. run command `apt-get install lib-mkl`

### LD_LIBRARY_PATH
