# Rebuild BLIS


%
% SUB SUB SECTION
%
\subsubsection{Rebuild BLIS}





```
$ ssh node1
$ mkdir -p picluster/build/blis
$ cd picluster/build/blis
$ apt-get source blis
$ sudo apt-get build-dep blis
$ cd blis-0.6.1
```
