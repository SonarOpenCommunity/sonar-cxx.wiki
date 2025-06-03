Use the _cxx plugin_ **Compatibility Matrix** to select the correct plugin version for the _SonarQube_ version you are using. _SonarQube_ versions are based on [different Java versions](https://docs.sonarsource.com/sonarqube-server/latest/setup-and-upgrade/installation-requirements/server-host/) and also have different APIs and UIs.

As a general rule, only **LTS** versions are supported by the _cxx plugin_. Intermediate versions are often not stable enough and break API compatibility. The maintenance effort of all variants would be too high.

* [Download a SonarQube version](https://www.sonarqube.org/downloads/)
* [Download a cxx plugin version](https://github.com/SonarOpenCommunity/sonar-cxx/releases)
* [Latest snapshot](https://github.com/SonarOpenCommunity/sonar-cxx/releases)

<table>
 <tr>
  <td><b>SonarQube version /<br>cxx plugin version</b></td>
  <td><b>Java<br>Version</b></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td></td>
  <td></td>
  <td><b>v0.9.1</b></td>
  <td><b>v0.9.5</b></td>
  <td><b>v0.9.8</b></td>
  <td><b>v1.3.0</b></td>
  <td><b>v1.3.3</b></td>
  <td><b>v2.0.x</b></td>
  <td><b>v2.1.x</b></td>
  <td><b>v2.2.x</b></td>
 </tr>
 <tr>
  <td><b>3.7.x (LTS)</b></td>
  <td></td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>4.5.x (LTS)</b></td>
  <td></td>
  <td>-</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
 </tr>
  <tr>
  <td><b>5.6.x (LTS)</b></td>
  <td></td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>6.7.x (LTS)</b></td>
  <td>Java 8</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>7.9.x (LTS)</b></td>
  <td>Java 11</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>8.9.x (LTS)</b></td>
  <td>Java 11</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
  <td>-</td>
 </tr>
 <tr>
  <td><b>9.9.x (LTS)</b></td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
  <td>X</td>
 </tr>
 <tr>
  <td><b>Community 25.1</b></td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
 </tr>
 <tr>
  <td><b>Server 2025.1 LTS</b></td>
  <td>Java 17</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>-</td>
  <td>X</td>
 </tr>
</table>

_- not supported_<br>
_* upcoming release_
