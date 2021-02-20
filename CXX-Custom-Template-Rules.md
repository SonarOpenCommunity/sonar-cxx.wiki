Rule Templates are provided by plugins as a basis for users to define their own custom rules in _SonarQube_. To find templates, select the **Show Templates Only** facet from the the "Template" dropdown:

![CXX Rule Templates for Custom Rules](images/custom-rules.png)

The _cxx plugin_ allows to create additional rules for each tool repository via templates. This allows missing rules to be added to a repository as custom rules.

This method also allows to create new rules "on the fly" without a _SonarQube_ server restart. For this purpose, the _SonarQube_ WEB API and the corresponding commands can be used.

[Rule Templates and Custom Rules](https://docs.sonarqube.org/latest/user-guide/rules/) describes the procedure in detail.
