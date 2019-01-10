# Dependencies
* autotools (if doing superbuild)
* Cmake >3.12
* Matlab (optional)
* Armadillo
* Eigen3
* proj4
* ViennaCL
* netCDF  & NetCDF-cxx
* boost (>1.68)
* GNU GSL
* Intel TBB
* GDAL (>2.0)
* CGAL
* Paraview (if building the filter) 
* VTK (>8.1)
* ncurses
* C++11 compliant compiler


# Superbuild
If `-DSUPERBUILD=TRUE` is defined, CHM will download, patch, and build all required dependencies. Superbuild does assume that the dependencies for each dependency is available.

To do this, do

```
cmake -DSUPERBUILD=TRUE .
```

If `gperftools` fails to build with an error about `nanosleep` it is due to this regression (?) with older gcc versions
https://bugs.launchpad.net/ubuntu/+source/gcc-4.6/+bug/1269803

disable tcmalloc with `-DUSE_TCMALLOC=FALSE`

If GDAL fails with an error about `sprintf`, modify `MakeLists_external.txt.in`  to include the `-DDONT_DEPRECATE_SPRINTF`
https://github.com/Chrismarsh/CHM/blob/master/CMakeLists_external.txt.in#L146


# Compile

An out of source build should be used. This makes it easier to clean up and start from scratch.
```
mkdir ~/build-CHM
cd ~/build-CHM
cmake ~/CHM
make -j10 CHM
```


# netCDF
The NetCDF-cxx4 pre 4.2 does not work with CHM and thus 4.3+ is required. However, this generally requires building HDF5, netCDF, and netCDF-cxx from source. NetCDF is fussy about which HDF5 version it is built against. Superbuild will build HDF5, NetCDF, and NetCDF-cxx.

If a custom netCDF is used, also build GDAL so-as to not bring in system netcdf and hdf5 libraries.

To do a manual build of netCDF:

### Build HDF5
https://support.hdfgroup.org/HDF5/release/obtainsrc.html
```
$ ./configure --prefix=/opt/netcdf --enable-cxx --enable-shared --enable-unsupported
$ make
$ make install
```

### Build netCDF
Use git master

```
$ git clone https://github.com/Unidata/netcdf-c.git
$ cd netcdf-c
$ autoreconf -if
$ CPPFLAGS="-I/opt/netcdf/include" LDFLAGS="-L/opt/netcdf/lib" ./configure --prefix=/opt/netcdf --enable-netcdf-4 --enable-shared
$ make
$ make install
```

### Build netCDF-cxx
```
$ git clone https://github.com/Unidata/netcdf-cxx4.git
$ cd netcdf-cxx4
$ cmake -DNETCDF_C_LIBRARY=/opt/netcdf/lib/libnetcdf.so -DnetCDF_INCLUDE_DIR=/opt/netcdf/include -DCMAKE_INSTALL_PREFIX=/opt/netcdf .
$ make
$ make install
```

and then build CHM with

```
$cmake -DCMAKE_PREFIX_PATH=/opt/netcdf ~/CHM
```

# Building on Ubuntu 16.04:

GDAL
```
sudo wget http://download.osgeo.org/gdal/2.1.0/gdal-2.1.0.tar.gz
sudo tar -xzvf gdal-2.1.0.tar.gz
cd gdal-2.1.0
./configure
sudo make
sudo make install
 ```
Proj4
```
sudo apt-get install libproj-dev
```

QT5
```
sudo apt-get install libqt5svg5*
sudo apt-get install qt5-default
sudo apt-get install libcgal-qt5-dev  (note: optional, CHM not dependent on qt5 but required because of [this](https://github.com/CGAL/cgal/issues/471) bug)
```
CGAL
```
sudo apt-get install libcgal-dev
sudo apt-get install libcgal-demo
```
Armadillo
```
sudo apt-get install libarmadillo-dev
```
Boost
```
sudo apt-get install libboost-all-dev
```
TBB
```
sudo apt-get install libtbb-dev
```
GSL
```
sudo apt-get install libgsl0-dev
```
Curses
```
sudo apt-get install libncurses-dev
```

VTK
```
sudo add-apt-repository ppa:elvstone/vtk7
sudo apt-get update
sudo apt-get install vtk7
export LD_LIBRARY_PATH="/opt/VTK-7.0.0"
```
Python
```
sudo apt-get install libpython3.5-dev
```

# Troubleshooting

If there are issues with a library, let CHM Superbuild build it.

## Proj4 segfault
The VTK and GDAL libraries both have their own proj4 library. As a result, unless VTK and GDAL are built against the same proj4 library, segfaults occur when calling into the proj4 library. Therefore if you need to build VTK or GDAL, you should build both.

## Matlab
### OSX 
* Create a symbolic link from /usr/bin to the matlab install
* ```sudo ln -s /Applications/MATLAB_R2013a.app/bin/matlab /usr/bin/matlab```

### Linux:
Usage of the matlab engine requires installing `csh`


## Google test
Google test can be patched following

http://stackoverflow.com/questions/4655439/print-exception-what-in-google-test

to print the boost::exception diagnostic information

    diff -r /Users/chris/Documents/PhD/code/CHM/tests/gtest/include/gtest/internal/gtest-internal copy.h /Users/chris/Documents/PhD/code/CHM/tests/gtest/include/gtest/internal/gtest-internal.h
    65,66d64
    < #include <boost/exception/all.hpp>
    < 
    1080,1081c1078
    <     catch (boost::exception &e) { \
    <       std::cout << boost::diagnostic_information(e) << std::endl;  \
    ---
    >     catch (...) { \
    
# Machine specific notes
## Westgrid Graham

The CMake file has a hostname check for Graham, and uses a Graham specific CMakeList_external.txt.in to work around all of Graham's  specifics.

Requires setting the `DONT_DEPRECATE_SPRINTF_CXXFLAG` in CMakeList_external.in for the GDAL build. This is done automatically.

A large portion of the libraries required are available via the module system. However, linking against the system netcdf, vtk, and gdal appears to produce conflicts with the proj library. There is no clear way forward on this yet. The below instructions are kept so-as to revist this in the future, but **superbuild should be used on graham.**

### Using the module system
Use the following to use these libraries. CMake on Graham is too old, so define `CMAKE` within the script to point to a 3.12 or greater version

	#!/bin/bash
	module load intel/2018.3
	module load openmpi/3.1.2
	module load cgal/4.9
	module load gsl/2.5
	module load boost/1.68.0
	module load netcdf/4.6.1
	module load netcdf-c++4/4.3.0
	module load tbb
	
	CMAKE= < path to cmake 3.12 or greater>
	GDAL_ROOT=$EBROOTGDAL $CMAKE -DCMAKE_CXX_COMPILER=icpc -DCMAKE_C_COMPILER=icc  -DBUILD_VIENNACL=TRUE  -DBUILD_VTK=TRUE -DBUILD_GDAL=TRUE -DBUILD_ARMADILLO=TRUE  -DNETCDF_DIR=$EBROOTNETCDF   -DNETCDF_INCLUDE_DIR=$EBROOTNETCDF/include   -DNETCDF_CXX_ROOT=$EBROOTNETCDFMINCPLUSPLUS4 -DPROJ4_ROOT=$EBROOTPROJ ~/CHM && make -j10
	
Note that everytime CHM is run, the module commands will need to be run to load all the required libraries. 

The system VTK and GDAL libraries are built against different proj4 versions, so VTK and GDAL must be build from source to ensure they link against the correct proj4. Otherwise, a segfault occurs as soon as proj4 is called.