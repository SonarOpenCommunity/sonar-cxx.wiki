The configuration parameter `sonar.cxx.metric.func.complexity.threshold` is used to configure the [[CXX Metrics]] `Complex Functions ...`. The configuration can be done in the file `sonar-project.properties` or in the _SonarQube UI_ under **Administartion > Configuration > CXX**.

The parameter defines the threshold for `Complex Functions ...`. Functions and methods with a higher cyclomatic complexity are classified as 'complex'.

The metric is displayed in the _SonarQube UI_ under **Project > Measures > CXX**.

**Example:**
```ini
sonar.cxx.metric.func.complexity.threshold=10
```
