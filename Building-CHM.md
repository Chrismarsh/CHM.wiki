# Background

CHM uses [conan](https://conan.io/) to manage and build all dependencies. Because of the various requirements on build configuration, versions, and interdependencies, using system libraries it not supported.

All of the CHM depdendencies are built on Travis-CI and uploaded to the [bintray](https://bintray.com/chrismarsh/CHM) repository to serve prebuilt binaries. This means that _if_ the CHM build is done with supported compilers and operating system (described later), the dependencies do not need to be built by the end user.

# Build requirements
Linux and MacOS are the only supported environments.

If bintray binaries can be used, the only requirements are:
* conan >=1.21
* cmake >=3.16
* C++14 compiler (gcc 7.2+)

If some dependencies need to be built from source, ensure the following are also installed
* autotools
* m4

On MacOS, [homebrew](https://brew.sh/) should be used to install cmake and conan. Macport based installs likely work, but have not been tested.



# Compile

Throughout, this document assumes a working development environment, but a blank conan environemtn

## Setup conan
```
conan profile new default --detect
conan remote add bincrafters https://api.bintray.com/conan/bincrafters/public-conan
conan remote add CHM https://api.bintray.com/conan/chrismarsh/CHM
conan profile update settings.compiler.cppstd=14 default  
```

conan needs to be told to use new C++11 ABI. If using clang (e.g., MacOs), do
```
conan profile update settings.compiler.libcxx=libc++ default  #with clang
```

and if using gcc, do

```
conan profile update settings.compiler.libcxx=libstdc++11 default  #with gcc
```

## Setup CHM source folders
An out of source build should be used. This makes it easier to clean up and start from scratch. An example is given below:
```
cd ~/
git clone https://github.com/Chrismarsh/CHM.
(cd CHM && git submodule update --init --recursive)

mkdir ~/build-CHM && cd ~/build-CHM

```

## Setup dependencies
Install the dependencies into your local conan cache (`~/.conan/data`) 
```
conan install ~/CHM -if=.
```

The `-if=.` will produce the FindXXX.cmake files required for the CHM build into the current directory. 

If you need to build dependencies from source, use the `--build missing` option like:

```
conan install ~/CHM -if=. --build missing
```


## Run cmake
You can set the install prefix to be anywhere, such as shown in the example below
```
cmake ~/CHM -DCMAKE_INSTALL_PREFIX=/opt/chm-install
```

This should complete without any errors.
Both `Ninja` and `make` (this is the default) are supported. To use `Ninja`, add

```
cmake ~/CHM -DCMAKE_INSTALL_PREFIX=/opt/chm-install -G "Ninja"
```

Ninja speeds up compilation of CHM by ~6%.

## Building
Using make
```
make -jN CHM
```

where N is the number of parallel jobs (e.g., total core count).

Using Ninja

```
ninja -C . 
```

## Run tests
Tests can be enabled with `-DBUILD_TESTS=TRUE` and run with `make check`

## Install
```
make install
```

# Troubleshooting

## TCMALLOC
TCmallo may need to be disabled and can be done via `-DUSE_TCMALLOC=FALSE`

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
    

