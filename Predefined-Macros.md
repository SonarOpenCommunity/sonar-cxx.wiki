The _cxx plugin_ already defines some macros to be functional. For most build environments, these predefined macros are not sufficient. Please check your build environment and project settings to see which additional macros you need to define with [[sonar.cxx.defines]].

Some links to common build environments and their Predefined Macros.

* [The Microsoft C/C++ compiler (MSVC) predefines preprocessor macros](https://docs.microsoft.com/en-us/cpp/preprocessor/predefined-macros)
* [The GNU Compiler Collection predefined macros](https://gcc.gnu.org/onlinedocs/cpp/Predefined-Macros.html)

Predefined macros of the _cxx plugin_:

| Macro | Value | Comment |
|--- | --- | --- |
| `__FILE__` | "file" | always the same dummy value |
| `__LINE__` | 1  | always the same dummy value |
| `__DATE__` | "??? ?? ????" | indicates 'date unknown' |
| `__TIME__` | "??:??:??" | indicates 'time unknown' |
| `__STDC__` | 1 | 1 means that this compiler conforms to ISO Standard C |
| `__STDC_HOSTED__` | 1 | This macro is defined, with value 1, if the compiler’s target is a hosted environment. A hosted environment has the complete facilities of the standard C library available. |
| `__cplusplus` | 201402L | language standard C++14 |

> **Hint:** With [[sonar.cxx.defines]] and [[sonar.cxx.forceIncludes]] the predefined macro values can be redefined.

<br>

**Automatically extract macros from the build system**

The _cxx plugin_ can also automatically extract macros from [MSBuild](https://github.com/dotnet/msbuild) .LOG files or [JSON Compilation Databases](https://clang.llvm.org/docs/JSONCompilationDatabase.html). More information can be found at the respective parameter [[sonar.cxx.msbuild.reportPaths]] or [[sonar.cxx.jsonCompilationDatabase]].
