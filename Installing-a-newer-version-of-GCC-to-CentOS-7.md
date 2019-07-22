* CentOS 7 default C++ version
```
$ g++ -dM -E -x c++ /dev/null | grep __cplusplus
#define __cplusplus 199711L
```
* Install newer version of GCC
```
$ sudo yum-config-manager --enable centos-sclo-rh
$ sudo yum install devtoolset-7-gcc devtoolset-7-gcc-c++ \
devtoolset-7-libstdc++-devel devtoolset-7-binutils devtoolset-7-runtime
```
* New GCC-toolset will be installed in /opt and to use it you need to switch to new GCC
```
$ scl enable devtoolset-7 bash
$ g++ -dM -E -x c++ /dev/null | grep __cplusplus
#define __cplusplus 201402L
```