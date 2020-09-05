# Installing High Performance Linpack (HPL)

These instructions are derived from the `INSTALL` and `README` files in the `hpl-2.3` top level source directory.

Download and install the latest version of HPL on `node1`:

```
$ ssh node1
$ cd ~/picluster
$ mkdir hpl
$ cd hpl
$ wget https://www.netlib.org/benchmark/hpl/hpl-2.3.tar.gz
$ gunzip hpl-2.3.tar.gz
$ tar xvf hpl-2.3.tar
$ rm hpl-2.3.tar
$ cd hpl-2.3
```

Each computer system requires a specific `Make.picluster` file, which specifies the operating system commands and software package locations required to build HPL. 

Create a generic `Make.picluster` file:

```
$ cd setup
$ bash make_generic
$ cp Make.UNKNOWN ../Make.picluster
$ cd ..
```

Amend `Make.picluster` with the specifics of the Raspberry Pi 4 and Ubuntu 20.04 as follows. The changes below are changes to the generic file created above.

Set the *shell* to use:

```
SHELL        = /usr/bin/bash
```

Set the Linux commands to use:

```
CD           = cd
CP           = cp
LN_S         = ln -s
MKDIR        = mkdir -p
RM           = rm -f
TOUCH        = touch
```

Set the platform identifier:

```
ARCH         = picluster
```

Set the top level source directory:

```
TOPdir       = $(HOME)/picluster/hpl/hpl-2.3
```

Set the location of the OpenMPI library:

```
MPdir        = /usr/lib/aarch64-linux-gnu/openmpi
MPinc        = $(MPdir)/include
MPlib        = $(MPdir)/lib/libmpi.so
```

Set the location of the BLAS library (Note, this is the location of the Debian *alternatives* `libblas.so.3` library. The actual library that this points to, OpenBLAS or BLIS, is set through the Debian `update-alternatives` command. This can be conveniently done using Pi Cluster Tools.):

```
LAdir        = /usr/lib/aarch64-linux-gnu
LAinc        =
LAlib        = $(LAdir)/libblas.so.3
```

Set the *Fortran to C* defintitions, the header directories and libraries: 

```
F2CDEFS      = -DAdd_ -DF77_INTEGER=int -DStringSunStyle
...
HPL_INCLUDES = -I$(INCdir) -I$(INCdir)/$(ARCH) -I$(MPinc)
HPL_LIBS     = $(HPLlib) $(LAlib) $(MPlib)
...
HPL_DEFS     = $(F2CDEFS) $(HPL_OPTS) $(HPL_INCLUDES)
```

And finally, set the compiler, linker and optimisation flags:

```
CC           = mpicc
CCNOOPT      = $(HPL_DEFS)
CCFLAGS      = $(HPL_DEFS) -O3 -march=armv8-a -mtune=cortex-a72
...
LINKER       = $(CC)
LINKFLAGS    = $(CCFLAGS)
...
ARCHIVER     = ar
ARFLAGS      = r
RANLIB       = echo
```

Build HPL:

```
$ make arch=picluster   
```

This creates the executable `xhpl` and input file `HPL.dat` in the `bin/picluster` directory.

The `xhpl` executable has to exist in the same location on each node, so copy `xhpl` to `node2` to `node8` (only `xhpl`, and not `HPL.dat`):

```
$ cd bin/picluster
$ ~/picluster/tools/do "mkdir -p picluster/hpl/hpl-2.3/bin/picluster"
$ scp xhpl node2:~picluster/hpl/hpl-2.3/bin/picluster
$ scp xhpl node3:~picluster/hpl/hpl-2.3/bin/picluster
$ scp xhpl node4:~picluster/hpl/hpl-2.3/bin/picluster
$ scp xhpl node5:~picluster/hpl/hpl-2.3/bin/picluster
$ scp xhpl node6:~picluster/hpl/hpl-2.3/bin/picluster
$ scp xhpl node7:~picluster/hpl/hpl-2.3/bin/picluster
$ scp xhpl node8:~picluster/hpl/hpl-2.3/bin/picluster
```
