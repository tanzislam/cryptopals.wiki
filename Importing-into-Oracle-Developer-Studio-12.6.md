### Quick Links:
- [Getting started on Solaris 11.3 for x86](#getting-started-on-solaris-113-for-x86)
  - [Getting networking in Solaris 11.4 to work in Hyper-V](#getting-networking-in-solaris-114-to-work-in-hyper-v)
  - [Keeping Solaris running inside Hyper-V after mid-2019 IDE controller bug](#keeping-Solaris-running-inside-hyper-v-after-mid-2019-ide-controller-bug)
  - [Installing the toolchain](#installing-the-toolchain)
- [Building a simple Challenge solution (with Boost headers and Google Test)](#building-a-simple-challenge-solution-with-boost-headers-and-google-test)
  - [Prepare Boost headers](#prepare-boost-headers)
  - [Prepare the Google Test projects](#prepare-the-google-test-projects)
  - [Prepare the Challenge-specific project](#prepare-the-challenge-specific-project)
- [Using the Hunspell library](#using-the-hunspell-library)
- [Linking in a Boost library](#linking-in-a-boost-library)
- [Using the Crypto++ library](#using-the-crypto-library)
- [Using the OpenSSL library](#using-the-openssl-library)
- [You're done!](#youre-done)

So ... on to yet another C++ development platform. This time it is [**Oracle Developer Studio 12.6**](https://www.oracle.com/developerstudio), the workhorse C/C++ and Fortran toolchain for Oracle's [Solaris](https://www.oracle.com/solaris) operating system. It comes with a [NetBeans](https://netbeans.org/)-based IDE that can used for local development on the server, or remote development from a Windows PC. Originally produced by Sun Microsystems until their 2009-2010 acquisition by Oracle, the toolchain has withstood the test of time under [multiple product names](https://en.wikipedia.org/wiki/Oracle_Developer_Studio#History) and currently offers C++14 support for both x86 (running Linux or Solaris) and SPARC (running Solaris) architectures.

I, of course, can afford only the former type of computer for personal use ☺, so will be covering only that here. Solaris on SPARC should not be materially different, though. I am using the OSs inside virtual machines under hypervisors like Microsoft Hyper-V and VMWare Workstation, although directly installing in a dual-boot configuration is another (more adventurous) possibility.

A few things to keep in mind about this toolchain:

  - It ships with [several implementations of the C++ standard library](https://docs.oracle.com/cd/E77782_01/html/E77789/bkakb.html), mostly for historical reasons:
    - RogueWave Standard C++ Library v2 (`libCstd`). (When this is used, the `<iostream>` functionality can optionally be swapped for a [pre-Standard, 1986-era `<iostream.h>`](https://docs.oracle.com/cd/E77782_01/html/E77789/bkaki.html) for really legacy code.)
    - STLport v4.5.3 (`stlport4`)
    - Apache `stdcxx` v4
    - GCC v5.4 `libstdc++`

    Only the last one can be used for modern C++ code like ours. It needs one setting to be changed from the default project template.

  - The compiler seems to be fairly memory-hungry with large files. I've encountered some out-of-memory errors during compilation of Google Test, with error traces like: `"<null>", line 809201 : Trouble writing; probably out of temporary file space`. I managed to work around this issue by following the advice in [this StackExchange answer](https://unix.stackexchange.com/a/459146/107554), i.e. to set `TMPDIR` to the much-larger `/var/tmp` filesystem. Even then, my initial VM setting of 3.5 GB RAM wasn't enough to compile Crypto++; I had to raise it to 4 GB.

### Getting started on Solaris 11.3 for x86

A basic installation of Solaris 11.3 from the ["x86 Live Media" DVD download](http://www.oracle.com/technetwork/server-storage/solaris11/downloads) went like a breeze in a Hyper-V VM (2 CPU cores + 3.5 GB RAM), except that I had to change to a "Legacy Network Adapter" to get Internet connectivity. Microsoft does not provide [Hyper-V Guest Services](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/about/supported-guest-os) for Solaris, unfortunately.

#### Getting networking in Solaris 11.4 to work in Hyper-V

Oracle has released Solaris 11.4 now. It installs fine on Hyper-V but has no Internet connectivity due to the [removal of the `dnet` driver for the DEC/Intel 21140 Ethernet NIC](https://www.oracle.com/technetwork/systems/end-of-notices/eonsolaris11-392732.html#11_4), which [Hyper-V emulates](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/plan/plan-hyper-v-networking-in-windows-server#switch-and-network-adapter-choices). To make it work I had to do the following (after completing installation from the "x86 Text Installer" download):
 - Copy over the `/kernel/drv/amd64/dnet` driver file from my Solaris 11.3 VM (ISO image still available for download [here](http://download.oracle.com/otn/solaris/11_3/sol-11_3-live-x86.iso)).
   - I had to copy out this file via SFTP from my Windows 10 host.
   - Then I made an ISO image with [`genisoimage`](https://manpages.ubuntu.com/manpages/man1/genisoimage.1.html) in Windows Subsystem for Linux. (I initially tried with [ISO Recorder](http://isorecorder.alexfeinman.com) but Solaris was unable to mount it.)
   - Finally I mounted the ISO into the Solaris 11.4 VM and `cp`-ed it from there.
 - [Install the `dnet` driver](https://docs.oracle.com/cd/E53394_01/html/E54850/loading-85890.html#scrolltoc) using the same parameters that the [OpenIndiana `dnet` package manifest](https://pkg.openindiana.org/hipster/en/search.shtml?token=dnet&action=Search) uses (and ignore the "driver signature verification failure" warning):

    ```
    $ sudo add_drv -m '* 0666 root sys','dnet 0666 root sys' \
                   -i '"pci1011,14" "pci1011,19" "pci1011,2" "pci1011,9" "pci10b8,2001" "pci1109,1400" "pci1109,2400" "pci2646,1"' \
                   dnet
    ```

 - Ensure that the VM is using the "Default Switch" of the Legacy Network Adapter in Hyper-V settings.
 - Enable the basic networking services and reboot:

    ```
    $ sudo svcadm enable svc:/network/install:default
    $ sudo svcadm clear svc:/network/install:default
    $ sudo svcadm enable svc:/network/dhcp/client:default
    $ sudo svcadm enable svc:/network/dns/client:default
    $ sudo shutdown -y -g 3 -r
    ```

Now Internet-facing commands like `sudo pkg update && sudo pkg install solaris-desktop` should work.

#### Keeping Solaris running inside Hyper-V after mid-2019 IDE controller bug

Around June 2019, a Windows Update introduced [an issue in the emulated IDE controller](https://community.oracle.com/thread/4278830) of Generation 1 Hyper-V VMs, causing Solaris to no longer boot. Rather than rolling back the update (and refraining from installing any more Windows Updates going forward), a workaround is to run Solaris inside a nested Hyper-V 2016 VM without that buggy update. Follow these steps:
 - Visit [Microsoft's Windows Server Evaluation Center](https://www.microsoft.com/evalcenter/evaluate-windows-server) and download the unlimited Hyper-V Server 2016 ISO with your personal info.

 - With your existing VM shut down, edit its settings to:
   - Mount this ISO in the DVD drive at startup.
   - Move the existing Solaris installation disk to Location 1 of its IDE Controller, and add a new 50 GB hard disk in Location 0.
   - Boot with the DVD drive.
   - Replace the Legacy Network Adapter with a (non-legacy) Network Adapter with "Enable MAC Address Spoofing" selected in its Advanced Features. Connect it to the relevant switch for Internet access.
   - Raise the RAM to at least 6 GB.

 - Open an elevated PowerShell window and run this to enable nested virtualization:

    ```powershell
    > Set-VMProcessor -VMName "YOUR_VM_NAME" -ExposeVirtualizationExtensions $true
    ```

 - Launch the VM and install Hyper-V Server 2016 to the new empty disk. The process will restart the VM several times and ask for a new Administrator password.

 - Once the installation finishes in the VM, log in to Hyper-V Server. Use the Server Configuration menu to:
   - Change the Computer Name to something easy to type (and remember).
   - Ensure Remote Management is enabled.
   - Disable automatic checking of Windows Updates.
   - Confirm in the Network Settings screen that DHCP has correctly configured the Subnet Mask, Default Gateway and Preferred DNS Server. (These must match the Subnet Mask and IPv4 Address of one of the entries listed by `ipconfig` on the host PC.) Make a note of the IP Address of the VM.

Now we'll need to establish a Windows Remote Management connection to the VM. The following few steps are taken from [this blog post](https://tweaks.com/windows/67216/remotely-manage-a-nondomain-hyperv-server/), but we'll be supplying the IPv4 address of the VM instead of its Computer Name because we don't want to switch to a private network profile.

 - Still in the VM, use the other Command Prompt window to enter `powershell`, and inside it run:
    ```powershell
    > Enable-PSRemoting
    > Enable-WSManCredSSP -Role server
    ```
    and confirm "Y".

 - In the host PC, open an elevated PowerShell window and type:
    ```powershell
    > Enable-PSRemoting
    > Enable-WSManCredSSP -Role client -DelegateComputer "YOUR_VM_COMPUTER_NAME"
    ```

 - Still in the host PC, open Local Group Policy Editor (`gpedit.msc`) and navigate to *Computer Configuration* -> *Administrative Templates* -> *System* -> *Credential Delegation*. Enter the property page for **Allow delegating fresh credentials** and:
   - Enable it.
   - Click the "Show" button to view the server list, and enter: `WSMan/YOUR.VM.IP.ADDRESS`

    Repeat the same steps for **Allow delegating fresh credentials with NTLM-only server authentication**.

 - At this point, running this command in the host PC PowerShell window should succeed in testing the host-to-VM connection (after supplying the VM Administrator's password in the popup):

    ```powershell
    > Test-WSMan -ComputerName YOUR.VM.IP.ADDRESS -Credential YOUR_VM_COMPUTER_NAME\Administrator -Authentication CredSSP
    ```

    If it fails with a "Request not supported" error, try enabling **Encryption Oracle Remediation** to "Vulnerable" in Group Policy Editor as above.

 - Go to Hyper-V Manager and use *Action* -> *Connect to Server*. In the popup:
   - Click "Another computer" and enter the VM's IP address.
   - Enable "Connect as another user".
   - Click the "Set User" button. Enter the username like "YOUR_VM_COMPUTER_NAME\Administrator" and the VM Administrator's password below it.

In a few seconds, this will enlist the VM's Hyper-V instance below the host's one.

 - Visit the Virtual Switch Manager to create an External network switch inside the VM. Allow its management operating system to share it.

 - Go to the Command Prompt of the VM and run `diskpart`. Inside it, run:
   - `list disk` to list the two hard disks.
   - `select disk <N>` to select the disk with the Solaris installation in it.
   - `offline disk` to free that disk for use by the Hyper-V of the VM.

 - Back in the Hyper-V Manager window (showing the VM's Hyper-V instance), create a new Generation 1 VM with:
   - 2 processor cores
   - 4 GB RAM
   - The Solaris installation disk connected to IDE Controller 0 at Location 0 (as a "physical hard disk").
   - A Legacy Network Adapter connected to the newly-created switch.
   - No non-legacy Network Adapter or SCSI Controller.

Solaris 11.4 should now start inside the nested VM. Check if it manages to configure Internet access via DHCP. If not, then first retry enabling the basic networking services (in the last paragraph of the previous section), and if it still doesn't establish connectivity then you'll need to set it up manually:

 - Delete any existing IP interface: `sudo ipadm delete-ip net0`.

 - [Create a IP interface](https://docs.oracle.com/cd/E37838_01/html/E60988/goasn.html): `sudo ipadm create-ip net0`.

 - Create a DHCP-based address in this interface: `sudo ipadm create-addr -T dhcp net0`.

 - List the new address with `ipadm`, and check that the network prefix length (in [CIDR notation](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing#CIDR_notation), e.g. "/28") matches the Subnet Mask in the Hyper-V VM's Network Settings above (e.g. "255.255.255.240").
   - If it doesn't match, you'll need to create a static address instead:
     - Delete the DHCP-based address: `sudo ipadm delete-addr net0/v4`.
     - Create a static address: `sudo ipadm create-addr -a YOUR.NEW.IP.ADDRESS/PREFIX net0`. This new IP address must match the network ID portion of the Hyper-V VM, and must have a different computer ID portion. Also, the new prefix must correspond to the subnet mask.

 - Test DNS capability: `nslookup www.oracle.com`.
   - If it doesn't succeed (especially if you had to create a static IP above), [configure the name service](https://docs.oracle.com/cd/E37838_01/html/E60988/gnlbt.html):

      ```bash
      $ echo 'setprop config/nameserver = HYPERV.VM.DNS.SERVER' | sudo svccfg -s network/dns/client
      $ { echo refresh; echo validate } | sudo svccfg -s network/dns/client:default
      $ echo 'setprop config/host = "files dns"' | sudo svccfg -s name-service/switch
      $ { echo refresh; echo validate } | sudo svccfg -s name-service/switch:default
      $ sudo svcadm enable dns/client
      $ sudo svcadm enable name-service/switch
      ```

   - Now `/etc/resolv.conf` should contain a `nameserver` entry with the DNS server IP address. I have encountered a weird situation where it contains an incorrect address, and a hacky workaround is to manually fix it (with `sudo vim /etc/resolv.conf`), but the bad entry gets restored upon reboot, DHCP release, etc. and needs manual fixing again.

 - Test Internet connectivity: `ping www.oracle.com`.
   - If the ping-test failed, [configure the default gateway](https://docs.oracle.com/cd/E37838_01/html/E60992/gmyag.html): `sudo route -pf add default HYPERV.VM.DEFAULT.GATEWAY`.

The nested VM should now be as functional as before.

#### Installing the toolchain

For the toolchain, the recommended installation procedure is via the package manager (Image Packaging System), although a few prerequisite steps are detailed in the [Installation Guide](https://docs.oracle.com/cd/E77782_01/html/E77785/gozkm.html#scrolltoc), namely:

 - Install the `sunpro-incorporation` and `developer-studio-utilities` packages.
 - [Register](https://pkg-register.oracle.com) to get access to the `solarisstudio` publisher, and then download and install the certificate and key into the package manager.

On Solaris 11.3, at this point I managed to install up to the command-line C++ compiler package (`developerstudio-126/c++`), but not the entire IDE. That required [disabling a restriction on installing Python 3.4 (`runtime/python-34`)](https://stackoverflow.com/a/48255310/1433768) beforehand, as it was needed by the debugger package (`developerstudio-126/dbx`):

```
$ sudo pkg change-facet facet.version-lock.runtime/python-34=false
```

The toolchain installation then went fine, but did not adjust the `PATH` and `MANPATH` to locate the toolchain executables and manuals. So I wrote a quick souce-able shell script to do so:

```sh
export PATH=$PATH:/opt/developerstudio12.6/bin
export MANPATH=$MANPATH:/opt/developerstudio12.6/man
export TMPDIR=/var/tmp
```

We'll also need up-to-date versions of Git (`developer/versioning/git`) and -- on Solaris 11.3 -- GNU Make (`developer/build/gnu-make`). They were also restricted by the `userland-incorporation` by default, so we need to disable those restrictions in order to install them:

```
$ sudo pkg change-facet facet.version-lock.developer/versioning/git=false
$ sudo pkg change-facet facet.version-lock.developer/build/gnu-make=false
```

On Solaris 11.3, to install any version of Git higher than v1.7.9 required me to also disable the version-lock restrictions on OpenSSL (`library/security/openssl`) and Perl v5.12 (`runtime/perl-512`):

```
$ sudo pkg change-facet facet.version-lock.library/security/openssl=false
$ sudo pkg change-facet facet.version-lock.runtime/perl-512=false
```

Finally, consider installing the [EditorConfig plugin for NetBeans](https://github.com/welovecoding/editorconfig-netbeans). This will help setting up some common settings like line length, end-of-line character, spaces for indentation, and so on.

![](images/devstudio_editorconfig_plugin.png)

### Building a simple Challenge solution (with Boost headers and Google Test)

#### Prepare Boost headers

- In a Terminal, source in the script created earlier so that the toolchain is located in the `PATH`.

- Clone the modular Boost repo (including submodules) and set up the headers. The bootstrap script expects to find the "sunpro" toolchain in `/opt/SUNWspro`, so we need to set up a symlink. Also the generated `project-config.jam` causes problems so we can delete it:
    ```
    $ git clone https://github.com/boostorg/boost.git
    $ cd boost
    $ git submodule update --init --recursive
    $ sudo ln -s /opt/developerstudio12.6 /opt/SUNWspro
    $ ./bootstrap.sh -with-toolset=sunpro
    $ rm project-config.jam
    $ ./b2 headers
    ```

    We will refer to this directory as `${BOOST_DIR}` from now on.

#### Prepare the Google Test projects

- Download the Google Test repo, and check out the v1.10.x tag to avoid C++17 code introduced into the master branch. We'll refer to the directory as `${GTEST_DIR}` from now on.
    ```
    $ git clone https://github.com/google/googletest.git
    $ cd googletest
    $ git checkout v1.10.x
    ```

- Source in the script above to set up the environment variables, and then run `devstudio` in the Terminal to launch the IDE.

- Create a new **C/C++/Fortran Static Library** project called `gtest` inside a new `devstudio` subdirectory inside `${GTEST_DIR}/googletest`.

    ![](images/devstudio_new_googletest_project.png) ![](images/devstudio_new_project_for_googletest_details.png)

- In the **Projects** pane, right-click **Source Files** and click **Add Existing Item ...**. Navigate to `${GTEST_DIR}/googletest/src` and choose all `.cc` files except `gtest-all.cc` and `gtest_main.cc` for inclusion into the project, then click **Select**.

    ![](images/devstudio_googletest_add_source_files.png) ![](images/devstudio_projects_pane_gtest.png)

- Right-click the **gtest** project name and click **Properties**. In the dialog box, change the **Configuration** at the top to **\<All Configurations\>**, then go into the **Build** -> **C++ Compiler** page and:

  - Enlist `${GTEST_DIR}/googletest/include` and `${GTEST_DIR}/googletest` in **Include Directories**.
  - Change **C++ Standard** to **C++11**. (This enables the `libstdc++` standard library implementation.)
  - Change **Multithreading Level** to **Safe**.

    ![](images/devstudio_gtest_configuration.png)

    Click **OK** to save changes and close the popup.

- At this point the `googletest` project should normally build fine. However, due to a bug in the compiler [reported here](https://community.oracle.com/thread/4106985), the compilation of `gtest.cc` fails with this error:

         >> Assertion:   (../lnk/symdescr.cc, line 96)
            while processing ../../src/gtest.cc at line 0.
        *** Error code 2

    After some experimentation I managed to work around this issue only by removing the `static` specifier from the `testing::internal::ParseStringFlag()` function template. I have raised a [pull request](https://github.com/google/googletest/pull/1800) with this. Since that was declined, you'll need to use my branch:

    ```
    $ git remote add tanzislam https://github.com/tanzislam/googletest.git
    $ git fetch tanzislam
    $ git checkout tanzislam/workaround-oracle-devstudio-126-compiler-bug
    $ git merge v1.10.x
    ```

- Create another new **C/C++/Fortran Static Library** project called `gtest_main` inside `${GTEST_DIR}/googletest/devstudio`.

    ![](images/devstudio_new_project_for_gtest_main.png)

- Enlist `${GTEST_DIR}/googletest/src/gtest_main.cpp` under **Source Files** of **gtest_main**. Also configure **gtest_main** similarly to **gtest**.

    ![](images/devstudio_projects_pane_gtest_main.png)

#### Prepare the Challenge-specific project

- Create a new **C/C++/Fortran Application** project in the Challenge-specific subdirectory, and clear the **Create Main File** option.

    ![](images/devstudio_new_challenge_project.png) ![](images/devstudio_new_project_for_challenge_details.png)

- Enlist the source files from the `SRCS=` list in the Challenge-specific `GNUmakefile` under **Source Files** of the new project. Optionally also enlist the needed headers under **Header Files** for a better code-editing experience.

    ![](images/devstudio_projects_pane_challenge.png)

- Configure the **Build** -> **C++ Compiler** page of this Challenge-specific project in a similar manner to **gtest** and **gtest_main** above. For the **Include Directories**, enlist:

  - the Challenge-specific subdirectory
  - `${GTEST_DIR}/googletest/include`
  - `${BOOST_DIR}`
  - any directory listed in the `VPATH=` list in the Challenge-specific `GNUmakefile`

    ![](images/devstudio_challenge_project_include_directories.png)

- Ensure that the **gtest** and **gtest_main** projects are already open. Go to the **Build** -> **Linker** page of this Challenge-specific project, and then select either **Debug** or **Release** configuration at the top. Then go into the **Libraries** setting and the dialog box click the **Add Project** button to enlist the `gtest_main` and `gtest` project files (with the same configuration as currently selected).

    ![](images/devstudio_challenge_project_libraries.png)

    Click **OK** to confirm the list in the dialog for the current configuration. In the outer **Project Properties** dialog, click **Apply** to save the current configuration, then change to the other configuration at the top, then re-enter the **Libraries** setting and re-enlist **gtest** and **gtest_main** projects for this other configuration. Finally click **OK** to save the settings.

### Using the Hunspell library

- Download the Hunspell repo and use GNU AutoTools to "configure" it. We'll refer to it as `${HUSNPELL_DIR}`.
    ```
    $ git clone https://github.com/hunspell/hunspell.git
    $ cd hunspell
    $ autoreconf -vfi
    $ ./configure
    ```

- Inside the IDE, create a new **C/C++/Fortran Static Library** project called `hunspell` inside a new `devstudio` subdirectory inside `${HUNSPELL_DIR}`.

    ![](images/devstudio_hunspell_create_project_directory.png) ![](images/devstudio_hunspell_new_project_details.png)

- Expand the **hunspell** project, right-click **Source Files** and click **Add Existing Item...**. In the popup, select all the `.cxx` files inside `${HUNSPELL_DIR}/src/hunspell` (use the **Files of Type:** filter to facilitate this) and click the **Select** button.

    ![](images/devstudio_hunspell_add_source_files.png)

- Configure this **hunspell** project similarly to **gtest** above, with this exception: enlist `${HUNSPELL_DIR}/src/hunspell` in the **Include Directories**.

    ![](images/devstudio_hunspell_project_properties.png)

- Now to use the **hunspell** project from the Challenge-specific projct, do the following in the properties:

  - In the **Build** -> **C++ Compiler** page, choose **All Configurations** and then add `${HUNSPELL}/src/hunspell` in the **Include Directories**.

    ![](images/devstudio_add_hunspell_in_include_directories.png)

  - Go to the **Build** -> **Linker** page and first click **Apply** to save the changes so far. Then choose the **Debug** configuration, click **Libraries** and enlist the `${HUNSPELL_DIR}/devstudio/hunspell` project in **Debug** configuration in the popup.

    ![](images/devstudio_add_hunspell_project_as_dependency.png)

    Click **OK** to close the **Libraries** popup, then click **Apply** to save the configuration so far, and then repeat with the **Release** configuration.

  - Download the SCOWL pacakge from the URL in the `prepare_deps` script (located in the root directory of the Cryptopals project) to a fresh directory. I've encountered problems with the system-installed version of `wget`, so you might prefer using `curl` instead:
    ```
    $ mkdir scowl
    $ cd scowl
    $ url='https://downloads.sourceforge.net/project/wordlist/speller/...'
    $ curl --location $url --output hunspell-en_US.zip
    $ unzip -o -d hunspell hunspell-en_US.zip
    $ rm hunspell-en_US.zip
    ```

    Then go to the **Run** page of the configuration dialog and set up the `HUNSPELL_AFFIX_PATH` and `HUNSPELL_DICT_PATH` environment variables to point to the downloaded files.

    ![](images/devstudio_hunspell_scowl_env_vars.png)

### Linking in a Boost library

- When compiling against Boost.Asio on Solaris 11.3, the compiler settings so far will cause a compilation failure:
    
        "../../../../boost/boost/asio/detail/impl/socket_ops.ipp", line 1057: Error: msg_flags is not a member of msghdr.

    This is because on Solaris 11.3 the `msg_flags` member exists [only in the libxnet interface and not the libsocket interface](https://docs.oracle.com/cd/E86824_01/html/E54772/socket-3head.html). Boost.Asio's own tests set [a couple of preprocessor flags](https://github.com/boostorg/asio/blob/develop/test/Jamfile.v2#L34-L37) to fix this problem, so you'll need to do the same.

    ![](images/devstudio_boost_asio_compiler_flags.png)

    **NOTE:** On Solaris 11.4 this problem has been fixed by [guarding the libsocket interface under the `__USE_SUNOS_SOCKETS__` flag](https://docs.oracle.com/cd/E88353_01/html/E37842/socket-3head.html#scrolltoc).

- Build the required libraries using Boost Build, using the `cxxflags` option to force the compiler into C++11 mode [as hinted in the Getting Started guide](https://www.boost.org/doc/libs/1_68_0/more/getting_started/unix-variants.html#identify-your-toolset):
    ```
    $ ./b2 toolset=sun threading=multi variant=debug link=static cxxflags=-std=c++11 --with-system --with-chrono
    ```

    ![](images/devstudio_boost_build_libraries.png)

- In the **Build** -> **Linker** property page of the Challenge-specific project:

  - Change to **All Configurations** and enlist `${BOOST_DIR}/stage/lib` in the **Additional Library Directories**.

  - Click **Apply** to save the changes so far, then change to the **Debug** configuration and open the **Libraries** setting. Use the **Add Library...** button to enlist `${BOOST_DIR}/stage/lib/libboost_system.a` and `${BOOST_DIR}/stage/lib/libboost_chrono.a`, and -- on Solaris 11.3 -- use the **Add Standard Library...** button to enlist **Sockets and Network Services Library**.

    ![](images/devstudio_boost_use_libraries.png)

    Click **OK** to close the popup, then click **Apply** to save the configuration so far, then change to the **Release** configuration and repeat.

**OUTSTANDING ISSUE:** On Solaris 11.3, I haven't managed to get the `boost::asio::ip::tcp::iostream` class download the data files from the Cryptopals website. (Reading from the stream is failing to receive any bytes and setting `badbit`.) Those tests are currently failing. This problem does not happen on Solaris 11.4.

### Using the Crypto++ library

- Download the Crypto++ repo; we'll call the target location `${CRYPTOPP_DIR}` from now on.
    ```
    $ git clone https://github.com/weidai11/cryptopp.git
    ```

- Inside the IDE, create a new **C/C++/Fortran Static Library** project called `cryptopp` inside a new `devstudio` subdirectory inside `${CRYPTOPP_DIR}`.

- Expand the **cryptopp** project, right-click **Source Files** and click **Add Existing Item...**. In the popup, select all the `.cpp` files inside `${CRYPTOPP_DIR}` that are neither listed in the `TESTSRCS` variable nor filtered out in the `SRCS` expression inside the `GNUmakefile`.

- Configure this **cryptopp** project similarly to **gtest** above, with these differences:
  - Enlist `${CRYPTOPP_DIR}` in the **Include Directories**.
  - Add `-xarch=avx2` to the **Additional Options**, in order to avoid compilation errors like:

        "../../aria-simd.cpp", line 144: ube: error: _mm_shuffle_epi8 intrinsic requires at least -xarch=ssse3.
        "../../blake2-simd.cpp", line 351: ube: error: _mm_blend_epi16 intrinsic requires at least -xarch=sse4_1.
        "../../crc-simd.cpp", line 148: ube: error: _mm_crc32_u8 intrinsic requires at least -xarch=sse4_2.
        "../../rijndael-simd.cpp", line 607: ube: error: _mm_aeskeygenassist_si128 intrinsic requires at least -xarch=aes.
        "../../chacha_avx.cpp", line 98: ube: error: _mm256_broadcastsi128_si256 intrinsic requires at least -xarch=avx2.

    ![](images/devstudio_cryptopp_project_properties.png)

- Now to use the **cryptopp** project from the Challenge-specific projct, do the following in the properties:

    - In the **Build** -> **C++ Compiler** page, choose **All Configurations** and then add `${CRYPTOPP_DIR}` in the **Include Directories**.

        ![](images/devstudio_add_cryptopp_in_include_directories.png)

    - In the **Build** -> **Linker** page, add the `${CRYPTOPP_DIR}/devstudio/cryptopp` project in the **Libraries** setting popup for each configuration.

        ![](images/devstudio_add_cryptopp_project_as_dependency.png)

- You may need to allocate at least 4 GB of RAM to the virtual machine for compiling Crypto++.

### Using the OpenSSL library

OpenSSL currently supports building with Oracle Developer Studio only in 64-bit mode. Follow these steps:

- Clone the library to some location (we'll refer to it as `${OPENSSL_DIR}`):
    ```
    $ git clone https://github.com/openssl/openssl.git
    $ cd openssl
    $ git submodule update --init --recursive
    ```

- Source in the script above to set up the environment variables. Then build the library:
    - `./config solaris64-x86_64-cc`
    - `gmake -j 3`

    ![](images/devstudio_build_openssl.png)

- Right-click your Challenge-specific project and go to **Properties**. Make these changes in the dialog box:

  - In the **Build** -> **C++ Compiler** page, choose **All Configurations** and then:
    - Add `${OPENSSL_DIR}/include` in the **Include Directories**.
    - Change **Architecture** to **64 Bits**.

  - In the **Build** -> **Linker** page:
    - Add `${OPENSSL_DIR}` to **Additional Library Directories**.
    - Change to the **Debug** configuration and enlist `${OPENSSL_DIR}/libssl.a` and `${OPENSSL_DIR}/libcrypto.a` in **Libraries**. Repeat for the **Release** configuration.

  - In the **Run** page, set the `SSL_CERT_DIR` environment variable to `/etc/openssl/certs`, as [documented for Solaris 11.4](https://docs.oracle.com/cd/E37838_01/html/E61024/kmf-cacerts.html).

- Change all open library projects (e.g. `gtest`, `gtest_main`, `hunspell`, `cryptopp`) to **Architecture** of **64 Bits** in the **Build** -> **C++ Compiler** page of their **Properties**.

- Clean-build the Boost libraries as above, with the `address-model=64` option.

### You're done!

![](images/devstudio_building_and_running.png)