Well, now you know how to create your SuperBuild project and your libraries and executables solving the dependendies. But here comes a question

> How can I add my friend's library to my project?

I would like to use a library that my friend is developing, and be updated if my friend does any change on it. The good point is that you do not need to download your friend's library, CMake will do that for you, automatically! :smile: 

First, we need to grab some information about my friend's library:
- [x] Repository URL: where my friend leave an open-source copy of the code. For tutorial purposes, we will use `ExternalLibrary` as friend's library that can be downloaded from [here](https://github.com/nenetto/ExternalLibrary).

Once you get the URL, we will create, following [this tutorial](https://github.com/nenetto/CMakeTemplates/wiki/Create-Library) the library project. **However**, this time we will not create the folder into our SuperBuild project, we will do outside, in a temporal folder.

Copy the file with the name
```

```
