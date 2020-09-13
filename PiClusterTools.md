# Pi Cluster Tools

Pi Cluster Tools is a suite of `bash` scripts which make command line management of the Aerin Cluster easier and less prone to error. Each tool loops over a list of cluster nodes and then invokes a remote action via `ssh`.

The tools are located in the `picluster/tools` directory of the `picluster` repository and should be invoked from the command prompt of `node1`.

Pi Cluster Tools consists of the following tools:

- upgrade
- shutdown
- reboot
- do
- libblas-query
- libblas-set
- linpack-profiler
- interrupt-coalescing
- receive-packet-steering
- receive-flow-steering

Note: Pi Cluster Tools are not production quality.

## Upgrade Tool

This tool perfroms an `apt full-upgrade` of the cluster. This is equivalent to `apt-get dist-upgrade` and will potentially upgrade the kernel. The `apt` cache is updated, each node is upgraded, any packages no longer required are uninstalled, and the node is then rebooted.

This tool upgrades all nodes, including `node9`.

Usage:
```console
$ ~/picluster/tools/upgrade
```

Script:
```bash
#!/usr/bin/bash

NODES=9

for (( i=$NODES; i>0; i-- ))
do
        echo "Upgrading node$i..."
        ssh node$i sudo apt update
        ssh node$i sudo apt full-upgrade --yes
        ssh node$i sudo apt autoremove --yes
        ssh node$i sudo shutdown -r now
done
```

## Shutdown Tool

This tool performs a shutdown of `node1` to `node8`. 

Usage:
```console
$ ~/picluster/tools/shutdown
```

Script:
```bash
#!/usr/bin/bash

NODES=8

for (( i=$NODES; i>0; i-- ))
do
        echo "Shutting down node$i..."
        ssh node$i sudo shutdown -h now
done
```

## Reboot Tool

This tool performs a reboot of `node1` to `node8`. 

Usage:
```console
$ ~/picluster/tools/reboot
```

Script:
```bash
#!/usr/bin/bash

NODES=8

for (( i=$NODES; i>0; i-- ))
do
        echo "Rebooting node$i..."
        ssh node$i sudo shutdown -r now
done
```

## Do Tool

This is a general purpose tool which *does* something on `node1` to `node8`. The tool avoids the need for repetitive typing which is time consuming and prone to error.

Note: The remote action to *do* is required to be in quotation marks.

Sample usage:
```console
$ ~/picluster/tools/do "mkdir -p ~/picluster/hpl/hpl-2.3/bin/picluster" 
```

Script:
```bash
#!/usr/bin/bash

NODES=8

for (( i=$NODES; i>0; i-- ))
do
        echo "Doing on node$i... $1"
        ssh node$i $1
done
```

## BLAS Library Query Tool

This tool uses the Debian *alternatives* mechanism to query which BLAS library is in use on `node1` to `node8`. 

Usage:
```console
$ ~/picluster/tools/libblas-query
```

Script:
```bash
#!/usr/bin/bash

NODES=8

for (( i=$NODES; i>0; i-- ))
do
        printf "node$i... "
        ssh node$i update-alternatives --query libblas.so.3-aarch64-linux-gnu \
                | grep Value: \
                | gawk '{print $2}'
done
```

Sample usage and output:
```console
$ ~/picluster/tools/libblas-query
node8... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
node7... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
node6... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
node5... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
node4... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
node3... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
node2... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
node1... /usr/lib/aarch64-linux-gnu/openblas-serial/libblas.so.3
```
This sample output indicates that the `openblas-serial` version of `libblas.so.3` is currently in use on each on `node1` to `node8`.

## BLAS Library Set Tool

This tool uses the Debian *alternatives* mechanism to set the BLAS library is in use on `node1` to `node8`. This tool takes as a parameter the BLAS libary to set. 

Usage:
```console
$ ~/picluster/tools/libblas-set {openblas-serial|operblas-openmp|blis-serial|blis-openmp}
```

