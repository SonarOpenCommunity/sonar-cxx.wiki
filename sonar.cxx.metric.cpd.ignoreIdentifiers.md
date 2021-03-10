The configuration parameter `sonar.cxx.metric.cpd.ignoreIdentifiers` is used to configure the [metrics](https://docs.sonarqube.org/latest/user-guide/metric-definitions/) `Duplications` (Copy Paste Detection). The configuration can be done in the file `sonar-project.properties` or in the _SonarQube UI_ under **Administartion > Configuration > CXX**.

`sonar.cxx.metric.cpd.ignoreIdentifiers=True` ignores identifier value differences when evaluating a duplicate block e.g. variable names, methods names, and so forth.

```C++
int a = 1;
int b = 1; // with 'ignoreIdentifiers=True' detected as copy from line above
```

The metric is displayed in the _SonarQube UI_ under **Project > Measures > Duplications**.

**Example:**
```ini
sonar.cxx.metric.cpd.ignoreIdentifiers=False
```
