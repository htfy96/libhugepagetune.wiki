Use [PARSEC](https://parsec.cs.princeton.edu/) benchmark suite from Princeton, which is a widely-used benchmark library.

Specifically, we use the *canneal - Simulated cache-aware annealing to optimize routing cost of a chip design* test case on sim-large testset, compiled by gcc.

## How to repeat our results
- Use Ubuntu 18.04 and Intel(R) Xeon(R) CPU E3-1240 v6 @ 3.70GHz. Reserve enough (2048) huge pages and enough memory.
- download PARSEC 3.0 from http://parsec.cs.princeton.edu/download/3.0/parsec-3.0.tar.gz
- decompress the archive. `source set_env.sh`. `parsecmgmt -a build -c gcc -i simlarge -p canneal`.
- `tar xavf pkgs/kernels/canneal/inputs/input_simlarge.tar`
- `perf -dd pkgs/kernels/canneal/inst/amd64-linux.gcc/bin/canneal 1 15000 2000 400000.nets 128` for baseline
- `HPT_DEBUG=1 HPT_INTERVAL=200 HPT_SAMPLE_PERIOD=16384 HPT_WAKEUP_EVENTS=16384 HPT_THRESHOLD=1000 LD_PRELOAD=~/test/build/libhugepagetune.so perf stat -dd pkgs/kernels/canneal/inst/amd64-linux.gcc/bin/canneal 1 15000 2000 400000.nets 2000` for our results

Each of the last two steps should be repeated for several times and we have to omit first K results to avoid cache impact.

## Results
### Baseline
```
      22286.494327      task-clock (msec)         #    1.000 CPUs utilized
                11      context-switches          #    0.000 K/sec
                 0      cpu-migrations            #    0.000 K/sec
            37,191      page-faults               #    0.002 M/sec
    90,726,868,429      cycles                    #    4.071 GHz                      (30.72%)
    33,057,390,961      instructions              #    0.36  insn per cycle           (38.41%)
     3,838,175,902      branches                  #  172.220 M/sec                    (38.40%)
       125,463,740      branch-misses             #    3.27% of all branches          (38.42%)
     8,882,420,627      L1-dcache-loads           #  398.556 M/sec                    (38.45%)
     1,230,731,551      L1-dcache-load-misses     #   13.86% of all L1-dcache hits    (38.48%)
       529,579,867      LLC-loads                 #   23.762 M/sec                    (30.80%)
       114,047,440      LLC-load-misses           #   21.54% of all LL-cache hits     (30.80%)
   <not supported>      L1-icache-loads
         6,706,677      L1-icache-load-misses                                         (30.80%)
     8,890,792,224      dTLB-loads                #  398.932 M/sec                    (30.80%)
       358,498,676      dTLB-load-misses          #    4.03% of all dTLB cache hits   (30.80%)
           122,761      iTLB-loads                #    0.006 M/sec                    (30.78%)
           116,574      iTLB-load-misses          #   94.96% of all iTLB cache hits   (30.75%)

      22.287033505 seconds time elapsed
```

### Our results
```
time HPT_DEBUG=1 HPT_INTERVAL=200 HPT_SAMPLE_PERIOD=16384 HPT_WAKEUP_EVENTS=16384 HPT_THRESHOLD=1000 LD_PRELOAD=~/test/build/libhugepagetune.so perf stat -dd pkgs/kernels/canneal/inst/amd64-linux.gcc/bin/canneal 1 15000 2000 400000.nets 2000

 Performance counter stats for 'pkgs/kernels/canneal/inst/amd64-linux.gcc/bin/canneal 1 15000 2000 400000.nets 2000':

      22239.762342      task-clock (msec)         #    1.009 CPUs utilized
               664      context-switches          #    0.030 K/sec
                19      cpu-migrations            #    0.001 K/sec
            38,615      page-faults               #    0.002 M/sec
    89,886,848,402      cycles                    #    4.042 GHz                      (23.60%)
    33,873,739,245      instructions              #    0.38  insn per cycle           (29.68%)
     4,044,935,889      branches                  #  181.879 M/sec                    (29.84%)
       128,636,592      branch-misses             #    3.18% of all branches          (29.90%)
     9,155,119,526      L1-dcache-loads           #  411.655 M/sec                    (29.92%)
     1,186,075,814      L1-dcache-load-misses     #   12.96% of all L1-dcache hits    (29.93%)
       510,165,622      LLC-loads                 #   22.939 M/sec                    (23.72%)
       113,631,067      LLC-load-misses           #   22.27% of all LL-cache hits     (23.68%)
   <not supported>      L1-icache-loads
        23,325,627      L1-icache-load-misses                                         (23.64%)
     9,139,464,248      dTLB-loads                #  410.952 M/sec                    (23.61%)
       304,637,181      dTLB-load-misses          #    3.33% of all dTLB cache hits   (23.58%)
           405,858      iTLB-loads                #    0.018 M/sec                    (23.55%)
           124,403      iTLB-load-misses          #   30.65% of all iTLB cache hits   (23.59%)

      22.052064194 seconds time elapsed


real    0m22.130s
user    0m22.093s
sys     0m0.231s
```