List of macros to be used by the preprocessor during analysis. The syntax is the same as `#define` directives, except for the `#define` keyword itself. This is a multiline property, which means:

- if you're using _SonarQube's UI_ just write one macro per line
- when setting via `sonar-project.properties` file separate macros using `\n\`

> **Hint:** Prefer the usage of the [[sonar.cxx.forceIncludes]] parameter to define more complex multi-line macros.

For most build environments, the _cxx plugin_ [[predefined macros|Predefined Macros]] are not sufficient. Please check your build environment and project settings to see which additional macros you need to define with `sonar.cxx.defines`.

> **Hint:** With `sonar.cxx.defines` and [[sonar.cxx.forceIncludes]] the [[predefined macro|Predefined Macros]] values can be redefined.

**Sample:**

The following macros from a header file

```C++
#define DEBUG 1
#define STRING "Hello"
#define SUM(a, b) ((a)+(b))
```

must be added to `sonar-project.properties` as follows:

```ini
sonar.cxx.defines=DEBUG 1 \n\
                  STRING "Hello" \n\
                  SUM(a, b) ((a)+(b)) \n\
```

- the maximum total number of characters is 4000
- additional blanks are removed
- `\n` is the separator
- backslash (`\`) at the end of the line is to split over multiple lines

<br>

**Automatically extract macros from the build system**

The _cxx plugin_ can also automatically extract include paths and macros from [MSBuild](https://github.com/dotnet/msbuild) .LOG files or [JSON Compilation Databases](https://clang.llvm.org/docs/JSONCompilationDatabase.html). More information can be found at the respective parameter [[sonar.cxx.msbuild.reportPaths]] or [[sonar.cxx.jsonCompilationDatabase]].
