The big updates were:
* Diagrams now have an optional and customizable background grid.  It is on by default
* Diagrams with large class diagrams displayed methods out of the UML box.  This was a bug in pyumldiagrams.  This required an update
* There was an annoying bug in that aggregation/composition lines.  On save and reload the diagrams displayed a default label on each association.
* There was a bug in Python reverse engineering.  The Antlr Pyut Visitor did not handle complex assignment in constructors.  Thus, we captured invalid instance variables.
* UML objects on the static diagrams now 'snap' to 'grid';  This is configurable option as is the grid size
* Small bug with the background grid; It may not redraw on a drag; Simple slightly scroll the window or navigate away;  Not sure if this is a wxpython or py2app bug

***

* [207](https://github.com/hasii2011/PyUt/issues/207) Clean up dead code
* [206](https://github.com/hasii2011/PyUt/issues/206) Fix DlgEditClass
* [205](https://github.com/hasii2011/PyUt/issues/205) Create New splash logo
* [204](https://github.com/hasii2011/PyUt/issues/204) Refactor resource images
* [202](https://github.com/hasii2011/PyUt/issues/202) Build a Better Python Stack Trace
* [200](https://github.com/hasii2011/PyUt/issues/200) Background draw bug on 'deployed' app
* [199](https://github.com/hasii2011/PyUt/issues/199) Add 'By-Class' method parameter display
* [198](https://github.com/hasii2011/PyUt/issues/198) Diagram generation not respecting field/method/stereotype display
* [196](https://github.com/hasii2011/PyUt/issues/196) Create Color Enum for Preferences Dialog
* [195](https://github.com/hasii2011/PyUt/issues/195) Rename non-conformant package
* [193](https://github.com/hasii2011/PyUt/issues/193) Breakup PyutPreferences
* [192](https://github.com/hasii2011/PyUt/issues/192) Implement Alignment Grid
* [191](https://github.com/hasii2011/PyUt/issues/191) Add New Preferences for Alignment Grid
* [190](https://github.com/hasii2011/PyUt/issues/190) Remove old code from DiagramFrame
* [189](https://github.com/hasii2011/PyUt/issues/189) Unit test for PyutObject
* [188](https://github.com/hasii2011/PyUt/issues/188) 'Align to Grid'
* [186](https://github.com/hasii2011/PyUt/issues/186) Fix aggregation/composition label bug
* [185](https://github.com/hasii2011/PyUt/issues/185) Update to include latest pyumldiagram
* [184](https://github.com/hasii2011/PyUt/issues/184) Fix bug in ReverseEngineerPython2
* [182](https://github.com/hasii2011/PyUt/issues/182) Make new Wiki Logo
* [113](https://github.com/hasii2011/PyUt/issues/113) Pycharm bug
* [92](https://github.com/hasii2011/PyUt/issues/92) Arrange Tests into packages

