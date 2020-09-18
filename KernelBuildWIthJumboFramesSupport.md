# Kernel Build With Jumbo Frames Support

## Default Linux Kernel 1500 Byte MTU

The `MTU` of network interface `eth0` can be viewed using the `ip` command:

```console
$ ip link show eth0 | grep mtu
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
```

And using the `ping` command, with the `-s` option to specify the packet size and the `-M do` option to prevent packet fragmentation, it is possible to determine the maximum packet size that interface `eth0` can send/receive without packet fragmentation:

```console
$ ping -c 1 -s 1500 -M do node2
PING node2 (192.168.0.2) 1500(1528) bytes of data.
ping: local error: message too long, mtu=1500
```

As indicated, a packet size equal to the `MTU` is too big, because of the 28 byte Ethernet frame overhead which is added to the packet size.

Reducing the packet size by 28 bytes indicates that the maximum packet size that network interface `eth0` can send/receive without packet fragmentation is 1472 bytes.

```console
$ ping -c 1 -s 1472 -M do node2
PING node2 (192.168.0.2) 1472(1500) bytes of data.
1480 bytes from node2 (192.168.0.2): icmp_seq=1 ttl=64 time=0.392 ms
```

The `ip` command can also be used to set the `MTU` size of a network interface. 

However, for the Raspberry Pi 4 Model B, attempting to set the `MTU` of network interface `eth0` to 9000 bytes results in the following error:

```console
$ sudo ip link set eth0 mtu 9000 
Error: mtu greater than device maximum.
```

In fact, attempting to set the MTU to anything greater than 1500 bytes results in the same error:

```console
$ sudo ip link set eth0 mtu 1501 
Error: mtu greater than device maximum.
```

To enable Jumbo Frame support requires amendments to three kernel source code files and for the kernel to be rebuilt.


## Kernel Configuration

Note: There is no publically available documentation for the Raspberry Pi 4 network interface `eth0`, and making amendments to the Linux kernel network stack source code is an advanced topic. Therefore, this implementation of an `MTU` increase is not an expert implementation, and certainly not robust. Use with caution!

The instructions include advice from the following thread on the Raspberry Pi Advanced Users Forum:

[Increasing MTU on Pi 4](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=244471)

These instructions also include a *patch* kindly supplied by a Linux kernel network developer to force the use of TX queue 0.


To recompile the kernel with Jumbo Frame support, and build the `.deb` packages necessary to install the new kernel, follow the procedure detailed in the *Ubuntu Kernel Build Procedure* wiki page. At the source code changes step, amend the following three kernel source code files as follows:

```console
$ ssh node9
$ cd ~/picluster/build/kernel/linux/linux-raspi-5.4.0
```

- `include/linux/if_vlan.h`
```c
#define VLAN_ETH_DATA_LEN   9000
#define VLAN_ETH_FRAME_LEN  9018
```

- `include/uapi/linux/if_ether.h`
```c
#define ETH_DATA_LEN        9000
#define ETH_FRAME_LEN       9014
```

- `drivers/net/ethernet/broadcom/genet/bcmgenet.c`
```c
#define RX_BUF_LENGTH       10240
```

The *patch* required to force the uses of TX queue 0 is included in the `picluster` repository. To apply the patch:

```console
$ cd drivers/net/ethernet/broadcom/genet
$ patch bcmgenet.c 0001-net-bcmgenet-Force-use-of-transmit-queue-0.patch 
```

Now, return to the top-level kernel source directory:

```console
$ cd ../../../../..
```

And continue with the *Ubuntu Kernel Build Procedure* wiki page.


## Testing the New Kernel with 9000 Byte MTU

Having built the new kernel, the `MTU` of network interface `eth0` can be viewed using the `ip` command:

```console
$ ip link show eth0 | grep mtu
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP mode DEFAULT
```

As indicated, the `MTU` is 9000 bytes.

And as before, the `ping` command, with the `-s` option to specify the packet size and the `-M do` option to prevent packet fragmentation, can be used to determine the maximum packet size without fragmentation:

 ```console
$ ping -c 1 -s 9000 -M do node2
PING node2 (192.168.0.2) 9000(9028) bytes of data.
ping: local error: message too long, mtu=9000
```

As previously, a packet size equal to the `MTU` is too large. Reducing the packet size by 28 bytes, as before, now indicates that the increased `MTU` is now working.

```console
$ ping -c 1 -s 8972 -M do node2
PING node2 (192.168.0.2) 8972(9000) bytes of data.
8980 bytes from node2 (192.168.0.2): icmp_seq=1 ttl=64 time=0.847 ms
```

With the new kernel, network interface `eth0` has an `MTU` of 9000 bytes, and can send/receive packets up to 8972 bytes in size without packet fragmentation.
