# Force Include

The _cxx plugin_ provides _force-including_ of header files. _Force-including_ files is sometimes a useful method for defining macros, types or compiler-specific extensions.

This option has the same effect as specifying the file with double quotation marks in an `#include` directive on the first line of every source file  When you add multiple files, they are included in the file to be compiled in the order in which they are listed, from left to right.

The search order for the header files is the same as the quoted include form. The order can be defined via [[sonar.cxx.includeDirectories]].

With [[sonar.cxx.forceIncludes]] and [[sonar.cxx.defines]] it is possible to override the [[predefined macro|Predefined Macros]] values.

**See also**
* [GCC --include](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html),
* [Visual Studio /FI](https://docs.microsoft.com/en-us/cpp/build/reference/fi-name-forced-include-file) or
* `cppcheck --include=<file>`



## Example

```
sonar.cxx.forceIncludes=VS10Macros.h,MyMacros.h
```

Original source code file:
```C++
// Comment
#include "stdafx.h"
#include "..."
...
// your source code ...
```

Resulting source code file:
```C++
#include "VS10Macros.h"
#include "MyMacros.h"
// Comment
#include "stdafx.h"
#include "..."
...
// your source code ...
```
