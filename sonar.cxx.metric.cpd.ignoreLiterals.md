The configuration parameter `sonar.cxx.metric.cpd.ignoreLiterals` is used to configure the [metrics](https://docs.sonarqube.org/latest/user-guide/metric-definitions/) `Duplications` (Copy Paste Detection). The configuration can be done in the file `sonar-project.properties` or in the _SonarQube UI_ under **Administartion > Configuration > CXX**.

`sonar.cxx.metric.cpd.ignoreLiterals=True` ignores literal (numbers, characters and strings) value differences when evaluating a duplicate block. This means that e.g. foo=42; and foo=43; will be seen as equivalent.

```C++
int a = 1;
int a = 2; // with 'ignoreLiterals=True' detected as copy from line above
```

The metric is displayed in the _SonarQube UI_ under **Project > Measures > Duplications**.

**Example:**
```ini
sonar.cxx.metric.cpd.ignoreLiterals=False
```
