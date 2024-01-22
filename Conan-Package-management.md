# How to export data files into consumer packages build directory

**Context** Your package has a directory you need to copy into the build directory of any consumer that produce an executable.

## Register directory

In your package root folder, create a cmake directory and create a new .cmake file: 
```
package_root_folder/
├─ cmake/
│  ├─ register_directory.cmake
├─ CMakeLists.txt

```
Into the `register_directory.cmake`, add the following line :
```cmake
register_build_directory_copy("${CMAKE_CURRENT_LIST_DIR}/../path/to/your/folder" "relative/build_dir/path")
```

**note ** `relative/build_dir/path` refers to the directory tree relative to the build directory of the consumer's package. When the consumer builds, the content of your input folder will be copied in that location.

**Transitivity** Data from your directory will be copied regardless of the package dependency depth. Meaning if a package A is used in the package B, and B used in C ; data files from the package A will be copied in C build directory as long as the package C has been correctly configured (see next section).

## From the consumer's perspective

For every 

