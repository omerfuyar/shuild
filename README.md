# Shuild

Shuild (SHU buILD) is a portable, cross platform project builder library.

It uses the [SHU](https://github.com/omerfuyar/shu) system. So you must have `shu.h` and include it before `shuild.h` in the shuild.c file you are writing. See [SHU](https://github.com/omerfuyar/shu) repo for more information.

Goal is to create a system that is easy to use without leaving the development environment of C. A system that does not require any new syntax or concept to learn. Similar to the build system of Zig.

Thanks to people who come up with the name of this project and encourage me to improve it:
[bedwen](https://github.com/bedwen)
[ETCKK](https://github.com/ETCKK)

## Setup

To use Shuild, simply download the `shuild.h` file together with `shu.h` and include them in your project. It is recommended to place the executable `shuild` at the top of the project tree, beside `shuild.c`, because the paths that shuild takes are relative to the build script's directory: the directory of that executable (see `SHU_UtilGetScriptDirectory`).

## How to use

After having your header file, create a C file (like `shuild.c`) and include the `shuild.h` header. Then, use the provided API to define your build targets and configurations. If you choose it to implement here, this source file will be compiled and executed to generate the necessary build files. (I really would like to say that you can use TCC to run it directly but probably it will have some issues. Though, you can use Automate function to make the process easier. Check `example 9` to learn more.)

Single header file logic is similar to stb and miniaudio libraries. There is a macro guard to specify the file is an implementation or not. This adds flexibility to the developer to include the header in multiple files without causing redefinition errors. If they want to wrap and make this shitty library much complex with their own systems, they can do that easily.

Most of the functions are logically similar to other build systems. You can specify include directories, source directories, output directories, custom flags, links, and other build configurations using the provided API functions.

User should not use any `SHUI_` prefixed elements of the library. These are internal elements and not meant for public use.

User can define several configurations using macros before including the header. These configurations can be found at top of the `shuild.h`.

Currently there is only support for `gcc`-like (I can only name `clang` additionally) compilers. User can use other compilers but only the ones that implement gcc interface. Otherwise compiler commands should be entered manually using compiler flags. If so there is not much point using shuild, because any function starts with `_Compiler` or `_Module` (also `_Cache`, if enabled) will break in this case, `_Util` functions are fine, I guess.

Using high optimization to compile the build script is recommended for better performance.

## Example

A minimal simple shuild source file example:

``` C

#include "path/to/shu.h"
#define SHU_IMPLEMENTATION
#include "shuild.h"

int main() {
    // The newest compiler on PATH, use SHU_CompilerConfigureTry("...") to specify
    SHU_InitializeShuild();

    // The module compiles into build/ when its block ends
    // A module can be an executable or a dynamic/static library
    SHU_Module("myApp", "", SHUModuleType_Executable, "build/")
    {
        // Most shuild functions are meant to be called inside SHU_Module scope
        //... Specify include directories, source directories, links etc
        SHU_ModuleAddSourceFiles("main.c");
    }

    return 0;
}

```

You can see more complete examples in the `examples` folder. To build them all, compile `examples/shuild.c` and run it; with any argument, it runs the examples too.

Every function starts with `SHU_` is documented in `shuild.h`.

I also have a lot of projects that uses this build system:

- [Generic Editor](https://github.com/omerfuyar/OpenECS)
- [Love2D Editor](https://github.com/omerfuyar/ONLR)
- [Game Framework](https://github.com/omerfuyar/Code-Romeo)
- [Example Game](https://github.com/omerfuyar/Code-Juliett)
- [See more](https://github.com/omerfuyar?tab=repositories)
