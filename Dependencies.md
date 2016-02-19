# Software dependencies

## Source dependencies
### Dune
IX relies on [dune](http://dune.scs.stanford.edu/) to provide privileged CPU features in userspace to IX through libdune. The [deps/DEPS](https://github.com/ix-project/ix/blob/master/deps/DEPS) always provide the correct version to run, and will be updated along the way to properly resolve this dependency. Use the provided `deps/fetch-deps.sh` or follow the instructions on the [Getting started](https://github.com/ix-project/ix/wiki/Getting-started) to properly resolve this dependency.

### Intel DPDK
[Intel Data Plane Development Kit](http://dpdk.org/). IX uses DPDK for fast packet processing. The [deps/DEPS](https://github.com/ix-project/ix/blob/master/deps/DEPS) always provide the correct version to run, and will be updated along the way to properly resolve this dependency. Use the provided `deps/fetch-deps.sh` or follow the instructions on the [Getting started](https://github.com/ix-project/ix/wiki/Getting-started) to properly resolve this dependency.

### Libraries

IX recquires a number of libraries to build. IX has been tested to successfully build against the following version of these libraries:

| package name | version |
|---|---|
| libconfig-dev | 1.4.9-2 |
| libnuma-dev | 2.0.9~rc5-1ubuntu3.14.04.1 |

Use your package manager to resolve these dependencies or follow the instructions on the [Getting started](https://github.com/ix-project/ix/wiki/Getting-started).

# Hardware dependencies

## NICs
IX requires Intel DPDK and a compatible Intel NIC. Currently, IX provides DPDK drivers for the following NICs 

- Intel 82599
- Intel X520
- Intel X540