New code is code that you've recently added or modified. To ensure you focus your efforts on the right lines of code, _SonarQube_ will highlight technical debt (issues, code coverage, etc) [in the new code](https://docs.sonarsource.com/sonarqube/latest/core-concepts/clean-as-you-code/about-new-code/).

In pull requests, all code changes are considered new code. For branch and IDE, the new code definition setting tells _SonarQube_ which part of the code is considered new. 

Not all issues are assigned to new code. _SonarQube_ use an algorithm to determine whether an issue is new or existed previously. See [Issue identification mechanisms](https://docs.sonarsource.com/sonarqube/latest/user-guide/issues/solution-overview/) to learn how new issues are calculated.

> Hint: If you cannot find an issue under [['New code'|About new code]], also look under 'Overall code' to see if it is listed there.
