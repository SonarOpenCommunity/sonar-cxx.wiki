# Writing a SonarQube plugin in Java that uses SonarQube APIs to add new rules

The _Java API_ will be more fully-featured than what's available for [[XPath|CXX-Custom-XPath-Rules]], and is generally preferable. However, this comes with the overhead of maintaining a _SonarQube_ plugin (including keeping it up-to-date as APIs change, upgrading the plugin after releasing a new version).

Writing custom rules for C++ is a six-step process:

* Create a new _SonarQube_ plugin.
* Put a dependency on the API of the _cxx plugin_.
* Create as many custom rules as required.
* Generate the _SonarQube_ plugin (jar file).
* Place this jar file in the `SONARQUBE_HOME/extensions/plugins` directory.
* Restart _SonarQube Server_.

The description [Plugin Basics](https://docs.sonarqube.org/latest/extend/developing-plugin/) is a good starting point for writing your own extensions. In addition, [Adding Coding Rules](https://docs.sonarqube.org/latest/extend/adding-coding-rules/) gives further useful hints.

# Example Plugin

You can use https://github.com/SonarOpenCommunity/cxx-custom-checks-example-plugin as a base for your rules.
