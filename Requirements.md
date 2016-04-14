# Kernel requirements
Currently, IX has been successfully tested on **Ubuntu 14.04 and 15.10**. The following kernels have been tested

| kernel | builds | runs | status |
|---|---|---|---|
| 3.13.0 | YES | NO | hitting blocking syscall on missing VVAR |
| 3.16.0 | YES | YES | ok |
| 3.19.0 | NO | - | dune version kern not building (missing fast syscall functions) |
| 4.2.0 | YES | YES | ok |
| 4.4.0 | NO | - | dune missing kernel tags |


# Source dependencies

## Dune
IX relies on [dune](http://dune.scs.stanford.edu/) to provide privileged CPU features in userspace to IX through libdune. The [deps/DEPS](https://github.com/ix-project/ix/blob/master/deps/DEPS) always provide the correct version to run, and will be updated along the way to properly resolve this dependency. Use the provided `deps/fetch-deps.sh` or follow the instructions on the [Getting started](https://github.com/ix-project/ix/wiki/Getting-started) to properly resolve this dependency.

## Intel DPDK
[Intel Data Plane Development Kit](http://dpdk.org/). IX uses DPDK for fast packet processing. The [deps/DEPS](https://github.com/ix-project/ix/blob/master/deps/DEPS) always provide the correct version to run, and will be updated along the way to properly resolve this dependency. Use the provided `deps/fetch-deps.sh` or follow the instructions on the [Getting started](https://github.com/ix-project/ix/wiki/Getting-started) to properly resolve this dependency.

## Libraries
IX requires a number of libraries to build. IX has been tested to successfully build against the following version of these libraries:

| package name | version |
|---|---|
| libconfig-dev | 1.4.9-2 |
| libnuma-dev | 2.0.9~rc5-1ubuntu3.14.04.1 |

Use your package manager to resolve these dependencies or follow the instructions on the [Getting started](https://github.com/ix-project/ix/wiki/Getting-started).

# Hardware requirements

## NICs
IX requires Intel DPDK and a compatible Intel NIC. Currently, IX provides DPDK drivers for the following NICs 

- Intel 82599
- Intel X520
- Intel X540