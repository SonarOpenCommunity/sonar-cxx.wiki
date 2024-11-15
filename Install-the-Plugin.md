***
                  Before you start, back up your SonarQube Database.
       Upgrade problems are rare, but you'll want the backup if anything does happen.

                      cxx-sslr-toolkit-x.y.z.jar is not a plugin.
                         Do not copy it to the plugins folder.
***

- Use the _cxx plugin_ [[Compatibility Matrix]] to select the correct plugin version for the _SonarQube_ version you are using. _SonarQube_ versions are based on different Java versions and also have different APIs and UIs.

  > **Hint:** The _cxx plugin_ competes with the _SonarCFamily plugin_ and is therefore not supported by _SonarSource_ in the Marketplace.

- Before upgrading an existing version, be sure to read [[Upgrade-the-Plugin]].

- Download one of the [released](https://github.com/SonarOpenCommunity/sonar-cxx/releases) JAR packages and copy it into the `SONARQUBE_HOME/extensions/plugins` directory.    Details can be found under [Install a Plugin, Manual Installation](https://docs.sonarqube.org/latest/setup/install-plugin/).
   - `sonar-cxx-plugin-x.y.z.jar`: is the _cxx plugin_
   - `cxx-sslr-toolkit-x.y.z.jar` is not a plugin. Do not copy it to the plugins folder.

- Restart the _SonarQube Server_ to load and activate the _cxx plugin_.

- Navigate to the [Marketplace](https://docs.sonarqube.org/latest/instance-administration/marketplace/) inside of _SonarQube_ (**Administration > Marketplace**). The _Marketplace_ should list `CXX (Community)` on the `Installed` tab.

- Discover and update the CXX-specific properties in: **Administration > General Settings > CXX** and **Administration > General Settings > CXX External Analyzers**.

- If you use the [[sonar.cxx.other.reportPaths]] sensor, you should configure the rules before scanning for the first time. Otherwise, any existing issues will be closed and displayed later in _New Code_.

- Also remember to check the _Quality Profile_ on a new _SonarQube Server_. [[Are the rules you are using enabled|Manage Quality Profiles]]?

- [SonarScanner version](https://docs.sonarsource.com/sonarqube/9.9/analyzing-source-code/scanners/sonarscanner/)
  - If you're running SonarQube 9.9 with Java 11 as scanner runtime environment, the latest compatible _SonarScanner version_ is 4.8.x.
  - Later 6.x _SonarScanner versions_ require Java 17 as runtime environment.
  - Install a Java version (e.g http://jdk.java.net/archive/) and update `JAVA_HOME` to point to the installation directory.

**Additional tools:**
- `cxx-sslr-toolkit-x.y.z.jar`: is an additional tool to create an AST from parsed source code. The tool is useful to create _XPath checks_ and to verify if the plugin can parse the source code.

> * **Hint**: cxx-sslr-toolkit-x.y.z.jar is not a plugin. Do not copy it to the _plugins_ folder. If the JAR file does not contain a SonarQube plugin, the following error message appears in the LOG file when the server is started: `ERROR Web server startup failed java.lang.NullPointerException: Plugin key is missing from manifest.`

