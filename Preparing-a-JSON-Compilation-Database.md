The Clang project has popularized the [JSON Compilation Database](https://clang.llvm.org/docs/JSONCompilationDatabase.html), which is intended to be a uniform way for IDEs (e.g. [CLion](https://www.jetbrains.com/help/clion/compilation-database.html), [VSCode](https://code.visualstudio.com/docs/cpp/faq-cpp#_how-do-i-get-intellisense-to-work-correctly) and [Atom](https://atom.io/packages/ide-clangd#compile_commandsjson)) and code analyzers (e.g. [Cppcheck](http://cppcheck.sourceforge.net/manual.html#cmake), [Include-What-You-Use](https://github.com/include-what-you-use/include-what-you-use/blob/master/README.md#using-with-a-compilation-database), [PVS-Studio](https://www.viva64.com/en/m/0036/#ID39ADB86617)) to get the same view of the codebase as the build system. The contents of the file needs to be a JSON array of "command objects" with `directory`, `command` and `file` keys.

So, how to prepare one for this GNU Make based project? We need to ensure two things:

  - The recipes shouldn't actually be executed, since we are only generating the `compile_commands.json` file and not actually building our project.
  - All the compilation recipes -- but not the linking recipe -- to derive the build target must be emitted, even if our project has already been built (wholly or partially).

GNU Make has the [`--dry-run` and `--always-make` options](https://www.gnu.org/software/make/manual/html_node/Options-Summary.html#Options-Summary) for these requirements, respectively. We can easily filter out the linking recipe using POSIX `grep`. We'll also need the [`jq`](https://stedolan.github.io/jq/) utility to easily emit JSON output; it can be installed with:

  - MSYS2: `pacman -S mingw-w64-x86_64-jq`
  - WSL (Ubuntu): `sudo apt-get install jq`
  - Homebrew: `brew install jq`

Once installed, the compilation database can be generated with this Bash pipeline:

```bash
BOOST_DIR=... GTEST_DIR=... HUNSPELL_DIR=... CRYPTOPP_DIR=... OPENSSL_DIR=... \
mingw32-make --always-make --dry-run \
    | grep -w g++ \
    | grep -w "\-c" \
    | jq -nR '[inputs|{directory:".", command:., file: match(" [^ ]+$").string[1:]}]' \
    > compile_commands.json
```

or the very similar Windows Batch pipeline:

```cmd
mingw32-make --always-make --dry-run ^
BOOST_DIR=... GTEST_DIR=... HUNSPELL_DIR=... CRYPTOPP_DIR=... OPENSSL_DIR=... ^
    | grep -w g++ ^
    | grep -w "\-c" ^
    | jq -nR "[inputs|{directory:""".""", command:., file: match(""" [^^ ]+$""").string[1:]}]" ^
    > compile_commands.json
```

This method works for this simple project. For more complex makefile projects (especially those with recursive-Make invocations in subdirectories) there are more powerful tools like [Bear](https://github.com/rizsotto/Bear) and [`compiledb`](https://github.com/nickdiego/compiledb).