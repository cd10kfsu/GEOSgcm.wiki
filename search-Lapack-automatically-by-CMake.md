1. When I compiled, I used
```
cmake .. -DCMAKE_Fortran_COMPILER=gfortran \
-DBLAS_LIBRARIES=/data2/cda/model/lapack-3.10.1/librefblas.a \
-DLAPACK_LIBRARIES=/data2/cda/model/lapack-3.10.1/liblapack.a
```
where I explicitly assigned `BLAS_LIBRARIES` and `LAPACK_LIBRARIES`, which are the outputs of the `FindBLAS` and `FindLAPACK`.

**This lets FindBLAS, and FindLAPACK skip the internal testing case and find the correct linking flags**, which you can see from cmake output with no `sgemm` test
```
-- The Fortran compiler identification is GNU 12.1.0
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Check for working Fortran compiler: /data2/cda/pkg/gcc-12.1.0/bin/gfortran - skipped
-- Found BLAS: /data2/cda/model/lapack-3.10.1/librefblas.a
-- Found LAPACK: /data2/cda/model/lapack-3.10.1/liblapack.a
-- Configuring done
-- Generating done
-- Build files have been written to: /data2/cda/model/test/lorenz63_DA-master/src/build
```

2. Then I avoid assigning `BLAS_LIBRARIES` and `LAPACK_LIBRARIES`, and add `CMAKE_LIBRARY_PATH`
```
-- The Fortran compiler identification is GNU 12.1.0
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Check for working Fortran compiler: /data2/cda/pkg/gcc-12.1.0/bin/gfortran - skipped
-- Looking for Fortran sgemm
-- Looking for Fortran sgemm - not found
CMake Error at /data2/cda/libs/cmake-3.24.0/Modules/FindPackageHandleStandardArgs.cmake:230 (message):
  Could NOT find BLAS (missing: BLAS_LIBRARIES)
Call Stack (most recent call first):
  /data2/cda/libs/cmake-3.24.0/Modules/FindPackageHandleStandardArgs.cmake:594 (_FPHSA_FAILURE_MESSAGE)
  /data2/cda/libs/cmake-3.24.0/Modules/FindBLAS.cmake:1337 (find_package_handle_standard_args)
  CMakeLists.txt:7 (find_package)
```
Now FindBLAS tries to find the blas lib under `CMAKE_LIBRARY_PATH` but still failed.

This is because for `lapack` downloaded from https://netlib.org/lapack/, the default built lib name with Makefile is `librefblas.a`, which is not recognized by `FindBLAS.cmake` (no `BLA_VENDOR` will leads to `librefblas.a`). Meanwhile, the new CMakeLists.txt 
within the src codes creates `libblas.a`.

3. To solve this, I create a symlink `libblas.a <---librefblas.a`
```
ln -sf /data2/cda/model/lapack-3.10.1/librefblas.a /data2/cda/model/lapack-3.10.1/libblas.a
```
and rerun
```
cmake .. -DCMAKE_Fortran_COMPILER=gfortran \
-DCMAKE_LIBRARY_PATH=/data2/cda/model/lapack-3.10.1
```

Now it works !
```
-- The Fortran compiler identification is GNU 12.1.0
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Check for working Fortran compiler: /data2/cda/pkg/gcc-12.1.0/bin/gfortran - skipped
-- Looking for Fortran sgemm
-- Looking for Fortran sgemm - not found
-- Looking for Fortran sgemm
-- Looking for Fortran sgemm - found
-- Found BLAS: /data2/cda/model/lapack-3.10.1/libblas.a
-- Looking for Fortran cheev
-- Looking for Fortran cheev - found
-- Found LAPACK: /data2/cda/model/lapack-3.10.1/liblapack.a;/data2/cda/model/lapack-3.10.1/libblas.a
-- Configuring done
-- Generating done
-- Build files have been written to: /data2/cda/model/test/lorenz63_DA-master/src/build
```