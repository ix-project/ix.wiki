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

## Setup and run IX

There is currently no binary distribution of IX. You will therefore have to compile it from source. Additionally, you will need to fetch and compile the source dependencies. The following instructions explain the process of deploying IX in your environment. These instructions make the following assumptions : 
- You are using an Intel 82599 NIC. In case you are using one of the other compatible cards, make the necessary adjustments to the steps below.
- You have another readily available NIC that you use for accessing your machine, so that you can safely remove the ixgbe driver from the Kernel. If this is not the case, you can [try using VFs to multiplex your NIC](#running-ix-on-a-virtual-function-device):
 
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

4. Set up the environment. (For a more detailed explanation, or if you experience issues, see the [[running IX]] page):
   ```
   cp ix.conf.sample ix.conf
   # modify at least host_addr, gateway_addr, devices, and cpu
   sudo sh -c 'for i in /sys/devices/system/node/node*/hugepages/hugepages-2048kB/nr_hugepages; do echo 4096 > $i; done'
   sudo modprobe -r ixgbe # or you NIC-equivalent driver (e.g. 'i40e', etc)
   sudo insmod deps/dune/kern/dune.ko
   sudo insmod deps/pcidma/pcidma.ko
   ```
   
   **Note** that you we now automate the above steps using the `make_env` automation tool :
   ```
   ./tools/make_env ix --dune deps/dunde --pcidma deps/pcidma $IFACE
   ``` 

   where `--dune` sets the path to the compiled dune kernel module from step 3 above, and `--pcidma` to the compiled pcidma module respectively and `$IFACE` is the interface name. Don't forget to edit `tools/ix.conf` so that it matches your hardware configuration (See the corresponding  [[wiki page|Running-IX#automation]] for detailed info.

5.  run the IX TCP echo server and check that it works. Make sure that at least the "Device" field in ix.conf matches your hardware setup :
   ```
   sudo ./dp/ix -- ./apps/echoserver 4
   ```

   Then, try from another host:
   ```
   echo 123 | nc -vv 192.168.21.1 1234
   ```

## Running IX on a Virtual Function device 

the above instructions assume that you run IX on your IX-compatible NIC while using another NIC for maintenance (remember that you have to remove the driver (in this instance intel `ixgbe`) meaning the NIC is now not available for standard userspace applications such as ssh). For this reason, IX is compatible with Virtual Functions on SR-IOV capable multiport network cards. The following instructions explain the process of deploying IX in your environment using VFs. For the sake of simplicity, the following instructions assume an Intel 82599 NIC. In case you are using one of the other compatible cards, make the necessary adjustments to the steps below :

1. follow steps 1-3. Make sure make the corresponding adjustments (driver) to suit your network card.

2. get your device PCI address then bring up one (or more) Virtual Function(s) on it:
   ```
   modprobe ixgbe # make sure your device driver is loaded. adjust this to your configuration.
   PCI_DEVICE="$(basename "$(readlink "/sys/class/net/$IFACE/device")")"
   echo 1 > "/sys/bus/pci/devices/$PCI_DEVICE/sriov_numvfs"
   sudo ifconfig $VIRTUAL_IFACE 192.168.1.100
   modprobe -r ixgbevf # adjust this to match your configuration.
   ```

   where `$IFACE` is the logical name assigned to your IX-compatible network device (e.g. `eth3`), and `$VIRTUAL_IFACE` is the logical name assigned to the VF. You can also get the PCI address of your device using `lspci | grep -i eth`. For a more detailed explanation, see the corresponding [[wiki page|running-ix#virtual-functions]].

  **Note** that we now automate the above steps using the `host_configure` automation tool :
   ```
   ./tools/make_env ix --dune deps/dunde/kern --pcidma deps/pcidma -v $IFACE
   ``` 
    Don't forget to edit `tools/ix.conf` so that it matches your hardware configuration (See the corresponding  [[wiki page|Running-IX#automation]] for detailed info.

3. Try running IX on the newly created VF device. Make sure that the "Device" field in `ix.conf` matches your VF PCI address (try `lspci | grep -i eth` and look for the virtual adapter) :
   ```
   sudo ./dp/ix -- ./apps/echoserver 4
   ```

   Then, try from another host:
   ```
   echo 123 | nc -vv 192.168.21.1 1234
   ```
