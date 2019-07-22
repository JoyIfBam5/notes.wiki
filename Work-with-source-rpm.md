* Install yum tools
```
$ sudo yum install yum-utils rpm-build
```
* Enable source repos
```
$ sudo yum-config-manager --enable updates-source
$ sudo yum-config-manager --enable extras-source
```
* List enabled repos
```
$ yum repolist
```
* Download glibc source rpm
```
$ yumdownloader --source glibc
```
* Install glibc source rpm
```
$ rpm -ivh ./glibc-2.17-260.el7_6.6.src.rpm
```
* Install build dependencies for glibc
```
$ sudo yum-builddep glibc
```
* Prepare sources of glibc: apply patches, etc
```
$ cd $HOME/rpmbuild/SPECS
$ rpmbuild -bp glibc.spec
```
* Work with the sources
```
$ cd ../BUILD/glibc-2.17-c758a686/
```
* Rebuild glibc.rpm from the sources.
```
$ cd $HOME/rpmbuild/SPECS
$ rpmbuild -ba glibc.spec
```