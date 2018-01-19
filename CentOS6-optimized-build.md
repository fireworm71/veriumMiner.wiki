Hi,
As i'm a CentOS user, i'll detail here the needed steps to build an optimized version of the miner:

### 1) Repositories
You will need EPEL(which provides jansson )  and Devtoolset-7 ( which provides GCC 7.2):

yum install centos-release-scl

yum install epel-release

### 2) Dependencies:

yum groupinstall "Development Tools"

yum install jansson jansson-devel curl-devel openssl-devel

yum install devtoolset-7

### 3) Build:

git clone https://github.com/fireworm71/veriumMiner

cd veriumMiner

scl enable devtoolset-7 bash

./build.sh


### BONUS (untried yet)
you can install a recent kernel from http://elrepo.org/tiki/tiki-index.php in order to benefit from HugePages support