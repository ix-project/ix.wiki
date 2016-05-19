## configuration 
As a user, you need to go through the following steps every time you want to run an application on IX. Because IX is an exokernel, you will need to run the whole OS from scratch for each application independently. Make sure you went through these steps thoroughly and understand what they mean. The following guide assumes you have already read and executed the [[compilation|compile IX]] steps:

1. **version** : First, check that you have the latest IX version from the IX repository. 
2. **requirements** : check that you have met the [[requirements]] to run IX.
3. **configuration** : set the [[configuration file|configuration]] according to your setup. A sample configuration file, `ix.conf.sample` , is provided. You should edit it then rename it to `ix.conf`. Upon running, IX will look for this file and abort if it cannot find it.
4. **memory** : The dataplane manages its own virtual address translations, supported through nested paging. In contrast to contemporary OSes, it uses exclusively large pages (2MB). We favor large pages due to their reduced address translation overhead and the relative abundance of physical memory resources in modern servers. We deliberately chose not to support swappable memory in order to avoid adding performance variability. Fortunately, hugetlbpage support is built in the Linux kernel : You need to  ennable it and assign 2Gb for the node on which IX is running using `echo 4096 > /sys/devices/system/node/node<X>/hugepages/hugepages-2048/nr_hugepages` where `<X>` is the CPU node ID assigned to IX in the [[config file|configuration]]. Note that you can also ennable it for all nodes with `sudo sh -c 'for i in /sys/devices/system/node/node*/hugepages/hugepages-2048kB/nr_hugepages; do echo 4096 > $i; done'`
5. **prepare kernel (1)** : Because the application in the container will use the IX network stack, you need to make sure you unload the kernel network stack for the Intel devices on which we will run IX. For this, we unload the intel driver before running ix : `sudo modprobe -r ixgbe`. This step is mendatory as IX will not be able to get a lock on the network device otherwise.
6. **prepare kernel (2)** Additionnaly, we use [[dune|https://github.com/ix-project/dune]] to access the Hardware from the virtual machine. Assuming you followed the compilation steps, you should have both the dune kernel module and the dune library ready to use under `/deps/dune`. To load the dune kernel module : `sudo insmod deps/dune/kern/dune.ko` 
7. **prepare kernel (3)** Additionnaly, we use a custom [[pcidma|https://github.com/ix-project/pcidma]] PCI device driver to make sure that DMA will be disabled when the program terminates. : `sudo insmod deps/pcidma/pcidma.ko` 

Assuming correctly stepped through the above steps, you can run applications in IX virtual machines. See below for how to test this using the echoserver application.

### virtual functions
the above instructions assume that you run IX on your IX-compatible NIC while using another NIC for maintenance (remember that you have to remove the driver (in this instance intel ixgbe) meaning the NIC is now not available for standard userspace applications such as ssh). For this reason, IX is compatible with Virtual Functions on SR-IOV capable multiport network cards. The following instructions explain the process of deploying IX in your environment using VFs. For the sake of simplicity, the following instructions assume an Intel 82599 NIC (ixgbe driver). In case you are using one of the other compatible cards, make sure you replace any instance of `ixgbe` with the appropriate NIC driver name.

1. Run steps 1-4.
2. **turn VFs on** Get the PCI device bus address : `PCI_DEVICE="$(basename "$(readlink "/sys/class/net/$IFACE/device")")"`, then to Enable a single virtual function on the device: `echo 1 > "/sys/bus/pci/devices/$PCI_DEVICE/sriov_numvfs"`. The driver will pick this configuration option and set up the VF accordingly. You can check that your VF has effectively been set up using `lspci | grep -i eth` and looking for a "Virtual Network Device".
3. **Initialize the VF** Even though we will remove the virtual device driver in order for IX to get a lock on it, we still need to initialize the virtual device properly otherwise IX might not work as expected. In order to do this, we use the `ifconfig` tool with a dummy IP address. This ensures that the Kernel has configured the device properly and can access it subsequently. First do `ifconfig -a` to see the virtual interface name, then:  `sudo ifconfig $VIRTUAL_IFACE 192.168.1.100`. 
4. **prepare kernel (1)** : Because the application in the container will use the IX network stack, you need to make sure you unload the kernel network stack for the virtual function device on which we will run IX. For this, we unload the intel VF driver before running ix : `sudo modprobe -r ixgbevf`. This step is mendatory as IX will not be able to get a lock on the network device otherwise.

Assuming correctly stepped through the above steps, you can run applications in IX on a VF. See below for how to test this using the echoserver application.

## echoserver
Once you have gone through the general running steps above, you can run the echoserver provided with ix with:

```
sudo ./dp/ix -- ./apps/echoserver 16
```

and then from another host on the same network

```
echo "Hello World" | nc -vv <IP> <PORT>
```

you can browse the source for this application under : `./apps/echoserver.c`