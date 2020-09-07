# Installing HP Conjugate Gradients (HPCG)

These instructions are derived from the `INSTALL` and `QUICKSTART` files in the `hpcg-3.1` top-level source directory.

The main build difference between HPCG and HPL is that HPCG can be built as either a single-threaded serial program, or a multi-threaded OpenMP program. It is not the BLAS library which is either single or multi-threaded. In fact, HPCG does not use a BLAS library. To investigate the performance of HPCG in either single-threaded or multi-threaded versions requires building two HPCG programs.

Download and install the latest version of HPCG on `node1`:

```
$ ssh node1
$ cd ~/picluster
$ mkdir hpcg
$ cd hpcg
$ wget http://www.hpcg-benchmark.org/downloads/hpcg-3.1.tar.gz
$ gunzip hpcg-3.1.tar.gz
$ tar xvf hpcg-3.1.tar
$ rm hpcg-3.1.tar
$ cd hpcg-3.1
```

## Single-Threaded Serial HPCG

Create a `Make.picluster_serial` file for the serial build:

```
$ cp setup/Make.Linux_serial setup/Make.picluster_serial
```

Amend `Make.picluster_serial` as follows.

Set the shell:

```
SHELL = /usr/bin/bash
```

Set the top level directory:

```
TOPdir = $(HOME)/picluster/hpcg/hpcg-3.1
```

Set the OpenMPI package location:

```
MPdir = /usr/lib/aarch64-linux-gnu/openmpi
MPinc = $(MPdir)/include
MPlib = $(MPdir)/lib/libmpi.so
```

Include the OpenMPI header files and library:

```
HPCG_INCLUDES = -I$(INCdir) -I$(INCdir)/$(arch) -I$(MPinc)
HPCG_LIBS     = $(MPlib)
```

Ensure HPCG is built without OpenMP support:

```
HPCG_OPTS = -DHPCG_NO_OPENMP
```

Set C++ compiler flags:

```
CXX      = mpic++
CXXFLAGS = $(HPCG_DEFS) -O3 -march=armv8-a -mtune=cortex-a72
```

Build HPCG:

```
$ mkdir build_serial
$ cd build_serial
$ ../configure picluster_serial
$ make
```

This creates the serial version of the `xhpcg` executable and the `hpcg.dat` input file in the `build_serial/bin` directory.

## Multi-Threaded OpenMP HPCG

Create a `Make.picluster_openmp` file for the OpenMP build:

```
$ cp setup/Make.Linux_serial setup/Make.picluster_openmp
```

Amend `setup/Make.picluster_openmp` as per `setup/Make.pcluster_serial`, with the exceptions of not disabling OpenMP, i.e. leave `HPCG_OPTS` blank, and adding `-fopenmp` to the compiler flags:

```
HPCG_OPTS = 
```

```
CXXFLAGS = $(HPCG_DEFS) -O3 -march=armv8-a -mtune=cortex-a72 -fopenmp
```

This is a bug fix for `src/ComputeResidual.cpp` line 56. Add the variable `n` to the shared variables list of `omp parallel` clause, otherwise a compiler error is generated:

```
#pragma omp parallel default(none) shared(n, local_residual, v1v, v2v)
```

Build HPCG:

```
$ mkdir build_openmp
$ cd build_openmp
$ ../configure picluster_openmp
$ make
```

This creates the OpenMP version of the `xhpcg` executable and the `hpcg.dat` input file in the `build_openmp/bin` directory.
