The configuration parameter `sonar.cxx.metric.func.size.threshold` is used to configure the [[CXX Metrics]] `Big Functions ...`. The configuration can be done in the file `sonar-project.properties` or in the _SonarQube UI_ under **Administartion > Configuration > CXX**.

The parameter defines the threshold for `Big Functions ...`. Functions and methods with more lines of code are classified as 'big'.

The metric is displayed in the _SonarQube UI_ under **Project > Measures > CXX**.

**Example:**
```ini
sonar.cxx.metric.func.size.threshold=20
```
