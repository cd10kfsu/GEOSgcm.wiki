## Overview of GEOSgcm installation
GEOSgcm requires installation of three packages:
- GEOS EMSA-baselibs (https://github.com/GEOS-ESM/ESMA-Baselibs)
- mepo (https://github.com/GEOS-ESM/mepo)
- GEOSgcm (https://github.com/GEOS-ESM/GEOSgcm)

This installation guide is based on the successful installation on a local PC with the following configurations:
- System info: 
    - Ubuntu 20.04 LTS (Linux_x86) + gnu version 11.2.0 (gcc, gfortran, g++) + openmpi 4.1.2
- GEOS package info:
    - EMSA-baselibs **v6.2.14** [[3b3c1e4](https://github.com/GEOS-ESM/ESMA-Baselibs/commit/3b3c1e4eca59d0779f1f046968c9517596653e10)]
    - mepo [[1310b69](https://github.com/GEOS-ESM/mepo/commit/1310b69701b7dc3217b5bf8c46f1d187ef323f73)]
    - GEOSgcm tag: **v10.22.3** [[8e8c40c](https://github.com/GEOS-ESM/GEOSgcm/commit/8e8c40c97329c7eff8f5d836419d24adc52ab7fd)]


## Install GEOS EMSA-baselibs

### Code structure of EMSA-baselibs
EMSA-baselibs includes low-level libs (e.g., NetCDF, jpeg) used by GEOSgcm. The overall install flow is controlled by the file `GNUMakefile`.

Though we document the installation steps for ESMA-baselibs v6.2.14 here, this guide also works for v7.1.0 and v7.2.0.

The installation steps can be further simplified later by creating a customed version of `ESMA-baselibs` with `expat` included.

### Download ESMA-baselibs
1. Obtain ESMA Baselibs **v6.2.14** from https://github.com/GEOS-ESM/ESMA-Baselibs
```
git clone --recurse-submodules -b v6.2.14 https://github.com/GEOS-ESM/ESMA-Baselibs.git
```
, which will create a directory `ESMA-Baselibs`.

2. Enter the directory `ESMA-Baselibs`, and download libraries not held on github
```
cd ESMA-Baselibs
make download
```

### Install external libraries required by ESMA-baselibs
Among the libraries included in `ESMA-libs`, 
- `udunits2` depends on the external library `expat`, 
- `cdo` requires `udunits2` & `expat`
- `texinfo` is required by one library.
So we will first install `expat` and `texinfo`.

#### Install expat 
1. Download `expat`
```
<assume you are now inside esma-libs>
cd ..
git clone https://github.com/libexpat/libexpat.git
```
which creates a directory called `libexpat`.

2. Install `expat`
```
cd libexpat/expat
export CC=gcc
export CXX=g++
./buildconf.sh
./configure --prefix=<path_to_directory_libexpat>
make 
make install
``` 

#### Install texinfo
We utilize the `apt` utility by Ubuntu system,
```
apt-get install texinfo
```
or you can choose to build `texinfo` by yourself from source codes. 


### compile ESMA-baselibs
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
2. activate these env variables by running
```
source setenv_esma.sh
```
3. check installation status of all libraries
```
make verify ESMF_COMM=<mpistack>
```
where `<mpistack>` (see `esmf/INSTALL` for more details) can be
- mpt 
- openmpi
- mpich3
- mvapich2
- intelmpi
In our example, our MPI implementation is `openmpi`, so we will use `make verify ESMF_COMM=openmpi`. This gives you
```
MKFILE_PATH = /home/cda/Documents/work/model-test/ESMA-Baselibs/GNUmakefile
MKFILE_DIR = /home/cda/Documents/work/model-test/ESMA-Baselibs/
MKFILE_DIRNAME = ESMA-Baselibs
SUBDIRS = antlr2 gsl jpeg zlib szlib curl hdf4 hdf5 netcdf netcdf-fortran netcdf-cxx4 udunits2 nco cdo nccmp esmf xgboost gFTL gFTL-shared fArgParse pFUnit yaFyaml pFlogger FLAP hdfeos hdfeos5 SDPToolkit
BUILD_DAP = --disable-dap
GFORTRAN_VERSION_GTE_10 = 1
MACOS_VERSION =
MMACOS_MIN =
ALLOW_ARGUMENT_MISMATCH = -fallow-argument-mismatch
CC_IS_CLANG = FALSE
NO_IMPLICIT_FUNCTION_ERROR =
NAG_FCFLAGS =
FC_FROM_ENV = TRUE
CC_FROM_ENV = TRUE
CXX_FROM_ENV = TRUE
FC = gfortran
CC = gcc
CXX = g++
MPIFC = mpifort
MPICC = mpicc
MPICXX = mpic++
NC_FC = mpifort
NC_CC = mpicc
NC_CXX = mpic++
ES_FC = gfortran
ES_CC = gcc
ES_CXX = g++
FORTRAN_VERSION = --version
ESMF_COMM = openmpi
ESMF_COMPILER = gfortran
-------+---------+---------+--------------
Config | Install |  Check  |   Package
-------+---------+---------+--------------
  --   |   --    |   --    | antlr2
  --   |   --    |   --    | gsl
  --   |   --    |   --    | jpeg
  --   |   --    |   --    | zlib
  --   |   --    |   --    | szlib
  --   |   --    |   --    | curl
  --   |   --    |   --    | hdf4
  --   |   --    |   --    | hdf5
  --   |   --    |   --    | netcdf
  --   |   --    |   --    | netcdf-fortran
  --   |   --    |   --    | netcdf-cxx4
  --   |   --    |   --    | udunits2
  --   |   --    |   --    | nco
  --   |   --    |   --    | cdo
  --   |   --    |   --    | nccmp
  --   |   --    |   --    | esmf
  --   |   --    |   --    | xgboost
  --   |   --    |   --    | gFTL
  --   |   --    |   --    | gFTL-shared
  --   |   --    |   --    | fArgParse
  --   |   --    |   --    | pFUnit
  --   |   --    |   --    | yaFyaml
  --   |   --    |   --    | pFlogger
  --   |   --    |   --    | FLAP
  --   |   --    |   --    | hdfeos
  --   |   --    |   --    | hdfeos5
  --   |   --    |   --    | SDPToolkit
-------+---------+---------+--------------
```

4. Add the following section to `GNUmakefile` above the line `jpeg.install: `
```
udunits2.install: udunits2.config
        @echo "Installing udunits2"
        @mkdir -p $(prefix)/bin $(prefix)/lib $(prefix)/include/udunits2
        @(cd udunits2; \
          export PATH="$(prefix)/bin:$(PATH)" ;\
          $(MAKE) all ;\
          $(MAKE) -e install)
        touch $@
```
5. For the section at `udunits2.config` of `GNUmakefile`, add `-lexpat` between `$(LIB_CURL)` and `-ldl -lm`
6. Then compile the first lib by running
```
make antlr2.install ESMF_COMM=openmpi
```
After it finishes and assuming now that you are inside the directory `ESMA-baselibs`, you will see under `../` a directory called 
`<ARCH>/<COMPILER>/<SYSTEM>`. For example, mine is `x86_64-pc-linux-gnu/gfortran/Linux`. This is the place where libraries of `ESMA-baselibs` is being installed.

7. Copy libraries and includes of `lexpat` to the installation directory of `ESMA-baselibs`
```
<assuming you are on the top directory of libexpat>
cp libexpat/lib/libexpat.* <ARCH>/<COMPILER>/<SYSTEM>/lib/.
cp libexpat/include/expat* <ARCH>/<COMPILER>/<SYSTEM>/include/.
```
8. Install other packages by running
```
make install ESMF_COMM=openmpi
```
After a while, you will encounter the error stopping the compiling process. 

If running `make verify ESMF_COMM=openmpi`, then you will see the following infos:
```
-------+---------+---------+--------------
Config | Install |  Check  |   Package
-------+---------+---------+--------------
  ok   |   ok    |   --    | antlr2
  ok   |   ok    |   --    | gsl
  ok   |   ok    |   --    | jpeg
  ok   |   ok    |   --    | zlib
  ok   |   ok    |   --    | szlib
  ok   |   ok    |   --    | curl
  ok   |   --    |   --    | hdf4
  ok   |   ok    |   --    | hdf5
  ok   |   ok    |   --    | netcdf
  ok   |   ok    |   --    | netcdf-fortran
  ok   |   ok    |   --    | netcdf-cxx4
  --   |   --    |   --    | udunits2
  ok   |   ok    |   --    | nco
  --   |   --    |   --    | cdo
  --   |   --    |   --    | nccmp
  ok   |   ok    |   --    | esmf
  ok   |   ok    |   --    | xgboost
  ok   |   ok    |   --    | gFTL
  ok   |   ok    |   --    | gFTL-shared
  ok   |   ok    |   --    | fArgParse
  ok   |   ok    |   --    | pFUnit
  ok   |   ok    |   --    | yaFyaml
  ok   |   ok    |   --    | pFlogger
  ok   |   ok    |   --    | FLAP
  --   |   --    |   --    | hdfeos
  --   |   --    |   --    | hdfeos5
  --   |   --    |   --    | SDPToolkit
-------+---------+---------+--------------
```
9. Install `udunits2` by running
```
make udunits2.install ESMF_COMM=openmpi
``` 
Running `make verify ESMF=openmpi` should gives you an updated status of `udunits2`
```
  ok   |   ok    |   --    | udunits2
```
10. Solve HDF4 compiling issue
```
cp ../x86_64-pc-linux-gnu/gfortran/Linux/lib/libmfhdf.* hdf4/mfhdf/libsrc/.libs/.
make hdf4.install ESMF_COMM=openmpi
```
Running `make verify ESMF=openmpi` should gives you an updated status of `hdf4`
```
  ok   |   ok    |   --    | hdf4
```
11. Finish compiling the remaining libraries by running
```
make install ESMF_COMM=openmpi
```
12. Check if all libraries are compiled successfully
```
make verify ESMF_COMM=openmpi
```
which should gives 
```
-------+---------+---------+--------------
Config | Install |  Check  |   Package
-------+---------+---------+--------------
  ok   |   ok    |   --    | antlr2
  ok   |   ok    |   --    | gsl
  ok   |   ok    |   --    | jpeg
  ok   |   ok    |   --    | zlib
  ok   |   ok    |   --    | szlib
  ok   |   ok    |   --    | curl
  ok   |   ok    |   --    | hdf4
  ok   |   ok    |   --    | hdf5
  ok   |   ok    |   --    | netcdf
  ok   |   ok    |   --    | netcdf-fortran
  ok   |   ok    |   --    | netcdf-cxx4
  ok   |   ok    |   --    | udunits2
  ok   |   ok    |   --    | nco
  ok   |   ok    |   --    | cdo
  ok   |   ok    |   --    | nccmp
  ok   |   ok    |   --    | esmf
  ok   |   ok    |   --    | xgboost
  ok   |   ok    |   --    | gFTL
  ok   |   ok    |   --    | gFTL-shared
  ok   |   ok    |   --    | fArgParse
  ok   |   ok    |   --    | pFUnit
  ok   |   ok    |   --    | yaFyaml
  ok   |   ok    |   --    | pFlogger
  ok   |   ok    |   --    | FLAP
  ok   |   ok    |   --    | hdfeos
  ok   |   ok    |   --    | hdfeos5
  ok   |   ok    |   --    | SDPToolkit
-------+---------+---------+--------------
```


## Install mepo
1. get `mepo`
```
git clone https://github.com/GEOS-ESM/mepo.git
```
2. add `mepo` into `PATH`
```
export PATH=/home/cda/Documents/work/model-test/mepo:$PATH
```


## Install GEOSgcm

### Install external libraries required by GEOSgcm
`MPL` inside `GEOSgcm` reqires `lapack` and `blas` libs. We utilize the Ubuntu system, using `apt-get` to install the `MKL` libs which include implementation of `lapack` and `blas`.
```
apt-get install lib-mkl
```

### Compile GEOSgcm
1. download GEOSgcm **v10.22.3**
```
git clone -b v10.22.3 https://github.com/GEOS-ESM/GEOSgcm.git
```
which creates a directory called `GEOSgcm`.

2. Get source codes of `GEOGgcm` from different repos
```
cd GEOSgcm
mepo clone
```
3. Create `setenv_geos_gcm.sh` under `GEOSgcm` and modify it based on your configuration, which is 
```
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

export BASEDIR=/home/cda/Documents/work/model/v6.2.14/x86_64-pc-linux-gnu/gfortran

printenv BASEDIR

export LD_LIBRARY_PATH=${BASEDIR}/Linux/lib
export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH

printenv LD_LIBRARY_PATH

echo "export BASEDIR=$BASEDIR" > .g5_modules.sh
echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH" >> .g5_modules.sh
echo "export LD_LIBRARY64_PATH=$LD_LIBRARY_PATH" >> .g5_modules.sh
```
Activate the env variables by running
```
source setenv_geos_gcm.sh
```
4. Create Makefiles using CMake in the new directory `build`
```
<assuming you are in the directory of GEOSgcm>
mkdir build
cmake .. -DBASEDIR=$BASEDIR/Linux  -DCMAKE_Fortran_COMPILER=mpif90 -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpic++ -DCMAKE_INSTALL_PREFIX=../install
```
5. Start building
```
make -j4 install
```
You can change 4 to a larger number to accelerate the compiling process (at most around 8-12 for maximum efficiency).
