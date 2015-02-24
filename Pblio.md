# Pblio

## Table of Contents
* [Introduction](#introduction)
    * [Application Storage Units](#application-storage-units)
    * [Business Scaling Units](#business-scaling-units)
* [Usage Guide](#usage-guide)
    * [Quick Start](#quick-start)
    * [Running The Benchmark](#running-the-benchmark)
* [Help Screen](#help-screen)

## Introduction
[The Storage Performance Council](http://www.storageperformance.org/) created a benchmark which uses a synthetic
[OLTP](http://en.wikipedia.org/wiki/Online_transaction_processing) workload to stress storage systems. This benchmark is used by many storage
vendors to determine the maximum number of IOPS their systems can manage before
having a mean response latency of 30 milliseconds or greater.

More information and storage system tests results can be found [SPC1 Results](http://www.storageperformance.org/results/benchmark_results_spc1_active).

NetApp created an open source version of the SPC-1C workload generator and
published a [paper](http://ieeexplore.ieee.org/xpl/login.jsp?tp=&arnumber=1526014&url=http%3A%2F%2Fieeexplore.ieee.org%2Fxpls%2Fabs_all.jsp%3Farnumber%3D1526014) describing its architecture. The sources from NetApp
only describe where, when, and how much data should be written, but it needs
an IO generator to actually send and receive data from the storage devices.

Pblio uses the NetApp open source SPC workload generator as the basis for its
benchmark.

### Application Storage Units
Pblio requires the storage system to be logically divided into three
application storage units (ASUs). Each ASU has different I/O characteristics and
requirements. ASU1, called _Data Store_, must be 45% of the total storage and
will be used for read and write I/O. ASU2, called the _User Store_, must also be
45% of the total storage and will be used for read and write I/O. ASU3, called
_Log_, must be 10% of the total storage and will only be used for sequential
writes. Each ASU can be composed of a single or multiple files or raw devices.
For simplicity, if any of the objects are larger than needed, pblio will
automatically adjust the usable storage size of each object so as to comply
with the ASU size requirements.

### Business Scaling Units
Business scaling units (BSUs), where every BSU equals 50 IOPS, are used by
pblio to determine how many IOPS to expect from the storage system. Pblio will
use this value to test if the storage system can handle the requested number of
IOPS with a total latency of less than 30 ms.

## Usage Guide

### Quick Start

Sometimes the best way to learn is by trying it out. First you need to download
pblio from [Pblcache Releases](https://github.com/pblcache/pblcache/releases). There are no dependencies (thanks to Go!).

First you will be using pblio without using pblcache.  Pblio can be run with or without pblcache.  

Create a file for each ASU. In the example below, you will create `file1` and`file2` to
be 45MB as they are 45% of the total storage. `file3` is set to 10MB or 10% of
total size.

```
$ fallocate -l 45MiB file1
$ fallocate -l 45MiB file2
$ fallocate -l 10MiB file3
```

Once the files are created, you can then run pblio:

```
$ ./pblio -asu1=file1 -asu2=file2 -asu3=file3 \
          -runlen=30 -bsu=2
-----
pblio
-----
Cache   : None
ASU1    : 0.04 GB
ASU2    : 0.04 GB
ASU3    : 0.01 GB
BSUs    : 2
Contexts: 1
Run time: 30 s
-----
Avg IOPS:98.63  Avg Latency:0.2895 ms
```

From the output above, the benchmark will run for 30 seconds. The value of BSU was
set to 2, therefore 100 IOPS will be requested from the storage system, and the average total latency for
was found to be 289.5 microseconds.

Pblio also supports multiple devices per ASU.  Here is an example of using pblio with 12 raw disks:

```
$ ./pblio -asu1=/dev/sdb,/dev/sdc,/dev/sdd,/dev/sde \
          -asu2=/dev/sdf,/dev/sdg,/dev/sdh,/dev/sdi \
          -asu3=/dev/sdj,/dev/sdk,/dev/sdl,/dev/sdm \
          -runlen=30 -bsu=2
...
```

> NOTE: pblio will write to the devices given which will overwrite any saved data on the device.

#### Enabling pblcache in pblio
Now, we can create another example run, but this time with the pblcache enabled.

```
$ fallocate -l 10MiB mycache
$ ./pblio -asu1=file1 -asu2=file2 -asu3=file3 \
          -runlen=30 -bsu=2 -cache=mycache
-----
pblio
-----
Cache   : mycache (New)
C Size  : 0.01 GB
ASU1    : 0.04 GB
ASU2    : 0.04 GB
ASU3    : 0.01 GB
BSUs    : 2
Contexts: 1
Run time: 30 s
-----
Avg IOPS:98.63  Avg Latency:0.2573 ms                        

Read Hit Rate: 0.4457
Invalidate Hit Rate: 0.6764
Read hits: 1120
Invalidate hits: 347
Reads: 2513
Insertions: 1906
Evictions: 0
Invalidations: 513
== Log Information ==
Ram Hit Rate: 1.0000
Ram Hits: 1120
Buffer Hit Rate: 0.0000
Buffer Hits: 0
Storage Hits: 0
Wraps: 1
Segments Skipped: 0
Mean Read Latency: 0.00 usec
Mean Segment Read Latency: 4396.77 usec
Mean Write Latency: 1162.58 usec
```

When the run finishes, it the final statistics are shown. A file called (by
default) `cache.pbl` is created which holds the cache metadata.  Running pblio
again will notice that `cache.pbl` is there and load it:

```
$ ./pblio.go -asu1=file1 -asu2=file2 -asu3=file3 \
             -runlen=30 -bsu=2 -cache=mycache
-----
pblio
-----
Cache   : mycache (Loaded)
C Size  : 0.01 GB
ASU1    : 0.04 GB
ASU2    : 0.04 GB
ASU3    : 0.01 GB
BSUs    : 2
Contexts: 1
Run time: 30 s
-----
Avg IOPS:98.64  Avg Latency:3.6283 ms                        

Read Hit Rate: 1.0000
Invalidate Hit Rate: 1.0000
Read hits: 2513
Invalidate hits: 513
Reads: 2513
Insertions: 513
Evictions: 0
Invalidations: 513
== Log Information ==
Ram Hit Rate: 1.0000
Ram Hits: 2513
Buffer Hit Rate: 0.0000
Buffer Hits: 0
Storage Hits: 0
Wraps: 1
Segments Skipped: 0
Mean Read Latency: 0.00 usec
Mean Segment Read Latency: 24755.33 usec
Mean Write Latency: 1174.28 usec
```

#### Statistics
Pblio saves benchmark data in a file (default `pblio.data`) as JSON format. You can use the file `pblioplot.py` located in `apps/pblio` to create graphs using [RRDtool](http://oss.oetiker.ch/rrdtool/) as follows:

> NOTE: You will need to install `rrdtool` to use `pblioplot.py`

```
$ ./pblioplot.py pblio.data
```

Where `pblio.data` is the statistics file created by the pblio benchmark.  You may need to adjust `pblioplot.py` if you have changed the _dataperiod_ time in `pblio`.

Here are some sample graphs for a 24-hour benchmark run:

![total_latency](images/sample_tlat.png)
![readhit](images/sample_readhit.png)

## Running The Benchmark
To run pblio you will need to plan out how you will be benchmarking your storage system.  It is normally a good idea to set each of the ASUs be on different devices, especially ASU3, since it will only be receiving writes.

Once you have configured your storage system and are ready to run pblio, you should run pblio against your storage system as long as needed to warmup the storage cache.  You may want to use a BSU value of 10 and adjust accordingly. In my runs, I needed to run pblio for 24 hours to warmup pblcache before starting to test for IOPS capacity.

After you are satisfied that the system has been warmed up, you can now start testing.  Starting at BSU=1, run pblio against your system for 10 minutes.  Repeat, increasing BSU by one each time, until the latency is greater than 30 ms.  The value of BSU which causes the storage system to have a total latency larger than 30 ms is the maximum number of IOPS maintained for your system for this workload.

## Help Screen

```
$ ./pblio -help
Usage of pblio:
  -asu1="": 
    ASU1 - Data Store. Comma separated list of devices
  -asu2="": 
    ASU2 - User Store. Comma separated list of devices
  -asu3="": 
    ASU3 - Log. Comma separated list of devices
  -bsu=50: 
    Number of BSUs (Business Scaling Units).
    Each BSU requires 50 IOPs from the back end storage
  -cache="": 
    Cache device
  -cachemeta="cache.pbl": 
    Persistent cache metadata location
  -cpuprofile=false: 
    Create a Go cpu profile for analysis
  -data="pblio.data": 
    Stats file
  -dataperiod=60: 
    Number of seconds per data collected and saved in the stats file
  -directio=true: 
    Use O_DIRECT on ASU files
  -runlen=300: 
    Benchmark run time length in seconds
exit status 2

```
