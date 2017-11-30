## This page is to collate possible running options/command line options for various mining setups

* Note that what might work well for one person may not for another.....

## Ordroid XU4 (and probably MC1/HC1)
### By Tweekzilla: VRM: VDVszmAUZRWthfXXkKsR19m6ucFfzy4MC9

First bash - I'm sure there's better setups than this out there.

This requires fireworms cpuminer and a hugepages enabled kernel (I used 4.14)

First set Number of HugePages to 774 (not 776!)

```
echo 774 > /proc/sys/vm/nr_hugepages
```

I needed a little bit of swap to prevent running out of memory for normal operations so I did:

```
sudo fallocate -l 100M /var/swapfile
sudo chmod 600 /var/swapfile
sudo mkswap /var/swapfile
sudo swapon /var/swapfile
```

Next setup to run 3x3way, 3x1way using HugePages and 2x1way using normal memory (The code will do this for you)

```
./cpuminer --randomize -t 3 -1 5 --cpu-affinity-stride 1 --cpu-affinity-default-index 5 --cpu-affinity-oneway-index 0 --show-diff -D -o {YOUR POOL STUFF HERE}
```
To explain what this does is setup a 3-way on cpu's 5,6,7 followed by a 1-way on 0, 1, 2 using HugePages.  It then tries to allocate HUGEPAGES for cpu's 3+4 but fails and falls back to standard malloc.  I have the debug stuff on and randomize but you don't have to.

This gives at 1.9GHz a hash rate of ~522H/m using Stratum.  YMMV....

Finally swing some VRM fireworms way for his code...