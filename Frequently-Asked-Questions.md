## 1. What is IX?

IX is an [exokernel](https://en.wikipedia.org/wiki/Exokernel) that aims to achieve high performance with predictable latency. It differs from a typical kernel in that it is specialized for high performance network I/O and runs only a single application, similar to a library OS but with memory isolation. However, our dataplane still provides many familiar kernel level services

## 2. How does it work ?
The IX dataplane leverages some existing codebases: 41% is derived from the DPDK variant of the Intel NIC device driver, 26% from the lwIP TCP/IP stack, and 15% from the Dune library. We did not use the remainder of the DPDK framework, and all three code bases are highly modified for IX. The rest is approximately 7K single lines of new code. We chose lwIP as a starting point for TCP/IP processing because of its modularity and its maturity as a RFC-compliant, feature-rich networking stack.

## 3. What are the requirements to run IX?

known requirements are maintained in [[the requirements page|requirements]]

## 4. How do I install IX?

follow the steps described in [[the installation page|getting started]]

## 5. How do I run IX?

follow the steps described in the [[Running IX]] page

## 6. OK so it's installed and running. What now ?

you can spend some time reading the [[Publications]], and if you are motivated, why not [[contribute|Features Reqests]] to IX?!
