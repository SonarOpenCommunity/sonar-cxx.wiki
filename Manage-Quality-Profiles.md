[Quality Profiles](https://docs.sonarqube.org/latest/instance-administration/quality-profiles/) are a core component of _SonarQube_, since they are where you define sets of [Rules](https://docs.sonarqube.org/latest/user-guide/rules/) that when violated should raise issues on your codebase. _Quality Profiles_ are defined for individual languages.

Since the _cxx plugin_ contains a large number of sensors with over 4000 rules, all rules are initially deactivated in the default profile `Sonar way` for the programming language `CXX`. Enabling all rules would have a negative impact on the analysis performance and mostly only a subset is needed.

**Therefore, after installation, no sensor issues are displayed. To display issues, the corresponding rules must first be enabled in the Quality Profile being used by the project.**

In order to enable some rules, administrator have to initially activate rules in a copy of 'Sonar way':

1. To manage _Quality Profiles_, browse to the the _Quality Profiles_ page where you'll find _Quality Profiles_ grouped by language.

2. To make rule profile changes (create, edit or delete) users must be granted the _Administer Quality Profiles_ and Gates permission.

3. Then select the _CXX / Sonar Way_ profile and create your own profile via _extend_ or _copy_.

4. In the newly created _Quality Profile_, select _Activate More Rules_. Then _activate_ the rules you need. You can also add more rules at the same time via _Bulk Change_.

5. A project administrator can choose which profiles his project is associated with. Use this new _Quality Profile_ for your scan (e.g  _Choose the project -> Administration -> Quality Profiles_).





