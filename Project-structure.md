# Project structure

## Repository main structure

| Path | Description |
| - | - |
| .github/workflows | GitHub Actions YAML files for CI/CD |
| app/ | Application packages |
| lib/ | Custom library packages |
| tool/ | Tool packages |

**An application is an aggregation of libs and tools.** 

## Package structure

| Path | Description |
| - | - |
| asset/ | Resources (sprites, fonts, stylesheets...) - *optional* |
| cmake/ | CMake custom scripts - *optional* |
| data/ | Runtime data - *optional* |
| include/<package_name>/ | Header files |
| src/<package_name>/ | Source files |
| test/ | Test source and data files |
| CMakeLists.txt | [CMake file](https://cmake.org/cmake/help/book/mastering-cmake/chapter/Writing%20CMakeLists%20Files.html) |
| conanfile.py | [Conan recipe file](https://docs.conan.io/2/reference/conanfile.html) |