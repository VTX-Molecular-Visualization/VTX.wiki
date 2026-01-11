# Build from source

## Set up the environment

### Prerequisites

- [Git](https://gitforwindows.org/)
- [CMake](https://cmake.org/)
- [Conan 2](https://conan.io/)
- [Python 3](https://www.python.org/)
- C++ 20 compiler
- [Cuda toolkit](https://developer.nvidia.com/cuda-toolkit) (optional, used for Solvent Excluded Surface computation)

### Create the default Conan profile

```bash
conan profile detect
```

### Add custom Conan repository

To save compilation time, some dependencies are automatically built by the CI and pushed to a custom Conan repository.
 
```bash
conan remote add vtx https://conan.drugdesign.fr
```

### Set packages in [editable mode](https://docs.conan.io/2/tutorial/developing_packages/editable_packages.html)

```bash
conan editable add lib/app
conan editable add lib/core
conan editable add lib/io
conan editable add lib/python_binding
conan editable add lib/renderer
conan editable add lib/ui/qt
conan editable add lib/util
conan editable add tool/mdprep
conan editable add tool/structalign
```

## Build VTX app

```bash
conan build app/vtx -b missing -b editable -s compiler.cppstd=20 -s build_type=Release
```

**Note**: The first time Conan may compile some external libraries, an assert may fail once and raise an error window that suspends the Conan command. It doesn't mean the build failed; you can safely hit the `Retry` button to resume.



## Customize Conan profile (optional)

The default Conan profile file is located in your system's user folder:
>.conan2/profiles/

Feel free to edit the default profile or [create a new one](https://docs.conan.io/2/reference/config_files/profiles.html).

### Custom profile example (Windows)

```ini
[settings]
arch=x86_64
# Set default build type to debug.
build_type=Debug
compiler=msvc
# Set default cpp version.
compiler.cppstd=20
compiler.runtime=dynamic
compiler.version=194
os=Windows

[conf]
# Use Ninja generator instead of MSBuild.
tools.cmake.cmaketoolchain:generator=Ninja
```

This profile will default build in debug mode, with C++20 and using Ninja generator, no more extra parameters are needed:

```bash
conan build app/vtx -b missing -b editable
```