##  What is libix 

libix is the library for running developping userspace applications in the IX environment. It provides
a compatible programming model for legacy applications and significantly simplifies the development of new applications.


## How to use libix

it consists of two parts : `./libix/ix.h` which is the main header that provides an epoll like interface for non-blocking POSIX socket operations and `./libix/ixev.h` which uses `ix.h` internally to provide a higher level interface that aims to look like libevent. Right now there is no extensive documentation on how to use libix. However one can venture into `apps/echoserver.c` to have a good starting point for `ixev.h`. Additionnaly, `ixev.h` itself provides a good starting point for understanding how `ix.h` can be used.

It also includes new interfaces for zerocopy read and write operations that are more efficient, at the expense of requiring changes to existing applications.