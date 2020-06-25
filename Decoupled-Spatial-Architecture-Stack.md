## Getting Started

### Prerequisites

#### Packages
```
$ sudo apt-get install autoconf automake autotools-dev curl libmpc-dev libmpfr-dev \
                       libgmp-dev gawk build-essential bison flex texinfo gperf libtool \
                       patchutils bc qt4-dev-tools libqt4-dev python-dev scons \
                       libgoogle-perftools-dev python-six
```

#### Misc
CMake 3.12 is required.
Python hex package is required.


Build the decoupled-spatial architecture stack from the source.
```
$ git clone --recursive [this repo]
$ source setup.sh
$ make build-all
```