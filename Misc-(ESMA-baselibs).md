## Current Progress (v6.2.14)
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




## Current progress (v7.2)
```
-------+---------+---------+--------------
Config | Install |  Check  |   Package
-------+---------+---------+--------------
  ok   |   ok    |   --    | antlr2
  ok   |   ok    |   ok    | gsl
  ok   |   ok    |   ok    | jpeg
  ok   |   ok    |   ok    | zlib
  ok   |   ok    |   ok    | szlib
  ok   |   ok    |   --    | curl
  ok   |   ok    |   ok    | hdf4
  ok   |   ok    |   ok    | hdf5
  ok   |   ok    |   --    | netcdf
  ok   |   ok    |   ok    | netcdf-fortran
  ok   |   ok    |   --    | netcdf-cxx4
  ok   |   ok    |   ok    | udunits2
  ok   |   ok    |   ok    | nco
  ok   |   ok    |   --    | cdo
  ok   |   ok    |   --    | nccmp
  ok   |   ok    |   --    | esmf
  ok   |   ok    |   --    | xgboost
  ok   |   ok    |   --    | GFE
  ok   |   ok    |   --    | FLAP
  ok   |   ok    |   --    | hdfeos
  ok   |   ok    |   --    | hdfeos5
  ok   |   ok    |   --    | SDPToolkit
-------+---------+---------+--------------
```
## Compiling

### udunits2
1. need `lexpat`
1. need makeinfo: `apt-get install texinfo`
2. install expat, and move include & lib into GEOS_ESMA
3. Add the following into GNUMakefile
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

### cdo
1. need `udunits2` & `lexpat`

### hdf4
after installation, copy `/x86_64-pc-linux-gnu/gfortran/Linux/lib/libmfhdf.*` to `hdf4/mfhdf/libsrc/.libs/` to avoid the hdf4, hdfeos error

### hdfeos5
remove `lexpat` in `GNUMakefile`



### (removed) GFE 
Error message:
```
Installing GFE
[  8%] Built target generate-type-incs
[ 10%] Built target generate-template-incs
[ 10%] Built target force-generation-of-includes
[ 17%] Built target m4_type_includes
[ 26%] Built target gftl-shared-v1
[ 26%] Built target demo.x
[ 46%] Built target gftl-shared-v2
[ 67%] Built target gftl-shared-v2-as-default
[ 69%] Built target fargparse
[ 70%] Built target posix_predefined.x
[ 70%] Built target generate_posix_parameters
[ 76%] Built target funit-core
[ 76%] Building Fortran object pFUnit/src/funit/fhamcrest/CMakeFiles/fhamcrest.dir/BaseDescription.F90.o
/Users/cda14/Documents/model/GEOS/ESMA-Baselibs/GFE/pFUnit/src/funit/fhamcrest/BaseDescription.F90:43:23:

   43 |       module procedure description_of_real128
      |                       1
Error: Procedure 'description_of_real128' in generic interface 'description_of' at (1) is neither function nor subroutine; did you mean 'description_of_real32'?
make[4]: *** [pFUnit/src/funit/fhamcrest/CMakeFiles/fhamcrest.dir/BaseDescription.F90.o] Error 1
make[3]: *** [pFUnit/src/funit/fhamcrest/CMakeFiles/fhamcrest.dir/all] Error 2
make[2]: *** [all] Error 2
make[1]: *** [GFE.install] Error 2
```


Solution:
```
#if (defined(_ISO_REAL128) && (_ISO_REAL128 != _REAL_DEFAULT_KIND) && (_ISO_REAL128 != _DOUBLE_DEFAULT_KIND))
      module procedure description_of_real128
#endif
      module procedure description_of_complex32
      module procedure description_of_complex64
#if (defined(_ISO_REAL128) && (_ISO_REAL128 != _REAL_DEFAULT_KIND) && (_ISO_REAL128 != _DOUBLE_DEFAULT_KIND))
      module procedure description_of_complex128
#endif
```

/Users/cda14/Documents/model/GEOS/ESMA-Baselibs/GFE/pFUnit/src/funit/fhamcrest/BaseDescription.F90


## Checking
### hdfeos5.check
if gfortran version >=10, modify `h5fc`, modify `FCFLAGSBASE="-fallow-argument-mismatch"

### esmf.check
needs use python2. If python does not exist in your $PATH, create a soft link of python2 to python. 

### netcdf.check
expect one test failure. related to remote test.


