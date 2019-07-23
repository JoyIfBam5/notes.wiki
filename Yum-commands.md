* List repositories
```
$ yum repolist
$ yum repolist enabled
$ yum repolist disabled
$ yum repolist all
```
* Enable, disable repositories
```
$ sudo yum-config-manager --enable <reponame>
$ sudo yum-config-manager --disable <reponame>
```
* List repository content
```
# yum --disablerepo="*" --enablerepo="centos-sclo-rh" list available|less
# yum --disablerepo="*" --enablerepo="centos-sclo-sclo" list available|less
```
* List a package content from repository
```
$ repoquery -l devtoolset-7-gcc.x86_64
$ repoquery -l devtoolset-7-gcc-c++.x86_64
```
* Show a location where the package could be downloaded from.
```
$ repoquery --location cmake
...
http://mirror.math.princeton.edu/pub/fedora/linux/releases/30/Everything/x86_64/os/Packages/c/cmake-3.14.2-1.fc30.i686.rpm
...
```
* Install debugingo packages
```
# yum-config-manager --enable base-debuginfo
# debuginfo-install glibc
```