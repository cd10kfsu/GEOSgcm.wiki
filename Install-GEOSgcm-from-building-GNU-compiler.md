## Install GEOSgcm from building GNU compiler


## install GNU-12.1.0
Based on Matt's clean codes
```
wget https://mirrors.concertpass.com/gcc/releases/gcc-12.1.0/gcc-12.1.0.tar.xz
tar xf gcc-12.1.0.tar.xz
cd gcc-12.1.0
./contrib/download_prerequisites
cd ..
mkdir BUILD-gcc-12.1.0 && cd BUILD-gcc-12.1.0
../gcc-12.1.0/configure --prefix=/path/to/where/you/want/gcc-gfortran/12.1.0 --enable-languages=c,c++,fortran |& tee configure.log
make -j4 |& tee make.log
make install |& tee makeinstall.log
```

## install Open MPI 4.1.4
Based on Matt's clean codes
```
mkdir build-gcc-gfortran-12.1.0
cd build-gcc-gfortran-12.1.0
../configure CC=gcc CXX=g++ FC=gfortran --prefix=/path/to/where/you/want/gcc-gfortran-12.1.0/openmpi/4.1.4 |& tee configure.gcc-gfortran-12.1.0.log
mv config.log config.gcc-gfortran-12.1.0.log
make -j4 |& tee make.gcc-gfortran-12.1.0.log
make install |& tee makeinstall.gcc-gfortran-12.1.0.log
make check |& tee makecheck.gcc-gfortran-12.1.0.log
```
