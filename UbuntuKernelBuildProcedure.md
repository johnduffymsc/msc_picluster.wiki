# Ubuntu Kernel Build Procedure

This procedure is derived from the Ubuntu Wiki BuildYourOwnKernel document.

Create a kernel build directory with the correct directory permissions to prevent source download warnings. 

```
$ ssh node9
$ mkdir -p ~/picluster/build/kernel
$ sudo chown _apt:root ~/picluster/build/kernel
$ cd ~/picluster/build/kernel
```

Install the kernel build dependencies:

```
$ sudo apt-get build-dep linux linux-image-$(uname -r)
```

Download the kernel source:

```
$ sudo apt-get source linux-image-$(uname -r)
$ cd linux-raspi-5.4.0
```

This is a fix for the subsequent `editconfigs` step of the build procedure:

```
$ cd debian.raspi/etc
$ sudo cp kernelconfig kernelconfig.original
```

And make the following change, removing the reference to `armhf`:

```
archs="arm64"
```

Then move back up to the kernel source top level directory:

```
$ cd ../..
```

Prepare the build scripts:

```
$ sudo chmod a+x debian/rules
$ sudo chmod a+x debian/scripts/*
$ sudo chmod a+x debian/scripts/misc/*
```

**At this point any changes are made to the kernel source code or kernel configuration.**

The kernel configuration is amended using the kernel configuration utility as follows:

```
$ sudo apt install libncurses-dev
$ sudo LANG=C fakeroot debian/rules clean
$ sudo LANG=C fakeroot debian/rules editconfigs
```

The amended kernel should be given an identifier reflecting any changes. To do this, the kernel version number is appended with a unique identifier by editing `debian.raspi/changelog`:

```
$ cd debian.raspi
$ sudo cp changelog changelog.original
```

For example, the kernel version is appended with `+np+jf` to indicate that a *no-preemption* kernel scheduler is used, and *Jumbo Frame* support is included:

```
linux-raspi (5.4.0-1015.15+np+jf) focal; urgency=medium
```

Move up to the top level kernel source directory:

```
$ cd ..
```

And build the kernel:

```
$ sudo LANG=C fakeroot debian/rules clean
$ sudo LANG=C fakeroot debian/rules binary-arch
```

This will build the new kernel `.deb` packages in the source code parent directory. 

To install the new kernel:

```
$ cd ..
$ sudo dpkg -i linux*+np+jf*.deb
$ sudo shutdown -r now
```

This is a fix for the build system. After each kernel build it is necessary to delete the `linux-libc-dev` directory:

```
$ cd linux-raspi-5.4.0/debian
$ rm -rf linux-libc-dev
$ cd ..
```
