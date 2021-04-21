### Quick Links:
- [Getting started](#getting-started)
- [Building a simple Challenge solution](#building-a-simple-challenge-solution)
- [Linking in a Boost library](#linking-in-a-boost-library)
- [Using the OpenSSL library](#using-the-openssl-library)
- [Using the Crypto++ library](#using-the-crypto-library)

For several years, the Intel C++ Compiler [has been available](https://en.wikipedia.org/wiki/Intel_C++_Compiler#Release_history) as part of the expensive Intel Parallel Studio XE and Intel System Studio products, as well as freely for academic and open-source users via yearly application to Intel. But in December 2020, Intel released their next-gen oneAPI DPC++ Toolkits which include the Clang-based [**Intel oneAPI DPC++/C++ Compiler**](https://software.intel.com/content/www/us/en/develop/tools/oneapi/components/dpc-compiler.html). This toolchain takes just under 1 GB for a minimal web install, neatly integrates into the Microsoft Visual Studio 2017 or 2019 IDEs at installation, and shows up as new project templates and a new Platform Toolset in the Project Properties dialog.

Since I have already covered the setup for Visual Studio in another Wiki page, I will refer you to that page and highlight only the different steps here.

**NOTE:** These instructions may not work if your PC does not have an Intel processor. Unfortunately I do not have any non-Intel PC to test.

### Getting started
- Clone the Boost project for header-only use as follows in a **Intel oneAPI command prompt for _ARCHITECTURE_ for Visual Studio _YEAR_** window. You'll need [this bugfix](https://github.com/boostorg/boost/pull/494) (merged, but only to the "develop" branch yet) to be able to specify the toolset override.
    ```
    > git clone https://github.com/boostorg/boost.git
    > cd boost
    > git checkout origin/develop
    > git submodule update --init --recursive -j 4
    > set CXX=icx.exe
    > set "B2_CXX_LINK=/link advapi32.lib user32.lib"
    > bootstrap.bat intel-win32
    > b2 headers
    ```

### Building a simple Challenge solution
Configure the MSVC projects as before. At the end, right-click the Solution, go to **Intel Compiler** and choose **Use Intel oneAPI DPC++/C++ Compiler**. Click OK in the confirmation prompt.

![](images/intel_convert_project.png) ![](images/intel_confirm_convert_project.png)

### Linking in a Boost library
Boost has support for the classic Intel compiler (`icl.exe`), which is not included in the Intel oneAPI Base Toolkit. There is an [open request to support it](https://github.com/boostorg/build/issues/697), but for now I managed to make it work with the new compiler (`icx.exe`) as follows:

- Change [line 316 of `${BOOST_DIR}\tools\build\src\tools\intel-win.jam`](https://github.com/boostorg/build/blob/develop/src/tools/intel-win.jam#L316) to mention `$(command)` instead of `icl`.

- Change the [logic in `${BOOST_DIR}\libs\config\include\boost\config\auto_link.hpp`](https://github.com/boostorg/config/blob/develop/include/boost/config/auto_link.hpp#L200-L203) to also check for `__INTEL_LLVM_COMPILER` in addition to `__ICL` when setting `BOOST_LIB_TOOLSET` to `iw`.

- Create a `%HOMEDRIVE%%HOMEPATH%\user-config.jam` file containing:
    ```
    using intel : icx~2021.2 : icx.exe : <root>"C:\\Program Files (x86)\\Intel\\oneAPI" <compatibility>vc14.2 ;
    ```

- Delete or rename `${BOOST_DIR}\project-config.jam`.

- Run this for 32-bit:
    ```
    > b2 --layout=versioned toolset=intel variant=debug threading=multi runtime-link=static address-model=32 architecture=x86 --with-date_time
    ```

### Using the OpenSSL library
The OpenSSL project does not officially support the Intel C++ Compiler, but there was some [prior discussion](https://github.com/openssl/openssl/issues/1150) which found that it can be easily used. For 32-bit, I managed to avoid some inline assembly issues by doing a static-library build:

    > perl Configure VC-WIN32 --prefix=%CD% no-asm no-shared no-pic CC=icx "CFLAGS=/W3 /wd4090 /nologo -Wno-unused-function" LD=xilink
    > nmake

### Using the Crypto++ library
After switching the **cryptlib** project to use the Intel compiler, right-click it to go to its Properties.

- Under **Configuration Properties -> C/C++ -> Code Generation [Intel C++]** change the **Intel Processor-Specific Optimization** setting to **Same as the host processor performing the compilation (/QxHost)**.

- Under **Configuration Properties -> C/C++ -> Preprocessor**, enlist `CRYPTOPP_DISABLE_SHANI` in **Preprocessor Definitions** for both the "Debug" and "Release" build configurations. (This was necessary on my Surface Pro 4 with Intel Core i7-6650U; your system may not need this.)