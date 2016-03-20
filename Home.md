##Experimental setup
All the experiments were conducted on a MacBook Pro, with 16GB Memory, Intel Core i7 2.5GHz (4 cores), 256 KB L2 Cache (per Core), 6 MB L3 Cache. For each algorithm, it runs on the same datasets, which are generated randomly. In the experiments, I only use 1 core to run the algorithms, and set the table size to 128. Repeat the experiments for 1000 times, each time it queries 1M elements.

##Performance comparison
![](https://github.com/mengxiang0811/GSoC15-perfect-hashing/blob/master/hash_performance.png)

Here, I expect dynamic perfect hashing is slower than Cuckoo hashing, since for each lookup, it must do hash functions twice, while cuckoo hashing needs at most twice.
