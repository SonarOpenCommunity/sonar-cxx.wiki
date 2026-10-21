Use the _cxx plugin_ **Compatibility Matrix** to select the correct plugin version for the _SonarQube_ version you are using. _SonarQube_ versions are based on [different Java versions](https://docs.sonarsource.com/sonarqube-server/latest/setup-and-upgrade/installation-requirements/server-host/) and also have different APIs and UIs.

<table>
 <tr>
  <td><b>SonarQube<br>version</b></td>
  <td><b>Plugin<br>API</b></td>
  <td><b>Java<br>version</b></td>
  <td colspan="6"><b>cxx plugin<br>version</b></td>
 </tr>
 <tr>
  <td></td>
  <td></td>
  <td></td>
  <td><b>v1.3.3</b></td>
  <td><b>v2.0.x</b></td>
  <td><b>v2.1.x</b></td>
  <td><b>v2.2.x</b></td>
  <td><b>v2.3.x</b></td>
  <td><b>v2.4.x *</b></td>
 </tr>
 <tr>
  <td><b>6.7.x LTS</b></td>
  <td>-</td>
  <td>Java 8</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>7.9.x LTA</b></td>
  <td>-</td>
  <td>Java 11</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>8.9.x LTA</b></td>
  <td>-</td>
  <td>Java 11</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>9.9.x LTA</b></td>
  <td>-</td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>Community 25.1</b></td>
  <td>13.0.0.3026</td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>Server 2025.1.x LTA</b></td>
  <td>13.0.0.3026</td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>Community 25.8</b></td>
  <td>13.0.0.3026</td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>Server 2025.4.x LTA</b></td>
  <td>13.0.0.3026</td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>Community 26.1</b></td>
  <td>13.4.3.4290</td>
  <td>Java 21</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>Server 2026.1.x LTA</b></td>
  <td>13.4.3.4290</td>
  <td>Java 21</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>Community 26.1</b></td>
  <td>14.0.0.4498</td>
  <td>Java 21</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
 </tr>
 <tr>
  <td><b>Server 2026.1.x LTA</b></td>
  <td>14.0.0.4498</td>
  <td>Java 21</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
 </tr>
 <tr>
  <td><b>Community 26.9</b></td>
  <td>14.0.0.4498</td>
  <td>Java 21</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
 </tr>
 <tr>
  <td><b>Server 2026.5.x LTA</b></td>
  <td>14.0.0.4498</td>
  <td>Java 21</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
 </tr>
</table>

_- not tested_<br>
_* upcoming release_

**Download Links**

* [Download a SonarQube version](https://www.sonarqube.org/downloads/)
* [Download a cxx plugin version](https://github.com/SonarOpenCommunity/sonar-cxx/releases)
* [Latest snapshot](https://github.com/SonarOpenCommunity/sonar-cxx/releases)

**Plugin Compatibility (_cxx plugin_)**

As a general rule, only **LTS** versions are supported by the _cxx plugin_. Intermediate versions are often not stable enough and break API compatibility. The maintenance effort of all variants would be too high. We only do testing with the _Community_ version and assume that a _Server_ version is compatible if it use the same _Plugin API version_.

Please always review the [SonarQube Release Notes](https://docs.sonarsource.com/sonarqube-server/server-update-and-maintenance/release-notes) when upgrading to a new SonarQube version. These release notes include important information about **'Deprecations and Removals'**, which describe changes to features and API endpoints that may impact plugin compatibility. For further details, refer to the [Deprecation Policy](https://docs.sonarsource.com/sonarqube-server/server-update-and-maintenance/maintenance/deprecations/deprecation-policy).

**API Compatibility**

Breaking changes to the SonarQube API occur only when the major version changes.
As a result:
* Plugins should remain compatible with future versions of the API within the same major version.
* New APIs can be introduced in any release.
* Plugins may perform runtime version checks to determine whether newly introduced APIs are available, depending on the target platform.

**Plugin API Version Mapping**

An overview of SonarQube versions and their corresponding Plugin API versions can be found here:
* [SonarQube Plugin API Version Mapping](https://github.com/SonarSource/sonar-plugin-api?tab=readme-ov-file#sonarqube-server)
