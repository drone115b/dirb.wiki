## 1.1
* Bugfix to avoid unnecessary exception on bad creation expression
* Bugfixes related to attributes in creation expressions
* Bookmark, attribute and parameter operators in search expressions now use "glob" syntax (e.g. * and ?) for their arguments to allow for more powerful search expressions.
* Implemented search expression operators "not parameters", "not attributes" and "not bookmark".
* Removed search expression operators "not" and "pass".
* Introduced a new level type: FormattedLevel, to allow for more varied situations, for example, for directories that use compound parameters.

## 1.0
* Initial Release, server implementation, local and remote clients.