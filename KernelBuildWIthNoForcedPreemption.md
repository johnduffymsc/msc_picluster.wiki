# Kernel Build With No Forced Preemption

The Linux kernel has 3 preemption models:

- Preemptive
- Voluntary Preemption
- No Forced Preemption

This is discussed in more detail in Chapter 2 of the project dissertation.

The model is selected when the kernel is compiled by selecting one of the following kernel configuration parameters: 

- CONFIG_PREEMPT
- CONFIG_PREEMPT_VOLUNTARY
- CONFIG_PREEMPT_NONE

For example, to select the No Forced Preemption model the parameters would be set as follows:

- CONFIG_PREEMPT is not set
- CONFIG_PREEMPT_VOLUNTARY is not set
- CONFIG_PREEMPT_NONE = y

To change the preemption model requires the kernel to be recompiled.

For scientific computing workloads the No Forced Preemption model should be used.

To recompile the kernel with No Forced Preemption, and build the `.deb` packages necessary to install the new kernel, follow the procedure detailed in the *Ubuntu Kernel Build Procedure* wiki page. At the kernel configuration step, start the kernel configuration tool as follows:

```console
$ sudo LANG=C fakeroot debian/rules editconfigs
```

Navigate to the General Setup page and change the preemption model to No Forced Preemption (Server):

![No Forced Preemption Model](screenshot-no-forced-preemption.png)

Exit the kernel configuration tool, saving the change to the configuration, and continue with the *Ubuntu Kernel Build Procedure*.

The kernel version number of first line of the `debian.raspi/changelog` file should be appended with an appropriate kernel identifier, such as `+bl+np` to indicate this is the baseline kernel with a No Forced Preemption model:

```console
linux-raspi (5.4.0-1018.20+bl+np) focal; urgency=medium
```
