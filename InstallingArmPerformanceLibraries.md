# Installing Arm Performance Libraries

The following instructions install the free version of Arm Performance Libraries.

This free version does not require a licence:

*Arm Performance Libraries provides optimized standard core math libraries for high-performance computing applications on Arm processors. This free version of the libraries provides optimized libraries for Arm® Neoverse™ N1-based Armv8 AArch64 implementations that are compatible with various versions of GCC. You do not require a license for this version of the libraries.*

Note: The first version to support the Arm Cortex-A72 is 20.3.

Arm Performance Libraries requires the `environment-modules` package:

```bash
$ sudo apt install environment-modules
```

Download Arm Performance Libraries with GCC 9.3 for Ubuntu 16.04+ from the Arm website.

```bash
$ wget https://developer.arm.com/-/media/Files/downloads/hpc/arm-performance-libraries/20-3-0/Ubuntu16.04/arm-performance-libraries_20.3_Ubuntu-16.04_gcc-9.3.tar
```

Extract and install Arm Performance Libraries to the default `/opt/arm` directory, automatically accepting the End User Licence Agreement (EULA):

```bash
$ mkdir ~/picluster/build/armpl
$ cd ~/picluster/build/armpl
$ tar xvf arm-performance-libraries_20.3_Ubuntu-16.04_gcc-9.3.tar
$ rm arm-performance-libraries_20.3_Ubuntu-16.04_gcc-9.3.tar
$ sudo ./arm-performance-libraries_20.2_Ubuntu-16.04.sh --accept
```

Create a HPL `Make.picluster-armpl` configuration file:

```bash
$ cd ~/picluster/hpl/hpl-2.3
$ cp Make.picluster Make.picluster-armpl
```

Amend `Make.picluster-armpl` as follows:

```console
ARCH         = picluster-armpl
```
```console
LAdir        = /opt/arm/armpl_20.3_gcc-9.3
LAinc        =
LAlib        = -L$(LAdir)/lib -larmpl -lgfortran -lamath -lm
```

Build HPL:

```bash
$ make arch=picluster-armpl
```

The `xhpl` executable will be in the `bin\picluster-armpl` sub-directory. 