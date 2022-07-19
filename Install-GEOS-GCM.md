## Install GEOS EMSA-baselibs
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

#### Install additional packages required by EMSA-libs
Among the libraries included by `ESMA-libs`, 
- `udunits2` requires `expat`, 
- `cdo` requires `udunits2` & `expat`
- `texinfo` is required by one library.
So we need to install `expat` and `texinfo` first.

##### Install expat 
1. Download `expat`
```
<assume you are now inside esma-libs>
cd ..
git clone https://github.com/libexpat/libexpat.git
```
A directory called `libexpat` should be ceated.
2. Install `expat`
```
cd libexpat/expat
./buildconf.sh
./configure --prefix=/home/cda/Documents/work/model-test/libexpat
make 
make install
``` 

##### Install texinfo
We utilize the `apt` utility by Ubuntu system,
```
apt-get install texinfo
```


##### Install remaining libraries
1. Add the following section to `GNUmakefile` above the line `cdo.install: cdo.config`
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
2. For the section at `udunits2.config`, add `-lexpat` between `$(LIB_CURL)` and `-ldl -lm`
3. Then compile all the libraries
```
make antlr2.install ESMF_COMM=openmpi
```
3. copy `lexpat` to 
```
cp libexpat/lib/libexpat.* x86_64-pc-linux-gnu/gfortran/Linux/lib/.
cp libexpat/include/expat* x86_64-pc-linux-gnu/gfortran/Linux/include/.
```
4. run
```
make install ESMF_COMM=openmpi
```
After a while, you will encounter the error stopping the compiling process.
If running `make verify ESMF_COMM=openmpi`, then you will get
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
5. Run `make udunits2.install ESMF_COMM=openmpi`. Run `make verify ESMF=openmpi` and you will see for `udunits2`
```
  ok   |   ok    |   --    | udunits2
```
6. Solve HDF4 compiling issue
```
cp ../x86_64-pc-linux-gnu/gfortran/Linux/lib/libmfhdf.* hdf4/mfhdf/libsrc/.libs/.
make hdf4.install ESMF_COMM=openmpi
```
Run `make verify ESMF=openmpi` and you will see for `hdf4`
```
  ok   |   ok    |   --    | hdf4
```
7. To compile the remaining libraries, run
```
make install ESMF_COMM=openmpi
```
8. Check if all libraries are compiled successfully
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
1. download GEOSgcm **v10.22.3**
```
git clone -b v10.22.3 https://github.com/GEOS-ESM/GEOSgcm.git
```
This creates a directory called `GEOSgcm`
2. Get different source files
```
cd GEOSgcm
mepo clone
```
3. Create `setenv_geos_gcm.sh` under `GEOSgcm`, which is 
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
Then
```
source setenv_geos_gcm.sh
```
4. 
```
mkdir build
cmake .. -DBASEDIR=$BASEDIR/Linux  -DCMAKE_Fortran_COMPILER=mpif90 -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpic++ -DCMAKE_INSTALL_PREFIX=../install
```
5. 
```
make -j4 install
```

### download MKL
1. required `MPL`
2. run command `apt-get install lib-mkl`

### LD_LIBRARY_PATH
