## ix.conf config file
IX configuration is defined in the ix.conf file that must be placed at the root of the repository when running IX. A [sample config](https://github.com/epfl-dcsl/ix/blob/master/ix.conf.sample) is available at the root of IX repository for reference:

   * `host_addr` :  CIDR IP address and netmask that will be assigned to the adapter once it comes up. 
   * `port` : port(s) that will be bound to the application by the kernel when launching IX.
   * `gateway_addr` : default gateway IP address
   * `arp` : static arp entries to be added to the interface arp table
   * `devices` : the PCI device(s) to scan for ethernet controllers. Format is a list of `<dddd:bb:ss.ff>` where d=domain, b=bus, s=slot, f=function. Note that `lspci | grep Ethernet` allows you to see available Ethernet controllers.
   * `cpu` : Indicates which process unit(s) (P) this IX instance should manage. WARNING: If this setting defines multiple nodes, make sure they are part of the same NUMA socket. On most architectures, the IDs of processing units on the same socket are interleaved. Note that `lstopo` allows you to see NUMA nodes topology. Also, be aware that IX can not run on more than 4 cores when running on VFs.
   * `batch` : Specifies maximum batch size of received packets to process. Default is: 64.


## IX command line
   * `--config|c` : IX provides the ability to specify another config file to parse on startup instead of the default `ix.conf`
   * `--quiet|q` : only print error messages