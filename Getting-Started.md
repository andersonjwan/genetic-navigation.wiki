## Dependencies
To build the project, the set of dependencies required include:

- [Poetry](https://python-poetry.org/)
- [py-genalg](https://github.com/andersonjwan/genalg)

## Building
With the dependencies installed, to build the project, run the following commands in the project's root directory:

```bash
poetry install
```

## Setting the Compiler
For Unix systems, if you installed a supporting compiler and the installation if failing to build the `py-genalg` package, you set the path/name to the binary of the correct compiler at installation using the following command:

```bash
CC="path/to/compiler" poetry install
```