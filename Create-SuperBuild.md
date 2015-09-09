This tutorial explains how to create your SuperBuild project from the scratch, how to configurate it using CMakeTemplates and how to upload it to a repository for version control at [github](www.github.com).

The first part of the tutorial tells you how to create the basic structure for your SuperBuild using CMakeTemplates. The second part tells how to create your github repository and start developing using SmartGit for version control.

## Create my Super Build project
Let say that you have a project in **C/C++** and you want to use some functionalities from other libraries. You do not want to deal with tedious CMake configuration files to do it. 

- [x] Download CMakeTemplates repository from [here]().
- [x] Open the folder and you will find the following folder structure

- :open_file_folder: CMakeTemplates
  - :file_folder: CMakeProject
  - :file_folder: CMakeSuperBuildTemplate
  - :page_with_curl: README.md

- [x] Create your ProjectSuperBuild folder. For this example we will create the `MyAwesomeSuperBuild`
- [x] Copy the content of `CMakeSuperBuildTemplate` into your folder `MyAwesomeSuperBuild`

- :open_file_folder: MyAwesomeSuperBuild
  - :file_folder: CMake
  - :file_folder: InternalExecutable
  - :file_folder: InternalLibrary
  - :file_folder: Projects
  - :page_with_curl: CMakeLists.txt

This example comes with 4 subprojects already added to the SuperBuild. You can play with them in order to understand better the behaviour of the template. However, for this tutorial we will delete them.

- [x] Delete the folders: `InternalExecutable` and `InternalLibrary` from `MyAwesomeSuperBuild`
- [x] Delete the files: `InternalExecutable.cmake` , `InternalLibrary.cmake` , `ExternalExecutable.cmake` , `ExternalLibrary.cmake` from `MyAwesomeSuperBuild/Projects`

- [x] Finally, decide a cool name for your SuperBuild project such as `MyAwesomeSuperBuild` and go to `CMakeLists.txt` file and change the line 14 from

```CMake
set(MYPROJECT_NAME "TemplateSuperbuild" CACHE STRING "")
```
to
```CMake
set(MYPROJECT_NAME "MyAwesomeSuperBuild" CACHE STRING "")
```

Now you created your Awesome Super Build. You are ready for the next step and create a github repository for changes tracking.

You will need:
- [x] A github account
- [x] Git installed in your computer 
  - [x] Optionally you could want install a Git IDE such as SmartGit. This tutorial will use SmartGit for repository management