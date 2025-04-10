This rule allows to define C++ rules with help of an XPath expression.

The rules must be written in [XPath](http://en.wikipedia.org/wiki/XPath) (version 1.0) to navigate the language's [Abstract Syntax Tree](http://en.wikipedia.org/wiki/Abstract_syntax_tree) (AST). For the _cxx plugin_ an SSLR Toolkit is provided to help you navigate the AST. Each language's SSLR Toolkit is a standalone application that displays the AST for a piece of code source that you feed into it, allowing you to read the node names and attributes from your code sample and write your XPath expression. Knowing the XPath language is the only prerequisite, and there are a lot of tutorials on XPath online (see http://www.w3schools.com/xpath/ for example).

* The proper CXX SSLR Toolkit can be downloaded from [cxx releases](https://github.com/SonarOpenCommunity/sonar-cxx/releases).
* For an introduction please also read page [Adding coding rules using XPATH](https://docs.sonarqube.org/latest/extend/adding-coding-rules/) from _SonarQube_.

Violations are created depending on the return value of the XPath expression. If the XPath expression returns:
* a single or list of AST nodes, then a line violation with the given message is created for each node
* a boolean, then a file violation with the given message is created only if the boolean is true
* anything else, no violation is created

Example: Create a warning if an identifier is shorter than 3 signs.

```Java
matchFilePattern = "";
xpathQuery = "//IDENTIFIER[string-length(@tokenValue)<3]";
message = "Use more meaningful identifier!";
```

```C++
void test()
{
  int i; // warning: Use more meaningful identifiers!"
  int value;
}
```
Resulting AST:

![grafik](https://github.com/SonarOpenCommunity/sonar-cxx/assets/6077367/f8407195-cdbf-4900-b51d-6f8c98ab0708)

Optional an Ant-style matching pattern (*matchFilePattern*) for the path can be defined. In case of an empty *matchFilePattern* all files are used.

Following **matchFilePattern** rules are applied:
```
? matches single character
* matches zero or more characters
** matches zero or more 'directories'
use always '/' as a directory separator
there must always be a root directory
```

Some examples of path patterns:
```
/**/*.cpp - matches all .cpp files in all directories (you have to define the root directory '/'), e.g. org/Foo.cpp or org/foo/Bar.cpp or org/foo/bar/Baz.cpp
/**/test/**/Foo.cpp - matches all 'Foo.cpp' files in directories with one 'test' directory in the path, e.g. org/test/Foo.cpp or org/bar/test/bar/Foo.cpp
org/T?st.cpp - matches org/Test.cpp and also org/Tost.cpp
org/*.cpp - matches all .cpp files in the org directory, e.g. org/Foo.cpp or org/Bar.cpp
org/** - matches all files underneath the org directory, e.g. org/Foo.cpp or org/foo/bar.jsp
org/**/Test.cpp - matches all Test.cpp files underneath the org directory, e.g. org/Test.cpp or org/foo/Test.cpp or org/foo/bar/Test.cpp
org/**/*.cpp - matches all .cpp files underneath the org directory, e.g. org/Foo.cpp or org/foo/Bar.cpp or org/foo/bar/Baz.cpp
```

# Adding your Rule to SonarQube Server

1. Log in as a quality profile administrator.
1. Go to the Rules page.
1. Select the language `CXX` to create the `XPath` rule.
1. Tick the Template criterion and select Show Templates Only.
1. Look for the `XPath` rule template (`cxx:XPath`).
1. Click on it to select it, then use the interface controls to create a new instance.
1. Fill in the form that pops up.
1. Once you've created your rule, you'll need to add it to a quality profile and run an analysis to see it in action.
