# Software dependencies

## Source dependencies
### Dune
IX relies on [dune](http://dune.scs.stanford.edu/) to provide privileged CPU features in userspace to IX through libdune. Currently, IX has been tested to work with the (following version)[] (TODO: insert TAG link to plublic DUNE commitID).

### Intel DPDK
[Intel Data Plane Development Kit](http://dpdk.org/). IX uses DPDK for fast packet processing. Currently, IX works with  dpdk~82fb702077f67585d64a07de0080e5cb6a924a72

### Kernel 
| kernel | builds | runs | status |
|---|---|---|---|
| 3.13.0-74-generic | YES | NO | hitting blocking syscall on missing VVAR |
| 3.16.0-57-generic | YES | YES | ok |
| 3.19.0-43-generic | NO | - | dune version kern not building (missing fast syscall functions) |
| 4.2 | TBD | TBD | TBD |
# Hardware dependencies

## NICs
- Tested and working on Intel X520 Adapters.