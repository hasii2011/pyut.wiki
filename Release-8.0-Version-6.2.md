The big updates were:
* Diagrams now have an optional and customizable background grid.  It is on by default
* Diagrams with large class diagrams displayed methods out of the UML box.  This was a bug in pyumldiagrams.  This required an update
* There was an annoying bug in that aggregation/composition lines.  On save and reload the diagrams displayed a default label on each association.
* There was a bug in Python reverse engineering.  The Antlr Pyut Visitor did not handle complex assignment in constructors.  Thus, we captured invalid instance variables.

***


* [199](https://github.com/hasii2011/PyUt/issues/199) "Add ""By-Class"" method parameter display"
* [198](https://github.com/hasii2011/PyUt/issues/198) Diagram generation not respecting field/method/stereotype display
* [196](https://github.com/hasii2011/PyUt/issues/196) Create Color Enum for Preferences Dialog
* [195](https://github.com/hasii2011/PyUt/issues/195) Rename non-conformant package
* [193](https://github.com/hasii2011/PyUt/issues/193) Breakup PyutPreferences
* [192](https://github.com/hasii2011/PyUt/issues/192) Implement Alignment Grid
* [191](https://github.com/hasii2011/PyUt/issues/191) Add New Preferences for Alignment Grid
* [190](https://github.com/hasii2011/PyUt/issues/190) Remove old code from DiagramFrame
* [189](https://github.com/hasii2011/PyUt/issues/189) Unit test for PyutObject
* [186](https://github.com/hasii2011/PyUt/issues/186) Fix aggregation/composition label bug
* [185](https://github.com/hasii2011/PyUt/issues/185) Update to include latest pyumldiagram
* [184](https://github.com/hasii2011/PyUt/issues/184) Fix bug in ReverseEngineerPython2
* [113](https://github.com/hasii2011/PyUt/issues/113) Pycharm bug
* [92](https://github.com/hasii2011/PyUt/issues/92) Arrange Tests into packages