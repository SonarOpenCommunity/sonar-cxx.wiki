Starting with _cxx plugin_ version 2.2 all CXX repositories contain a rule with the key `unknown`. By activating this rule, unknown rules in the reports are not discarded but mapped to this rule. This helps to identify unknown rules, e.g. from newer versions of a tool.

# Configuring your project

* To display issues, the corresponding rules must first be enabled in the Quality Profile being used by the project. [[Manage Quality Profiles]] explains the details.
* Activate the unknown rule in the repository for which you want to report unknown rules in SonarQube. The repositories are assigned to a sensor that is responsible for reading tool-specific reports (e.g. _Cppcheck_, _Clang-Tidy_, ...).

# Troubleshooting

* If no results are displayed after a successful scan, check [[Manage Quality Profiles]] first.
* If scanning is failing, check items listed under [[Troubleshooting Configuration]].
* If no issues are displayed for your source code in _SonarQube_, check the items listed under [[Troubleshooting Reports]].
* In the case of incomplete scans, [[Detect and fix parsing errors]] gives advice on how to fix this.

# Understanding the scanner .LOG file

The listing below shows an example of the contents of a scanner .LOG file and describes the specific steps. In order to get all required information, the [[debug information should be switched on|Get-Debug-Information]] during scanning.

If no rule is active for a sensor, the LOG file contains the following entry:
```
19 INFO: Indexing files...
```
If the `unknown` rule is not active, the mapping is switched off and the LOG file contains the following entry:
```
19 INFO: Indexing files...
```
If the `unknown` rule is active, the mapping is switched on and the LOG file contains the following entry:
```
19 INFO: Indexing files...
```
