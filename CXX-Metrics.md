To evaluate the software, _SonarQube_ calculates [software metrics](https://en.wikipedia.org/wiki/Software_metric) and displays them under **Project > Measures**. The _cxx plugin_ supports besides the [SonarQube standard metrics](https://docs.sonarqube.org/latest/user-guide/metric-definitions/) further CXX specific metrics, which are listed under **Measures > CXX**.

| Measures > CXX | Description |
| --- | --- |
| Public API | Total number of publicly accessible Application Programming Interfaces (API). Files that are to be analyzed are defined via [[sonar.cxx.metric.api.file.suffixes]]. |
| Public Documented API (%) | Percentage of documented publicly accessible Application Programming Interfaces (API).<br>`Percentage = (Public API -  Public Undocumented API) /  Public API` |
| Public Undocumented API | Total number of **undocumented** publicly available Application Programming Interfaces (API). Files that are to be analyzed are defined via [[sonar.cxx.metric.api.file.suffixes]]. |
| Complex Functions | Number of functions with high [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity). You can define the threshold with [[sonar.cxx.metric.func.complexity.threshold]]. |
| Complex Functions (%) | Percentage of functions with high [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity).<br>`Percentage = Complex Functions / Functions` |
| Complex Functions Lines of Code | Lines of code in functions with high [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity). You can define the threshold with [[sonar.cxx.metric.func.complexity.threshold]]. |
| Complex Functions Lines of Code (%) | Percentage of lines of code in functions with high [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity).<br>`Percentage = Complex Functions Lines of Code / Lines of Code in Functions` |
| Big Functions | Number of functions with too many lines of code. You can define the threshold with [[sonar.cxx.metric.func.size.threshold]]. |
| Big Functions (%) | Percentage of functions with too many lines of codes.<br>`Percentage = Big Functions / Functions` |
| Big Functions Lines of Code | Lines of code in big functions. You can define the threshold with [[sonar.cxx.metric.func.size.threshold]]. |
| Big Functions Lines of Code (%) | Percentage of lines of code in big functions.<br>`Percentage = Big Functions Lines of Code / Lines of Code in Functions` |
| Lines of Code in Functions | Total number of lines of code within function bodies. |
| Duplications | For duplications (Copy Paste Detection) the _cxx plugin_ has two more settings:<br>- [[sonar.cxx.metric.cpd.ignoreLiterals]]: Ignores literal (numbers, characters and strings) value differences when evaluating a duplicate block. This means that e.g. foo=42; and foo=43; will be seen as equivalent.<br>- [[sonar.cxx.metric.cpd.ignoreIdentifiers]]: Ignores identifier value differences when evaluating a duplicate block e.g. variable names, methods names, and so forth. |
