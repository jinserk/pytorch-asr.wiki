### prerequisites
refer to [here](https://github.com/jinserk/pytorch-asr/wiki/Compose-a-Slurm-Cluster-on-CentOS7#1-install-prerequisites)

## install tools
```
$ cd tools
$ make
```

## compile src

```
$ cd src
$ ./configure --shared --use-cuda --mkl-root=/opt/intel/mkl --mkl-threading=tbb --omp-libdir=/opt/intel/tbb/lib/intel64/gcc4.7
$ make -j 40
```