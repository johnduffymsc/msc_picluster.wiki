# Running HP Conjugate Gradients (HPCG)

In a similar manner to HPL and HPCC, HPCG uses an input file `hpcg.dat` for benchmark run configuration.

The format of `hpcg.dat` with default parameter values is:

```console
HPCG benchmark input file
Sandia National Laboratories; University of Tennessee, Knoxville
104 104 104
60
```

Lines 1 and 2 are comments, line 3 specifies the 3 dimensions of the 3D problem size, and line 4 specifies the run time in seconds. The problem size is per MPI process. For benchmark runs to be submitted for official performance ranking the problem size memory usage must exceed 25% of available memory and the run time must exceed 30 minutes (1800 seconds).

HPCG can be built in single-threaded serial and multi-threaded OpenMP versions.

For the serial version each node runs 4 `xhpcg` processes, one on each core. For the OpenMP version a single `xhpcg` process is run on each node.

The serial version of HPCG is run as follows, in this case on 2 nodes each with 4 cores:

```console
mpirun --bind-by core -host node1:4,node2:4 -np 8 xhpcg
```

The OpenMP version of HPCG is run as follows, again, in this case on 2 nodes each with 4 cores:

```console
mpirun --bind-by socket -host node1:1,node2:1 -np 2 -x OMP_NUM_THREADS=4 xhpcg
```

The output from each benchmark run is placed is an output file with a name including a timestamp, for example:

```console
HPCG-Benchmark_3.1_2020-08-30_15-00-29.txt
```