Script:
```bash
#!/usr/bin/bash

NODES=8

case $1 in
        "openblas-serial" | "openblas-openmp" | "blis-serial" | "blis-openmp")
                for (( i=$NODES; i>0; i-- ))
                do
                        printf "node$i... "
                        ssh node$i sudo update-alternatives --quiet --set \
                                libblas.so.3-aarch64-linux-gnu \
                                /usr/lib/aarch64-linux-gnu/$1/libblas.so.3
                        printf "done\n"
                done
                exit
                ;;
esac

echo "Usage: libblas-set {openblas-serial|openblas-openmp|blis-serial|blis-openmp}"
```

Sample usage and output:
```console
$ ~/picluster/tools/libblas-set blis-serial
node8... done
node7... done
node6... done
node5... done
node4... done
node3... done
node2... done
node1... done
```

## Linpack Profiler Tool

High Performance Linpack (HPL) achieves optimum performance when utilising the maximum amount of available memory, 80% in the case of the Aerin Cluster. But these benchmarks can take a considerable amount of time to run. Because of this it is difficult to determine optimum HPL paramters whenever the configuration/setup of the cluster changes. For example, when the Linux kernel is recompiled.

To address this problem, this tool runs an HPL benchmark for all values of `NB` between 32 and 256 using only 20% of memory. From the results of these benchmarks, which run relatively quickly, it is possible to determine the optimum values for `N`, `NB`, `P` and `Q` for benchmark runs using 80% of memory.

This script populates a `HPL.dat` file, from a template within the script, with all possible combinations of `N`, `NB`, `P` and `Q`, and then executes `mpirun ... xhpl` with the appropriate options. The resulting `HPL.out` file is renamed accordingly to reflect the parameters the `N`, `NB`, `P` and `Q` used, e.g. `HPL.out.8_node_12896_248_1_32.blis-serial`. These files can then be searched, using `grep` for example, to determine the highest performance benchmark run and extract the corresponding HPL parameters.

Note: At the moment this tool is specific to the Aerin Cluster, the number of nodes and amount of memory are hard coded into the tool. It would be relatively straight forward to generalise the tool with additional command line parameters.

Usage:
```console
$ ~/picluster/tools/linpack-profiler {openblas-serial|operblas-openmp|blis-serial|blis-openmp}
```

Script:
```bash
#!/usr/bin/bash

if [ -z $1 ] || ([ $1 != "openblas-serial" ] && [ $1 != "blis-serial" ] && [ $1 != "openblas-openmp" ] && [ $1 != "blis-openmp" ])
then
        echo "Usage: linpack-profiler {openblas-serial|blis-serial|openblas-openmp|blis-openmp}"
        exit
fi

HPL_DAT=$(cat <<'END'
HPLinpack benchmark input file
Innovative Computing Laboratory, University of Tennessee
HPL.out      output file name (if any)
0            device out (6=stdout,7=stderr,file)
1            # of problems sizes (N)
%d           Ns
1            # of NBs
%d           NBs
0            PMAP process mapping (0=Row-,1=Column-major)
1            # of process grids (P x Q)
%d           Ps
%d           Qs
16.0         threshold
1            # of panel fact
1            PFACTs (0=left, 1=Crout, 2=Right)
2            # of recursive stopping criterium
4 8          NBMINs (>= 1)
1            # of panels in recursion
2            NDIVs
1            # of recursive panel fact.
2            RFACTs (0=left, 1=Crout, 2=Right)
2            # of broadcast
1 3          BCASTs (0=1rg,1=1rM,2=2rg,3=2rM,4=Lng,5=LnM)
2            # of lookahead depth
0 1          DEPTHs (>=0)
2            SWAP (0=bin-exch,1=long,2=mix)
%d           swapping threshold
0            L1 in (0=transposed,1=no-transposed) form
0            U  in (0=transposed,1=no-transposed) form
1            Equilibration (0=no,1=yes)
8            memory alignment in double (> 0)
END
)

~/picluster/tools/libblas-set $1

MEMORY_PERCENT=0.20

for NB in `seq 32 8 256`
do
        N=$(echo "(($MEMORY_PERCENT*sqrt(8*4*1024^3/8))/$NB)*$NB" | bc)

        if [ $1 == "openblas-serial" ] || [ $1 == "blis-serial" ]
        then
                for P in 1 2 4
                do
                        Q=$(echo "32/$P" | bc)
                        printf "$HPL_DAT" $N $NB $P $Q $NB > HPL.dat
                        mpirun --bind-to core -host node1:4,node2:4,node3:4,node4:4,node5:4,node6:4,node7:4,node8:4 -np 32 ~/picluster/hpl/hpl-2.3/bin/picluster/xhpl
                        mv HPL.out HPL.out.8_node\_$N\_$NB\_$P\_$Q.$1
                done
        fi

        if [ $1 == "openblas-openmp" ] || [ $1 == "blis-openmp" ]
        then
                for P in 1 2
                do
                        Q=$(echo "8/$P" | bc)
                        printf "$HPL_DAT" $N $NB $P $Q $NB > HPL.dat
                        mpirun --bind-to socket -host node1:1,node2:1,node3:1,node4:1,node5:1,node6:1,node7:1,node8:1 -np 8 -x OMP_NUM_THREADS=4 ~/picluster/hpl/hpl-2.3/bin/picluster/xhpl
                        mv HPL.out HPL.out.8_node\_$N\_$NB\_$P\_$Q.$1
                done
        fi

        chmod 444 HPL.out.*
done
```


