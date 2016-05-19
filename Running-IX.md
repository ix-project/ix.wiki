## configuration 
As a user, you need to go through the following steps every time you want to run an application on IX. Because IX is an exokernel, you will need to run the whole OS from scratch for each application independently. Make sure you went through these steps thoroughly and understand what they mean. The following guide assumes you have already read and executed the [[compilation|compile IX]] steps:

1. **version** : First, check that you have the latest IX version from the IX repository. 
2. **requirements** : check that you have met the [[requirements]] to run IX.
3. **configuration** : set the [[configuration file|configuration]] according to your setup. A sample configuration file, `ix.conf.sample` , is provided. You should edit it then rename it to `ix.conf`. Upon running, IX will look for this file and abort if it cannot find it.
4. **memory** : The dataplane manages its own virtual address translations, supported through nested paging. In contrast to contemporary OSes, it uses exclusively large pages (2MB). We favor large pages due to their reduced address translation overhead and the relative abundance of physical memory resources in modern servers. We deliberately chose not to support swappable memory in order to avoid adding performance variability. Fortunately, hugetlbpage support is built in the Linux kernel : You need to  ennable it and assign 2Gb for the node on which IX is running using `echo 4096 > /sys/devices/system/node/node<X>/hugepages/hugepages-2048/nr_hugepages` where `<X>` is the CPU node ID assigned to IX in the [[config file|configuration]]. Note that you can also ennable it for all nodes with `sudo sh -c 'for i in /sys/devices/system/node/node*/hugepages/hugepages-2048kB/nr_hugepages; do echo 4096 > $i; done'`
5. **prepare kernel (1)** : Because the application in the container will use the IX network stack, you need to make sure you unload the kernel network stack for the Intel devices on which we will run IX. For this, we unload the intel driver before running ix : `sudo modprobe -r ixgbe`. This step is mendatory as IX will not be able to get a lock on the network device otherwise.
6. **prepare kernel (2)** Additionnaly, we use [[dune|https://github.com/ix-project/dune]] to access the Hardware from the virtual machine. Assuming you followed the compilation steps, you should have both the dune kernel module and the dune library ready to use under `/deps/dune`. To load the dune kernel module : `sudo insmod deps/dune/kern/dune.ko` 
7. **prepare kernel (3)** Additionnaly, we use a custom [[pcidma|https://github.com/ix-project/pcidma]] PCI device driver to make sure that DMA will be disabled when the program terminates. : `sudo insmod deps/pcidma/pcidma.ko` 

Assuming correctly stepped through the above steps, you can run applications in IX virtual machines. At the time of writing this tutorial, IX is provided with the workloads described in the next section. 

### virtual functions
TODO

### automation
TODO quickly describe host_configure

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