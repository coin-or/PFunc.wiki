
 This document contains basic information required to install and start using PFunc. Please take the time to read through it as there might be subtleties in the build process that might influence behavior of PFunc, and ultimately, your application. Select, important points are written in ALL CAPS throughout this document.


## PFunc's requirements


### CMake

PFunc uses CMake to configure and build itself. The authors selected CMake for its portability across Windows, Linux and Unix platforms. So, in order to configure and build PFunc, it is REQUIRED THAT CMAKE BE INSTALLED ON YOUR SYSTEM. To obtain a copy of CMake, please visit www.cmake.org. PFunc requires CMake version 2.6 or later.

### OS

PFunc has been tested on the following platforms:
 * OS X 10.5 or later.
 * Linux Kernel version 2.6 or later.
 * Windows XP professional with SP2.
 * AIX 5.3 or later.


### Compilers

PFunc is written in stanard conformant *C++*, and as such, it should work with most *C++* compilers. However, because as PFunc makes heavy use of templates, it is recommended to get the latest *C++* compilers. The following compilers are known to work:
 * GCC v 3.4.6 or later.
 * Visual Studio 8.0.


### Hardware

PFunc makes use of low-level assembly code for atomic operations. Therefore, it works ONLY on the following architectures for now:
 * X86_32.
 * X86_64.
 * PowerPC 32-bit.
 * PowerPC 64-bit.


### Documentation requirements

PFunc builds documentation using Doxygen. For this purpose, it is recommended that the following binaries be installed:
 * `doxygen`
 * `latex`
 * `dvips`
 * `ps2pdf`
 * `perl`
 * `makeindex`


### Threading requirements
PFunc uses platform specific threads to implement task parallelism. As such it requires the presence of the following threading packages:
 * `phtreads` on Linux, OS X and AIX.
 * Windows threads on Windows XP.


## Installation Options
In addition to the standard installation options that are provided by CMake, PFunc provides certain additional options. An entire list of these options can be seen by running the following command:

  `#cmake -i`

Given below is a list of the most important options.
 * CMAKE_BUILD_TYPE: The available choices are `Release`, `Debug` and `RelWithDebugInfo`. The default is `Release`.

 * CMAKE_INSTALL_PREFIX: The value of this variable is used as the base installation location for PFunc. The default value is `/usr/local`.
 * BUILD_EXAMPLES: The available choices are ON or OFF. By default, this option is turned on. Enabling this builds the examples that are provided with the distribution.

 * BUILD_TUTORIAL: The available choices are ON or OFF. By default, this option is turned on. Enabling this builds the PFunc tutorial.
 * BUILD_DOCS: The available choices are ON or OFF. By default, this option is turned off. Enabling this option builds in-code documentation. `doxygen` is needed in-order to build PFunc's docs.

 * BUILD_PAPERS: The available choices are ON or OFF. By default, this option is turned off.


## Basic Installation
For a clean installation process, we recommend an out-of-source build. However, the in-source build works just as well. Given below are the basic installation instructions for PFunc on Linux/OS X/AIX:

 * Get a copy of PFunc. For the sake of this installation guide, let us assume that PFunc's sources have been checked out in the directory `${HOME}/pfunc`, where `${HOME`} is `/home/anon/`.
 
 * `#cd ${HOME} && mkdir pfunc-build`

    At the end of this step, we have the following directories: `${HOME}/pfunc` and `${HOME}/pfunc-build`

 * `#cd ${HOME}/pfunc-build && cmake ${HOME}/pfunc -DCMAKE_INSTALL_PREFIX=${HOME}/pfunc-install`

 At this step, we are configuring PFunc and have choosen to install the files in the local directory. Once configuration is done, the following targets are available to be built by the native build-system.
     * `pfunc` -> builds the static library `libpfunc.a`
     * `tutorial` -> builds the tutorial if BUILD_TUTORIAL was ON.
     * `doc` -> build documentation if BUILD_DOCS was ON.
     * `all` -> builds all the selected targets.
     * `clean` -> removes all the object files.
     * `install` -> installs the targets to the selected prefix.
     * `uninstall` -> does the obvious.
     * `examples` -> builds examples if BUILD_EXAMPLES was ON.

  * `#make <target-name>`
     At this stage, we can build any of the targets previously mentioned.


## Running examples
To run the examples, it is necessary to turn on the the option BUILD_EXAMPLES during the configuration process. Here are the detailed instructions:
    
 * Get a copy of PFunc. For the sake of this installation guide, let us assume that PFunc's sources have been checked out in the directory `${HOME/pfunc`}, where `${HOME`} is `/home/anon/`.
 
* `#cd ${HOME} && mkdir pfunc-build`
   At the end of this step, we have the following directories: `${HOME}/pfunc` and `${HOME}/pfunc-build`

 * `#cd ${HOME}/pfunc-build && cmake ${HOME}/pfunc -DBUILD_EXAMPLES=ON`

 * `#make examples`

 * At this stage, the following examples have been compiled in the BINDIR:
    * `${HOME}/pfunc-build/examples/c/groups`
    * `${HOME}/pfunc-build/examples/c/simple`
    * `${HOME}/pfunc-build/examples/cxx/fibonacci`


 * Running `simple`: This example is similar to the MPI-style HELLO WORLD. It spawns 4 threads 20 tasks where each task prints its (rank, size).
   * `#${HOME}/pfunc-build/examples/c/simple`

 * Running `groups`: This example captures the basic features of `group` computation in PFunc by computing a DOT PRODUCT.
    * `#${HOME}/pfunc-build/examples/c/simple`

 * Running `fibonacci`: This example computes the nth fibonacci number using naive recursion. To run this example, the following command line arguments are required:
    * `#${HOME}/pfunc-build/examples/cxx/fibonacci <num-queues> <threads-per-queue> <fibonacci-number>`


## Installation details

 * *C* or *C++*: PFunc is completely developed in *C++*. However, it does offer its full functionality in C as well. The entire *C++* API is delivered through header files and as such, there is no need to build "libpfunc" if you are primarily interested in using the *C++* interface. However, CONFIGURATION of PFunc is a must as we determine many system parameters during this process and generate a configuration file "config.h" that is necessary to make PFunc work portably. If you are using the *C* interface, it is necessary to build `libpfunc` using the target `pfunc`.

 * Compiler and Compiler flags: CMake automatically chooses the compiler and the compiler flags for building `libpfunc` based on:
  * Platform (Linux, OS X, AIX, Windows)
  * Build type (Debug, Release, RelWithDebugInfo)If you would like to choose your own compiler or compiler flags, it is easily done by changing the appropriate variables during the configuration process.  CMake provides extensive documentation about these issues and we recommend browsing online for all the variables that affect CMake's configuration and build process.

