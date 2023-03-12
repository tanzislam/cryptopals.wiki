### Quick Links:
- [Getting started with Linux on QEMU-emulated POWER8](#getting-started-with-linux-on-qemu-emulated-power8)
- [Installing the toolchain](#installing-the-toolchain)
- [Building Boost](#building-boost)
- [Building Google Test](#building-google-test)
- [Building Hunspell](#building-hunspell)
- [Building Crypto++](#building-crypto)
- [Building OpenSSL](#building-openssl)

IBM maintains [their own C++14 compiler](https://en.wikipedia.org/wiki/IBM_XL_C/C++_Compilers#Products) for their platform/OS combinations. The Clang-based **[XL C/C++ for Linux](https://www.ibm.com/products/xl-cpp-linux-compiler-power)** is freely available for hobbyists like me. It supports [many GCC-style command-line options](https://www.ibm.com/docs/en/xl-c-and-cpp-linux/16.1.1?topic=reference-supported-gcc-options), greatly simplifying the building of existing Unix-style projects.

### Getting started with Linux on QEMU-emulated POWER8

Since they don't have an x86-based release, I had to emulate a IBM POWER8 system with [QEMU v7.2.0 for Windows](https://www.qemu.org/download/#windows) running [Ubuntu Server 16.04.3 LTS](http://old-releases.ubuntu.com/releases/xenial):

    > qemu-img create -f qcow2 ibm-xlcpp-linux.img 30G
    > qemu-system-ppc64 -cpu power8 -smp 2 -m 4G -hda ibm-xlcpp-linux.img -cdrom ubuntu-16.04.3-server-ppc64el.iso -boot d

I chose "Standard System Utilties" and no other optional components. Once the OS is installed, subsequent runs need to skip the `-boot d` option to boot directly from the hard drive.

**NOTE:** Later versions of Ubuntu Server didn't install properly in this QEMU configuration, most likely due to missing emulated devices. QEMU has [lots of fine-tuning options](https://www.qemu.org/docs/master/system/invocation.html) which may remedy this, but I didn't have time to try them all.

After the OS installs and restarts, update it and reboot:

    $ sudo apt update
    $ sudo apt upgrade
    $ sudo apt dist-upgrade
    $ sudo reboot --no-wall now

### Installing the toolchain

Create an IBM account and download the [latest v16.1.1 release](https://www.ibm.com/support/pages/node/713045#161). Launch QEMU with its [TFTP server](https://www.qemu.org/docs/master/system/devices/net.html#using-the-user-mode-network-stack) serving your download directory with the `-net nic -net user,tftp=C:\YOUR\DOWNLOAD\DIRECTORY` options. Inside the guest, install the TFTP client and pull the file, extract it and run the installer script:

    $ sudo apt install tftp
    $ echo -e 'verbose\nmode binary\nconnect 10.0.2.2\nget IBM_XL_C_CPP_V16.1.1.3_LINUX_COMMUNITY.tar.gz' | tftp
    $ gunzip IBM_XL_C_CPP_V16.1.1.3_LINUX_COMMUNITY.tar.gz
    $ tar -xvf IBM_XL_C_CPP_V16.1.1.3_LINUX_COMMUNITY.tar
    $ sudo ./install

Also download and install the latest Fix Pack similarly.

**NOTE:** IBM has released Open XL C/C++ v17.1.1 by now, but it requires Ubuntu Server 20.24 which I could not get to work on QEMU.

Finally, set up a sourceable shell script to [adjust the environment variables](https://www.ibm.com/docs/en/xl-c-and-cpp-linux/16.1.1?topic=compiler-setting-up-xl-cc-linux-1611):

```sh
export PATH=$PATH:/opt/ibm/xlC/16.1.1/bin
export MANPATH=$MANPATH:/opt/ibm/xlC/16.1.1/man/en_US.utf8
export NLSPATH=$NLSPATH:/opt/ibm/msg/%L/%N
```

As of March 2023 IBM does market [Rational Developer for AIX and Linux](https://www.ibm.com/docs/en/rdfa-and-l) as a C/C++ IDE for this toolchain, but I was unable to find a demo or trial version. It seems to be available only to enterprise customers via IBM Passport Advantage; there are free trials available only for the sibling products for [IBM i](https://www.ibm.com/products/rational-developer-for-i) and [z/OS](https://www.ibm.com/products/developer-for-zos). Therefore I will stick with the command line here, having sourced in the above script.

### Building Boost

The bootstrap step of B2 doesn't have a way to specify the `-std=c++11` option to the compiler, so you need to prepare a [custom compiler configuration file](https://www.ibm.com/docs/en/xl-c-and-cpp-linux/16.1.1?topic=defaults-using-custom-compiler-configuration-files):

```
xlC_r: use = xlC_r
    options = -std=c++11
```

and specify that file using the `XLC_USR_CONFIG` environment variable when calling `bootstrap.sh`:

    $ git clone https://github.com/boostorg/boost.git
    $ cd boost
    $ git submodule update --init --recursive
    $ XLC_USR_CONFIG=~/PATH/TO/CONFIG ./bootstrap.sh --with-toolset=xlcpp
    $ ./b2 headers
    $ ./b2 toolset=xlcpp threading=multi variant=release link=static cxxflags=-std=c++14 --with-system

### Building Google Test

Build as usual with GNU Make, overriding the `CXX` and `CXXFLAGS` makefile variables:

    $ git clone https://github.com/google/googletest.git
    $ cd googletest
    $ git checkout 6b8c138154~1 -- googletest/make
    $ cd googletest/make
    $ make -kj `nproc` CXX=xlC_r CXXFLAGS="-g -Wall -Wextra -pthread -std=c++14"
    $ cd ../..
    $ mkdir bazel-bin
    $ cd bazel-bin
    $ ln -fs ../googletest/make/*.a .

### Building Hunspell

This is also quite straightforward thanks to the adaptability of GNU Autotools:

    $ git clone https://github.com/hunspell/hunspell.git
    $ cd hunspell
    $ autoreconf -vfi
    $ CC=xlc_r CXX=xlC_r CXXFLAGS=-std=c++14 ./configure
    $ make -j `nproc`

Also download SCOWL using GNU wget:

    $ url=https://downloads.sourceforge.net/project/wordlist/speller/2017.01.22/
    $ file=hunspell-en_US-2017.01.22.zip
    $ wget $url$file -O $file
    $ unzip -o -d . $file
    $ rm $file

### Building Crypto++

Straightforward, but time-consuming. The `GNUmakefile` has logic that uses the traditional XL C++ command-line options rather than the newer GCC/Clang-style options, but it works fine:

    $ git clone https://github.com/weidai11/cryptopp.git
    $ cd cryptopp
    $ CXX=xlC_r CXXFLAGS=-std=c++14 make -j `nproc`

### Building OpenSSL

I had to build this without optimizations to avoid an internal compiler error when compiling the `gf_deserialize()` function in `crypto/ec/curve448/f_generic.c`:

    $ git clone https://github.com/openssl/openssl.git
    $ cd openssl
    $ CC=xlc_r CXX=xlC_r ./config --prefix=`pwd` --debug
    $ make -j `nproc`
    $ mkdir lib
    $ cd lib
    $ ln -fs ../libssl.* ../libcrypto.* .

### Building the project

As with OpenSSL, I had to reduce the optimization level to avoid the compiler getting stuck:

    $ export BOOST_DIR=/path/to/boost
    $ export GTEST_DIR=/path/to/googletest
    $ export HUNSPELL_DIR=/path/to/hunspell
    $ export CRYPTOPP_DIR=/path/to/cryptopp
    $ export OPENSSL_DIR=/path/to/openssl
    $ make -j `nproc` CXX=xlC_r CPP_OPTIMIZATIONS=-O1

Running it was also the usual method:

    $ export HUNSPELL_AFFIX_PATH=/path/to/en_US.aff
    $ export HUNSPELL_DICT_PATH=/path/to/en_US.dic
    $ export SSL_CERT_DIR=/etc/ssl/certs
    $ ./test

![](images/xlcpp_build_and_run_in_qemu.png)