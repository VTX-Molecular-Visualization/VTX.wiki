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

**note** The name of the cmake file has little importance. Make your intentions clear and that'll be great. But if you decide to change the file name, report the changes in every mention of this tutorial.

Into the `register_directory.cmake`, add the following line :
```cmake
VTX_REGISTER_BUILD_DIRECTORY_COPY("${CMAKE_CURRENT_LIST_DIR}/../path/to/your/folder" "relative/build_dir/path")
```

**note** `relative/build_dir/path` refers to the directory tree relative to the build directory of the consumer's package. When the consumer builds, the content of your input folder will be copied in that location.

## Add cmake file to package cmake include list

We now need to tell our consumers that we have a cmake file for them. To do so, edit the `conanfile.py` as so : 
```python
# your imports and random stuff here

class MyGreatPackage(ConanFile):

    # All necessary declarations and methods
    
    
    def package_info(self):
        # All your other package info
        
        self.cpp_info.set_property("cmake_build_modules", ["cmake/register_directory.cmake"])
        
```

**Note on Transitivity** Data from your directory will be copied regardless of the package dependency depth. Meaning if a package A is used in the package B, and B used in C ; data files from the package A will be copied in C build directory as long as the package C has been correctly configured (see next section).

## From the consumer's perspective

Every package that produces an executable binary should consider adding those lines into its `CMakeLists.txt` : 

```cmake
find_package(vtx_util CONFIG REQUIRED) # Put it before any other find_package declaration
# All other find_package call
VTX_COPY_DIRECTORY_DATA([target_name] $<TARGET_FILE_DIR:[target_name]>) # This line can actually be anywhere after the find_package declarations.
```

This will ensure data that other package depends upon are actually copied in the build directory for deployment/test. 


