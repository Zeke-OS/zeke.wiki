Userland program sources are mostly located under directories close to the final location in rootfs image. Currently we only have `bin` and `sbin` directories in the build but our intention is to follow FHS as far as possible. So for example sources for init is located in `/sbin/src/sinit` directory and the final elf binary is created to `/sbin`. However if the final executable is compiled from one file it's ok to omit the final level of the directory structure in source tree.

The build system for user programs is "fully" automated, meaning that there shouldn't be need to write any new makefiles to build new binaries.

Adding a new program to the build
---------------------------------

1. Assuming that you have your source code files in the correct directory go to the top directory of the
build tree eg. `/bin` and open `Makefile` with your favorite editor.

2. Add the final binary name to the list of name in `BIN` variable.

3. Create a list of source file as a variable named `BINFILENAME-SRC-y`, where `y` can be replaced with `$(configSOMETHING)` if compilation of the binary should be controlled by a Kconfig option.

4. Add the file name of the binary to `manifest` file, if the binary should be included in the rootfs image created with `make rootfs`.

Libc is linked by default and any other needed libraries or linker arguments can be passed by setting `BINFILENAME-LDFLAGS` in the makefile.