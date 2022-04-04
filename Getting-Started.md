## Dependencies
To build the project, the set of dependencies required include:

- [CMake](https://cmake.org/)
- Any compatible C++ compiler (e.g., [GCC](https://gcc.gnu.org/), [Clang](https://clang.llvm.org/), etc.)

## Downloading
This project uses [Matplot++](https://github.com/alandefreitas/matplotplusplus) to visualize the demos. This is an optional dependency and is not required to use this tool. Below are the two commands to download this project with/without dependencies.

With plotting functionality:
```bash
git clone --recurse-submodules https://github.com/andersonjwan/genetic-navigation.git
```

Without plotting functionality:
```bash
git clone https://github.com/andersonjwan/genetic-navigation.git
```

## Building
With the dependencies installed, to build the project, run the following commands in the project's root directory:

```bash
cmake -B build
cmake --build build
```

If you opted-in for the additional Matplot++ dependency for plotting functionality, add the following option to the first command for CMake: `-DMATPLOTPLUSPLUS=ON`.