### prerequisites
install intel mkl as explained [here](https://github.com/jinserk/pytorch-asr/wiki/Compose-a-Slurm-Cluster-on-CentOS7#intel-mkl)

### install tools
```
$ cd tools
$ make
```

### compile src

```
$ cd src
$ ./configure --shared --use-cuda --mathlib=MKL --threaded-math=yes --mkl-root=/opt/intel/mkl --mkl-threading=tbb --omp-libdir=/opt/intel/tbb/lib/intel64/gcc4.7
$ make -j 40
```