### Quick Links:
- [Getting started](#getting-started)
- [Building a simple Challenge solution (with Boost headers and Google Test)](#building-a-simple-challenge-solution-with-boost-headers-and-google-test)
- [Linking in a Boost library](#linking-in-a-boost-library)
- [Using the Hunspell library](#using-the-hunspell-library)
- [Using the Crypto++ library](#using-the-crypto-library)
- [Using the OpenSSL library](#using-the-openssl-library)
- [You're done!](#youre-done)

For maximum portability across different UNIX-like systems, this project is built with the GCC toolchain and uses GNU Make as a build orchestrator. For neutrality across developer preferences, it also does not assume the use of any specific editor or IDE (e.g. Eclipse, XCode, Visual Studio) but contains only the editor/IDE-agnostic source files -- without any OS- or machine-specific include path settings.

This does not mean an IDE cannot be used for development, but simply that some extra steps must be followed to import it into an IDE. Here I will describe the steps needed for **[Microsoft Visual Studio Community 2015](https://www.visualstudio.com/vs/community/)** (with notes for later versions). This will set up a separate build environment using Microsoft Visual C++, giving you full access to its awesome debugging experience.

### Getting started
- Make sure the repository has been cloned to somewhere on your computer. (You may use the [Git](https://visualstudiogallery.msdn.microsoft.com/abafc7d6-dcaa-40f4-8a5e-d6724bdb980c) or [GitHub plugin](https://visualstudio.github.com/) inside Visual Studio to do this, although any Git client will do -- e.g. [Git for Windows](https://git-for-windows.github.io/), [TortoiseGit](https://tortoisegit.org/), etc.) You will also need to download the Boost libraries and clone the Google Test repository somewhere in your computer.

- Make sure you have the [EditorConfig plugin](http://editorconfig.org/) installed in **Tools -> Extensions and Updates**. If not, install it! (Restart required.) This will help you conform to various project-specific editor settings like indentation, charset, and line length.
![](images/vs2015_editorconfig_plugin.png)

    **UPDATE:** Visual Studio 2017 [does not need the EditorConfig plugin](https://github.com/editorconfig/editorconfig-visualstudio#vs-2017) as it has the functionality built in.

### Building a simple Challenge solution (with Boost headers and Google Test)
- Create a new **Win32 Console Application** project, specifying the inner Challenge-specific directory as the Location. In the Win32 Application Wizard, go to the Application Settings page and check the **Empty project** checkbox before clicking Finish.
![](images/vs2015_new_win32_console_project.png) ![](images/vs2015_new_application_wizard_empty_project.png)

    **NOTE:** The Solution is created in a subdirectory of your Challenge directory. If you selected the **Create directory for solution** option, then the C++ Project will be located inside another directory level under the Solution. The screenshots here assume that you did not select that option.

    **UPDATE:** In Visual Studio 2017 Update 15.3 the project template and wizard [have been renamed](https://blogs.msdn.microsoft.com/vcblog/2017/08/15/changes-to-project-templates-and-code-wizards-in-15-3/) to **Windows Console Application** template and **Windows Desktop Project** wizard respectively. You need to use the latter to have the "Empty Project" option, to avoid inheriting any auto-generated files.

- In the **Solution Explorer**, right-click the **Source Files** folder and use the **Add -> Existing Item** option to add the source files listed in the `SRCS=` variable of the `GNUmakefile`. For IntelliSense to work, also enlist their corresponding header files under the **Header Files** folder.

    ![](images/vs2015_add_source_and_header_files.png)

- In the **Solution Explorer**, right-click the **Solution** entry and use the **Add -> Existing Project** option to open the existing `gtest.vcproj` and `gtest_main.vcproj` project files under `${GTEST_DIR}\googletest\msvc` (where `${GTEST_DIR}` is the root directory of your Google Test repository clone). You may need to perform a one-way upgrade here.

    ![](images/vs2015_open_existing_gtest_project.png) ![](images/vs2015_add_googletest_projects.png)

    **UPDATE:** As of [commit 88269cd36](https://github.com/google/googletest/pull/1219) the Visual Studio projects of Google Test have been moved into a `2010` subdirectory inside `${GTEST_DIR}\googletest\msvc`. They also emit their outputs (`.lib` files) into peculiarly-named directories, so to find them at link-time your Challenge project will need the **Use Library Dependency Inputs** option enabled (this is done below when linking in the Hunspell library, as an example).

    **UPDATE:** As of [commit 60a6d5fc34](https://github.com/google/googletest/commits/master?after=3f05f651ae3621db58468153e32016bc1397800b+183) the Visual Studio projects of Google Test have been removed. So now you'll have to extract them from the Git history using: `git checkout 60a6d5fc34~1 -- googletest/msvc`.

- Enlist the now-opened `gtest` and `gtest_main` projects under **References** of your Challenge-specific project.

    ![](images/vs2015_add_references.png)

- Clone and prepare the Boost project for header-only use by running the following commands in a **x64 Native Tools Command Prompt for VS 20xx** window:
    ```
    > git clone https://github.com/boostorg/boost.git
    > cd boost
    > git submodule update --init --recursive
    > bootstrap.bat msvc
    > b2 headers
    ```

    We will refer to this directory as `${BOOST_DIR}` from now on.

- Right-click your Challenge project and go to Properties. There:
  * At the top of the dialog box, choose "All Configurations" in the **Configuration** dropdown and "All Platforms" in the **Platform** dropdown.
  * Then go to the **Configuration Properties -> C/C++ -> General** page, and in **Additional Include Directories** enlist:
    - `${GTEST_DIR}\googletest\include`
    - `${BOOST_DIR}`
    - any other Challenge directories listed in a `VPATH` variable in the `GNUmakefile` of this Challenge.

    ![](images/vs2015_add_compiler_include_directories.png)
  * Click OK to save your changes and close the Properties dialog box.

- The upgraded `gtest` and `gtest_main` projects have a bug in the Debug configuration -- the **Librarian** is configured to emit `$(OutDir)$(ProjectName)d.lib` but the overall target file path is still expected to be `$(OutDir)$(ProjectName).lib`. This causes a [MSB8012 warning](https://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k(MSB8012)&rd=true). To fix this, do the following in each of them:
  * Right-click the project and go to Properties.
  * Choose "Debug" in the **Configuration** dropdown at the top of the dialog box.
  * In the **Configuration Properties -> General** page change the **Target Name** from `$(ProjectName)` to `$(ProjectName)d`.
![](images/vs2015_fix_gtest_debug_target_name.png)
  * Click OK to save your changes and close the Properties dialog box.

- By default, a Visual C++ project uses a DLL version of the Runtime Library. However, since the `gtest` and `gtest_main` projects already specify the use of a statically-linked Runtime Library, the default setting for the Challenge project would cause a [LNK2038 error](https://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k(LNK2038)&rd=true). To fix this, do the following:
  * Right-click your Challenge project and go to Properties.
  * At the top of the dialog box, choose "Debug" in the **Configuration** dropdown and "All Platforms" in the **Platform** dropdown.
  * In the **Configuration Properties -> C/C++ -> Code Generation** page, change the **Runtime Library** option to "Multi-threaded Debug (/MTd)".
![](images/vs2015_select_statically_linked_runtime_library.png)
  * Stay in the same page, and change the **Configuration** dropdown at the top of the dialog box to "Release". Click **Yes** to the confirmation popup to save the Debug configuration at this point.
  * Change the **Runtime Library** option to "Multi-threaded (/MT)".
  * Click OK to save your change to the Release configuration and exit the Properties dialog box.

- On Windows, the Google Test library by default (since v1.6) silences most Structured Exception Handling (SEH) exceptions. The C/C++ `assert()` macro is implemented in Windows using SEH exceptions, and therefore assertion failures are handled internally by the Google Test framework -- preventing a debugger from seeing them. To allow assertion failures break into the Visual Studio debugger, specify the `--gtest_catch_exceptions=0` command-line option as follows:
  * Right-click your Challenge project and go to Properties.
  * At the top of the dialog box, choose "All Configurations" in the **Configuration** dropdown and "All Platforms" in the **Platform** dropdown.
  * In the **Configuration Properties -> Debugging** page, add `--gtest_catch_exceptions=0` to the **Command Arguments** option.
  ![](images/vs2017_set_cmdline_option_to_disable_seh_exception_handling_by_googletest.png)
  * Click OK to save your changes and close the Properties dialog box.

### Linking in a Boost library
If the Challenge needs to link in a Boost library, do the following:

- Build that Boost library with:
    - the **msvc** toolchain

      **NOTE:** As of writing, if you are using Visual Studio 2017 then you need to also specify the version of the toolchain like **msvc-14.1**. Refer to [Support VS2017](https://github.com/boostorg/build/issues/157) for updates on the fix.

    - the **versioned** layout
    - **multi**-threaded mode
    - **static** C++ runtime
    - the **debug** or **release** variant according to your current Visual Studio project configuration

    Also, to same time and disk space you can restrict the build to only specific libraries using **--with-LIBRARY**.

    For example: `b2 --layout=versioned toolset=msvc variant=debug threading=multi runtime-link=static --with-system --with-date_time --with-regex`.
![](images/vs2015_build_boost_libraries.png)

     **NOTE:** Refer to the [Boost Getting Started on Windows guide](http://www.boost.org/doc/libs/1_64_0/more/getting_started/windows.html#prepare-to-use-a-boost-library-binary) for more details on these build options.

- Right-click your Challenge project and go to Properties.

- At the top of the dialog box, choose "All Configurations" in the **Configuration** dropdown and "All Platforms" in the **Platform** dropdown.

- Go to the **Configuration Properties -> Linker -> General** page, and under **Additional Library Directories** enlist the `${BOOST_DIR}\stage\lib` directory.
![](images/vs2015_add_boost_library_directory.png)

- Click OK to save the changes and exit the dialog box.

### Using the Hunspell library
If the Challenge needs to link in the Hunspell library, do the following:

- In the **Solution Explorer**, right-click the **Solution** entry and use the **Add -> Existing Project** option to open the `${HUNSPELL_DIR}\src\win_api\libhunspell.vcproj` project file. (You may be prompted to carry out a one-time conversion at this point.)
![](images/vs2015_open_libhunspell_project_file.png) ![](images/vs2015_add_libhunspell_project.png)

     **UPDATE:** This project file was removed in [December 2016](https://github.com/hunspell/hunspell/commit/442f652aab52bf46be1860bc305dfab1b821a9e3), so you will need to extract the project file from an earlier commit (using `git checkout 442f652a~1 -- src/win_api/libhunspell.vcproj`, etc.).

- Retarget the toolset and Windows SDK version as follows:
    - Right-click the **libhunspell** project and go to **Properties**.
    - At the top of the dialog box, switch the **Configuration** to "All Configurations" and the **Platform** to "All Platforms".
    - Go to the **Configuration Properties -> General** page and change both **Windows SDK Version** and **Platform Toolset** to "\<inherit from parent or project defaults>".
    - Click OK to save changes and close the Properties dialog.
    - Right-click the **libhunspell** project again and choose **Retarget Projects**. Select the latest Windows SDK version and MSVC toolset version you have available, and click OK to migrate the project.

- Enlist the now-opened `libhunspell` project under **References** of your Challenge-specific project.

    ![](images/vs2015_add_libhunspell_reference.png)

- Go to the Properties for your Challenge-specific project, and under **Configuration Properties -> C/C++ -> General** enlist the `${HUNSPELL_DIR}\src\hunspell` directory in **Additional Include Directories** for all configurations and platforms.

- Also in the Properties page, under **Configuration Properties -> Debugging** choose **Local Windows Debugger** in the top-level dropdown. Then in **Environment** specify the `HUNSPELL_AFFIX_PATH` and `HUNSPELL_DICT_PATH` environment variables with values (i.e. the pathnames to the `.aff` and `.dic` files).

    ![](images/vs2015_hunspell_dictionary_environment_variables.png)

- The default configuration of `libhunspell` is to produce a DLL, but we'll use the static library configuration to avoid having to specify the DLL path at run-time. To accomplish this, go to the **Configuration Manager** and make sure that the "Debug" configuration of `libhunspell` is selected for the "Debug" configuration of the Solution, and that the "Release" configuration of `libhunspell` is selected for the "Release" configuration of the Solution.

    ![](images/vs2015_go_to_configuration_manager.png) ![](images/vs2015_configuration_manager_debug_for_libhunspell.png)

- The `libhunspell` project is configured to emit its output to a subdirectory of the usual configuration-specific output directory. This leads to our Challenge-specific project being unable to locate the `libhunspell.lib` file to link against, resulting in [LNK2019 errors](https://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k(LNK2019)&rd=true). To remedy this, go to the Properties for your Challenge project and under **Configuration Properties -> Linker -> General** enable the **Use Library Dependency Inputs** option for all configurations and platforms.

    ![](images/vs2015_enable_use_library_dependency_inputs.png)

### Using the Crypto++ library
If the Challenge needs to link in the Crypto++ library, do the following:

- In the **Solution Explorer**, right-click the **Solution** entry and use the **Add -> Existing Project** option to open the `${CRYPTOPP_DIR}\cryptlib.vcxproj` project file.

    ![](images/vs2015_open_cryptlib_project_file.png) ![](images/vs2015_add_cryptlib_project.png)

- Enlist the now-opened `cryptlib` project under **References** of your Challenge-specific project.

    ![](images/vs2015_add_cryptlib_reference.png)

- Go to the Properties for your Challenge-specific project, and under **Configuration Properties -> C/C++ -> General** enlist the `${CRYPTOPP_DIR}` directory in **Additional Include Directories** for all configurations and platforms.

    ![](images/vs2015_add_cryptopp_include_directory.png)

- The `cryptlib` project is configured to build with the Build Tools for Microsoft Visual Studio 10.0, which would normally not be present on your system unless you also have that earlier version installed. This causes a [MSB8020 error](https://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k(MSB8020)&rd=true). To fix this, right-click the **cryptlib** project and use the **Upgrade VC++ Compiler and Libraries** option to point it at your installed toolset. (You will get a confirmation popup as below.)

    ![](images/vs2015_cryptlib_upgrade_compiler_and_libraries.png)

- In some cases the `cryptlib` project will fail to build with some unresolved external symbols (`_MASM_RRA_GenerateBlock` and `_MASM_RSA_GenerateBlock`), resulting in [LNK2001 errors](https://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k(LNK2001)&rd=true). This problem seems to be caused by the `rdrand.cpp` translation unit, and it can be worked around by excluding that file from the "Debug" and "Release" build configurations.

    ![](images/vs2015_exclude_rdrand_cpp_from_build_configuration.png)

- In some other cases (especially in x64 mode) the project will encounter more
unresolved symbols (`Baseline_Add`, `Baseline_Sub`, etc.). These are caused by a bug in the project file, where the x64-specific `.asm` files are assembled into a subdirectory that is registered as a relative pathname, which can't later be found when the Challenge-specific project tries to find it from another working directory. It can be fixed by:
    - Prepend `$(ProjectDir)` to the **Output Directory** and **Intermediate Directory** settings in `cryptlib` project properties for all configurations. Doing this makes them absolute paths.
    - In the **Custom Build Tool** page, set the **Add Outputs to Item Type** option to **Object**, again for all configurations. This is needed because of our "Use Library Dependency Inputs" setting in the Challenge-specific project, so that the generated `.obj` files are reconsidered when building the application.
    - In the **Solution Explorer**, right-click `adhoc.cpp.proto` (under the **Miscellaneous** filter) and go to its **Properties**. In the **General** page, enable the **Excluded from Build** option for all configurations. This is needed because the output of the Custom Build of this file is a generated `.cpp` file that seems to be empty, and it causes confusion if it is identified as an Object file as above.

- If you try to run the output program on an earlier version of Windows (e.g. Windows 7) compared to the version of the Windows SDK that it was built against (e.g. v8.1), then you may encounter [a load-time error due to recent functions not being available on your platform](https://github.com/weidai11/cryptopp/issues/178). You should define the `_WIN32_WINNT` preprocessor symbol to [an appropriate documented value](https://msdn.microsoft.com/en-us/library/windows/desktop/aa383745(v=vs.85).aspx) in **Configuration Properties -> C/C++ -> Preprocessor** for all build configurations.

### Using the OpenSSL library
To build OpenSSL for Windows, according to its `INSTALL` and `NOTES.WIN` files you'll need to install a Perl 5 distribution like [Strawberry Perl](http://strawberryperl.com/) or [ActivePerl](https://www.activestate.com/products/activeperl/). Once that is done, follow these steps:

- For a 64-bit release build, open a **x64 Native Tools Command Prompt for VS 20xx** window, change to the directory where you cloned OpenSSL (we'll call it `${OPENSSL_DIR}` from now on) and run:
    - `perl Configure VC-WIN64A-masm --prefix=%CD%`
    - `nmake`

    ![](images/vs2019_build_openssl.png)

- Alternatively, for a 32-bit release build, open a **x86 Native Tools Command Prompt for VS 20xx** window instead. Go to `${OPENSSL_DIR}` and run:
    - `perl Configure VC-WIN32 --prefix=%CD% no-asm`
    - `nmake`

**NOTE:** To get a debug build, add `--debug` to the `perl Configure ...` command in both cases.

- Go to the Properties for your Challenge-specific project, and:
    - Under **Configuration Properties -> C/C++ -> General** enlist the `${OPENSSL_DIR}\include` directory in **Additional Include Directories** for all configurations and platforms.
    - Under **Configuration Properties -> Linker -> General** enlist `${OPENSSL_DIR}` in **Additional Library Directories**.
    - Then go to the **Linker -> Input** page and enlist `libcrypto.lib` and `libssl.lib` under **Additional Dependencies**.
    - Finally in the **Debugging** page, either enlist `PATH=${OPENSSL_DIR}` in **Environment** or change **Working Directory** to `${OPENSSL_DIR}`. This is so that the [DLL loader can find `libcrypto-3.dll` and its dependencies](https://docs.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order#search-order-for-desktop-applications).

- OpenSSL has recently deprecated several old APIs in their "master" branch unless the `--api` configuration option is used to target a release version. This impacts Boost.Asio with a [C4996 warning](https://docs.microsoft.com/en-us/cpp/error-messages/compiler-warnings/compiler-warning-level-3-c4996?view=msvc-160), so we need to disable it for our `download_file_over_https.cpp` source file in its **Configuration Properties -> C/C++ -> Advanced** property page as described.

### You're done!
That's it, you should be up and running now!

![](images/vs2015_build_success.png) ![](images/vs2015_debugging.png)