## Interrupt Coalescing Tool

This tool shows the current `Adaptive RX` interrupt coalescing state, or turns it `on` or `off`, as specified by the single parameter for `node1` to `node8`. 

Usage:
```console
$ ~/picluster/tools/interrupt-coalescing {show|on|off}
```

Script:
```bash
#!/usr/bin/bash
  
NODES=8

if [ -z $1 ] || ([ $1 != "show" ] && [ $1 != "on" ] && [ $1 != "off" ])
then
        echo "Usage: interrupt-coalescing {show|on|off}"
        exit
fi


for (( i=$NODES; i>0; i-- ))
do
        case $1 in
                "show")
                        printf "node$i... "
                        ssh node$i sudo ethtool --show-coalesce eth0 | grep "Adaptive"
                        ;;
                "on")
                        printf "node$i... "
                        ssh node$i sudo ethtool --coalesce eth0 adaptive-rx on
                        printf "done\n"
                        ;;
                "off")
                        printf "node$i... "
                        ssh node$i sudo ethtool --coalesce eth0 adaptive-rx off
                        printf "done\n"
                        ;;
        esac
done
```

Sample usage:

```console
$ ~/picluster/tools/interrupt-coalescing show
node8... Adaptive RX: off  TX: off
node7... Adaptive RX: off  TX: off
node6... Adaptive RX: off  TX: off
node5... Adaptive RX: off  TX: off
node4... Adaptive RX: off  TX: off
node3... Adaptive RX: off  TX: off
node2... Adaptive RX: off  TX: off
node1... Adaptive RX: off  TX: off
```
```console
$ ~/picluster/tools/interrupt-coalescing on
node8... done
node7... done
node6... done
node5... done
node4... done
node3... done
node2... done
node1... done
```
```console
$ ~/picluster/tools/interrupt-coalescing show
node8... Adaptive RX: on  TX: off
node7... Adaptive RX: on  TX: off
node6... Adaptive RX: on  TX: off
node5... Adaptive RX: on  TX: off
node4... Adaptive RX: on  TX: off
node3... Adaptive RX: on  TX: off
node2... Adaptive RX: on  TX: off
node1... Adaptive RX: on  TX: off
```

## Receive Packet Steering Tool

This tool shows the current Receive Packet Steering (RPS) state of receive queue `rx-0` on `node1` to `node8`, or turns RPS `on` or `off`, as specified by the single parameter.

The RPS state of receive queue `rx-0` is the value of:

```console
/sys/class/net/eth0/queues/rx-0/rps_cpus
```

The RPS state is indicated as a *bit field* where each bit indicates a processor core. For example:

- `0001` interrupts to be routed to core #1
- `0010` interrupts to be routed to core #2
- `0100` interrupts to be routed to core #3
- `1000` interrupts to be routed to core #4
- `1111` interrupts to be routed to all 4 cores

This tool shows and sets the RPS state as either `0` (off) or `f` (on for all 4 cores), where `f` is the hexadecimal representation of `1111`. 
 
Usage:
```console
$ ~/picluster/tools/receive-packet-steering {show|on|off}
```

