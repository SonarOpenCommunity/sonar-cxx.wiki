Comma-separated list of directories where the _cxx plugin_ preprocessor looks for include files.

* **Hint:** Since the _cxx plugin_ only reads macros from the include files in order to parse the code syntactically in a correct way, it is often better to [[provide the missing macros|sonar.cxx.defines]] instead of reading in all include files. Reading many include files (e.g. STL, Boost, MFC, ATL, ...) often slows down the analysis considerably. The recommendation is to include only include files for your own code.

**General include directory hints**

* the location of your configuration file `sonar-project.properties` defines the **project base directory**
* directories can be specified absolute or relative
* relative directories defined in configuration file are always relative to the project base directory
* Use always slashes (`/`) in the configuration file `sonar-project.properties` as path separator.
  > **Hint:** It is also possible to use backslashes but you have to escape it with another backslash (```\``` => ```\\```) which is hard to read.

The following preprocessor commands are using the `sonar.cxx.includeDirectories` parameter:

```C++
#include <filename> // (1)
#include "filename" // (2)
__has_include( <filename> ) // (3)
__has_include( "filename" ) // (4)
```

**(1) and (3):**

Searches for the file in implementation-defined manner. For the _cxx plugin_ this means that the directories defined in `sonar.cxx.includeDirectories` are searched from left to right. The intent of this syntax is to search for the files under control of the implementation. Typical implementations search only standard include directories. The standard C++ library and the standard C library are implicitly included in these standard include directories.

> **Hint:** the _cxx plugin_ doesn't know any standard include paths. If they should be used, configure them manually using this parameter.

**(2) and (4):**

 Searches for the file in implementation-defined manner. The intent of this syntax is to search for the files that are not controlled by the implementation. Typical implementations first search the directory where the current file resides and, only if the file is not found, search the standard include directories as with (1). For the _cxx plugin_ this means:
   1. In the same directory as the file that contains the `#include` statement.
   2. In the directories of the currently opened include files, in the reverse order in which they were opened. The search begins in the directory of the parent include file and continues upward through the directories of any grandparent include files (Microsoft specific extension).
   3. Search the standard include directories as defined with `sonar.cxx.includeDirectories`.

**_Microsoft Windows_ sample with 'C:\MyProject\sonar-project.properties'**:
```ini
sonar.cxx.includeDirectories=C:/3rdParty/include,MyInclude
# directory 1: C:\3rdParty\include
# directory 2: C:\MyProject\MyInclude
```

<br>

**Automatically extract include directories from the build system**

The _cxx plugin_ can also automatically extract include directories and macros from [MSBuild](https://github.com/dotnet/msbuild) .LOG files or [JSON Compilation Databases](https://clang.llvm.org/docs/JSONCompilationDatabase.html). More information can be found at the respective parameter [[sonar.cxx.msbuild.reportPaths]] or [[sonar.cxx.jsonCompilationDatabase]].
