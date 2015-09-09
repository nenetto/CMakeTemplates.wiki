#CMakeTemplates
- [x] [Structure](#Structure)
  - [ ] CMakeSuperBuildTemplate CMakeLists.txt
  - [ ] CMakeProject
    - [ ] Executable CMakeLists.txt
    - [ ] Library CMakeLists.txt
- [ ] CMakeAll

## Structure
The CMakeTemplates repository contain two folders: 
```
- CMakeTemplates
  - CMakeProject
  - CMakeSuperBuildTemplate
  - README.md
```

CMakeProject configures **executables**, **dynamic library** or **static library** using [CMake](www.cmake.org) and creates the configuration folder structure for developing. On the other hand, CMakeSuperBuildTemplate is a template for a SuperBuild configuration folder structure. With minimal changes on the CMakeLists.txt files and adding your code files, configuration structure will be ready for your development, taking care of internal and external dependencies. 

For more information about how to use this tool, please go to [Tutorial](https://github.com/nenetto/CMakeTemplates/wiki/Tutorial) and follow the instructions that you need.

### CMakeSuperBuildTemplate CMakeLists.txt

### CMakeProject CMakeLists.txt

#### Executable CMakeLists.txt
#### Library CMakeLists.txt

## CMakeAll bt [@auneri](https://github.com/auneri)