Script:
```bash
#!/usr/bin/bash
  
NODES=8

if [ -z $1 ] || ([ $1 != "show" ] && [ $1 != "on" ] && [ $1 != "off" ])
then
        echo "Usage: receive-packet-steering {show|on|off}"
        exit
fi


for (( i=$NODES; i>0; i-- ))
do
        case $1 in
                "show")
                        printf "node$i... "
                        ssh node$i cat /sys/class/net/eth0/queues/rx-0/rps_cpus
                        ;;
                "on")
                        printf "node$i... "
                        ssh node$i 'echo f | sudo tee /sys/class/net/eth0/queues/rx-0/rps_cpus'
                        ;;
                "off")
                        printf "node$i... "
                        ssh node$i 'echo 0 | sudo tee /sys/class/net/eth0/queues/rx-0/rps_cpus'
                        ;;
        esac
done
```

Sample usage:

```console
$ ~/picluster/tools/receive-packet-steering show
node8... 0
node7... 0
node6... 0
node5... 0
node4... 0
node3... 0
node2... 0
node1... 0
```
```console
$ ~/picluster/tools/receive-packet-steering on
node8... f
node7... f
node6... f
node5... f
node4... f
node3... f
node2... f
node1... f
```
```console
$ ~/picluster/tools/receive-packet-steering off
node8... 0
node7... 0
node6... 0
node5... 0
node4... 0
node3... 0
node2... 0
node1... 0
```

## Receive Flow Steering Tool

This tool shows the current Receive Flow Steering (RFS) state of receive queue `rx-0` on `node1` to `node8`, or turns RFS `on` or `off`, as specified by the single parameter. 

The RFS state of receive queue `rx-0` is the values of:

```console
/proc/sys/net/core/rps_sock_flow_entries
```
and
```console
/sys/class/net/eth0/queues/rx-0/rps_flow_cnt
```

The Linux Kernel document *Scaling in the Linux Network Stack* suggests a value of `32768` for both.

Usage:
```console
$ ~/picluster/tools/receive-flow-steering {show|on|off}
```

Script:
```bash
#!/usr/bin/bash
  
NODES=8

if [ -z $1 ] || ([ $1 != "show" ] && [ $1 != "on" ] && [ $1 != "off" ])
then
        echo "Usage: receive-flow-steering {show|on|off}"
        exit
fi


ENTRIES=32768

for (( i=$NODES; i>0; i-- ))
do
        case $1 in
                "show")
                        printf "node$i... "
                        ssh node$i cat /proc/sys/net/core/rps_sock_flow_entries | tr -d '\n'
                        printf " "
                        ssh node$i cat /sys/class/net/eth0/queues/rx-0/rps_flow_cnt
                        ;;
                "on")
                        printf "node$i... "
                        ssh node$i "echo $ENTRIES | sudo tee /proc/sys/net/core/rps_sock_flow_entries" | tr -d '\n'
                        printf " "
                        ssh node$i "echo $ENTRIES | sudo tee /sys/class/net/eth0/queues/rx-0/rps_flow_cnt"
                        ;;
                "off")
                        printf "node$i... "
                        ssh node$i "echo 0 | sudo tee /proc/sys/net/core/rps_sock_flow_entries" | tr -d '\n'
                        printf " "
                        ssh node$i "echo 0 | sudo tee /sys/class/net/eth0/queues/rx-0/rps_flow_cnt"
                        ;;
        esac
done
```

Sample usage:
```console
$ ~/picluster/tools/receive-flow-steering show
node8... 0 0
node7... 0 0
node6... 0 0
node5... 0 0
node4... 0 0
node3... 0 0
node2... 0 0
node1... 0 0
```
```console
$ ~/picluster/tools/receive-flow-steering on
node8... 32768 32768
node7... 32768 32768
node6... 32768 32768
node5... 32768 32768
node4... 32768 32768
node3... 32768 32768
node2... 32768 32768
node1... 32768 32768
```
```console
$ ~/picluster/tools/receive-flow-steering off
node8... 0 0
node7... 0 0
node6... 0 0
node5... 0 0
node4... 0 0
node3... 0 0
node2... 0 0
node1... 0 0
```