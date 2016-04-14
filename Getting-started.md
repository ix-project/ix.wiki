## Overview

IX a protected dataplane operating system project from Stanford and EPFL. It provides event-driven applications with:
* low-latency (including at the tail)
* high-throughput
* efficient use of resources (to support workload consolidation and energy proportionality)

IX is licensed under an MIT-style license.  See LICENSE.

## Requirements

IX requires Intel DPDK and a compatible Intel NIC. Current supported NICs : 
- Intel 82599
- Intel X520
- Intel X540

For more details, check the [requirements page](https://github.com/ix-project/ix/wiki/Requirements) 

## Setup IX

There is currently no binary distribution of IX. You will therefore have to compile it from source. Additionally, you will need to fetch and compile the source dependencies. The following instructions explain the process of deploying IX in your environment :
 
1. fetch the dependencies:
   ```
   ./deps/fetch-deps.sh
   ```

2. build the dependecies:
   ```
   make -sj64 -C deps/dune kern libdune
   make -sj64 -C deps/pcidma
   make -sj64 -C deps/dpdk config T=x86_64-native-linuxapp-gcc
   make -sj64 -C deps/dpdk

   ```

3. build IX:
   ```
   sudo apt-get install libconfig-dev libnuma-dev
   make -sj64
   ```

4. run the IX TCP echo server to see if it works. (For a more detailed explanation, or if you experience issues, see the [[running IX]] page):
   ```
   cp ix.conf.sample ix.conf
   # modify at least host_addr, gateway_addr, devices, and cpu
   sudo sh -c 'for i in /sys/devices/system/node/node*/hugepages/hugepages-2048kB/nr_hugepages; do echo 4096 > $i; done'
   sudo modprobe -r ixgbe
   sudo insmod deps/dune/kern/dune.ko
   sudo insmod deps/pcidma/pcidma.ko
   sudo ./dp/ix -- ./apps/echoserver 4
   ```

   Then, try from another computer:
   ```
   echo 123 | nc -vv 192.168.21.1 1234
   ```