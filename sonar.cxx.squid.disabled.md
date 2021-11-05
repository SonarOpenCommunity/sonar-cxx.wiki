
# Configure _cxx plugin_

The configuration of the _Squid sensor_ is done with `sonar.cxx.squid.disabled` in the configuration file `sonar-project.properties` or _SonarQube UI_.

**Sample for sonar-project.properties:**

Disable parsing of source code, syntax highlighting and metric generation. The source files are still indexed, reports can be read and their results displayed. Turning off will speed up reading of source files. The default of the value is _False_.

```ini
sonar.cxx.squid.disabled=True
```