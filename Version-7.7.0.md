# Release Notes Version 7.7.0

This release focused on a bunch of internal improvements to remove duplicated code across the various shared dependencies.  However, there were still plenty of enhancements and bug fixes to keep us entertained

------

## Enhancements of Note

- Association links (composition/aggregation) now have moveable labels.  The source cardinality, destination cardinality and link names labels are now auto positioned.  However, the developer can move them to more asethetically pleasing positions
- Pyut via a new plugin supports exporting [Class Diagrams](https://mermaid.js.org/syntax/classDiagram.html) and [Sequence Diagrams](https://mermaid.js.org/syntax/sequenceDiagram.html) to the [Mermaid](https://mermaid.js.org) format

## Notable bug fixes

* The beta lollipop interface has been re-enabled
* The methods and paramters advanced list box selection not correctly diasable unavailable options
* We re-enabled the ability to view and edit method code


## Fixed Issues

### Pyut

* [492](https://github.com/hasii2011/PyUt/issues/492) Remove deprecated pkg_resources
* [491](https://github.com/hasii2011/PyUt/issues/491) Cleanup unused files
* [490](https://github.com/hasii2011/PyUt/issues/490) Update Unit Tests
* [489](https://github.com/hasii2011/PyUt/issues/489) Fix downstream deprecated methods
* [488](https://github.com/hasii2011/PyUt/issues/488) Fix icon path
* [487](https://github.com/hasii2011/PyUt/issues/487) Update hasiicommon dependency
* [485](https://github.com/hasii2011/PyUt/issues/485) Another Blunder - Forgot to do lollipop interfaces
* [484](https://github.com/hasii2011/PyUt/issues/484) Fix Shared Identifier names
* [483](https://github.com/hasii2011/PyUt/issues/483) PyutAdvancedListBox does not correctly disable buttons 🐛 
* [482](https://github.com/hasii2011/PyUt/issues/482) Use FileConfig for preferences
* [480](https://github.com/hasii2011/PyUt/issues/480) Add ability to prune recently opened file list ✨
* [479](https://github.com/hasii2011/PyUt/issues/479) "Put ""Code"" button back in DlgEditMethod 🐛 "
* [478](https://github.com/hasii2011/PyUt/issues/478) Use new UI components from hasiicommon
* [477](https://github.com/hasii2011/PyUt/issues/477) Use new Ogl Preferences 👽 
* [476](https://github.com/hasii2011/PyUt/issues/476) Bump dependencies
* [475](https://github.com/hasii2011/PyUt/issues/475) Export to Xml does not put in XML version
* [474](https://github.com/hasii2011/PyUt/issues/474) Put in try/catch in ProjectManager.openProject 🐛 
* [473](https://github.com/hasii2011/PyUt/issues/473) Cleanup UmlFrameShapeHandler cruft 🔥
* [470](https://github.com/hasii2011/PyUt/issues/470) Sequence Diagrams Broken 🐛 
* [469](https://github.com/hasii2011/PyUt/issues/469) Include new plugin preferences
* [468](https://github.com/hasii2011/PyUt/issues/468) Update dependencies
* [462](https://github.com/hasii2011/PyUt/issues/462) Use OglPreference for parameter name
* [461](https://github.com/hasii2011/PyUt/issues/461) Use New OglPreference in preferences dialog and in DlgEdit Class
* [442](https://github.com/hasii2011/PyUt/issues/442) Use wx.PreferencesEditor
* [338](https://github.com/hasii2011/PyUt/issues/338) Loading a file with multiple classes does not work 🐛 

### PyutPlugins

* [67](https://github.com/hasii2011/pyutplugins/issues/67) Create PDF export filename preference
* [65](https://github.com/hasii2011/pyutplugins/issues/65) Add Field support to Mermaid plugin
* [64](https://github.com/hasii2011/pyutplugins/issues/64) Create Preferences Sized Panel
* [63](https://github.com/hasii2011/pyutplugins/issues/63) Update TestGMLExporter 💄
* [62](https://github.com/hasii2011/pyutplugins/issues/62) Make BaseFormat Abstract
* [11](https://github.com/hasii2011/pyutplugins/issues/11) Update plugins to check for selected objects 🚸 



### Oglio
* [15](https://github.com/hasii2011/oglio/issues/15) Fix serialization and deserialization of PyutModifiers
* [19](https://github.com/hasii2011/oglio/issues/19) OglProject needs 1 more attribute

### UnTanglePyut

* [41](https://github.com/hasii2011/untanglepyut/issues/41) PyutModifiers do not deserialize correctly
* [39](https://github.com/hasii2011/untanglepyut/issues/39) Bug in untangleXml
* [37](https://github.com/hasii2011/untanglepyut/issues/37) ProjectInformation needs another attribute

### Ogl

* [59](https://github.com/hasii2011/ogl/issues/59) Update OglPreferences UI
* [52](https://github.com/hasii2011/ogl/issues/52) Need default parameter name preference
* [51](https://github.com/hasii2011/ogl/issues/51) Need a default field name preference

### PyutModel

Updated [PyutStereotype from standard UML Profile](https://github.com/hasii2011/pyutmodel/issues/21)



