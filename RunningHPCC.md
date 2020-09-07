# Running HPC Challenge (HPCC)

HPCC is run in the same manner as HPL. An input file `hpccinf.txt` is created, which is of same format as `HPL.dat`, but may contain additional problem sizes and block sizes for the `PTRANS` benchmark.

HPCC is run using a single-threaded serial BLAS library as follows, in this case using 2 nodes with 4 cores/slots:

```console
$ mpirun --bind-to core -host node1:4,node2:4 -np 8 hpcc
```

HPCC is run using a multi-threaded OpenMP BLAS library as follows, again, in this case using 2 nodes with 4 cores/slots:

```console
$ mpirun --bind-to socket -host node1:1,node2:1 -np 2 -x OMP_NUM_THREADS=4 hpcc
\end{lstlisting}
```

The benchmark results are placed in an output file `hpccoutf.txt`.  

For this project each benchmark `hpccoutf.txt` file was renamed to reflect the `N`, `NB`, `P` and `Q` parameters used, and also the BLAS library used. For example:

```console
$ mv hpccoutf.txt hpccoutf.txt.8_node_52400_200_1_8_2_4.blis_openmp
```
