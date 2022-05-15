# Release Notes


### Significant updates for this version are:

* Our preferences file now ends in .ini instead of .dat;  It is in .ini format
* When you import Python code Pyut saves the code;  It restores it on export;  You can change the code in Pyut;  This is called round trip engineering for Python code
* Undo of a class when clicking on toolbar now works
* Undo of links now workq correctly
* Command-A is now "Select All" like most OS X applications
* Errors are now also logged to a Pyut rotating log file
* Adding of multiple lollipop interfaces to a class failed;  Fixed
* Selection of lollipop interfaces either by selection or single click causes them to turn red
* Resizing sequence diagram instances now correctly works




### The following is the complete resolved issues list



* [359](https://github.com/hasii2011/PyUt/issues/359) Fix warning in PyutLink.setType
* [358](https://github.com/hasii2011/PyUt/issues/358) Fix PyutVisibilityEnum.toEnum ♻️ 
* [357](https://github.com/hasii2011/PyUt/issues/357) Fix Dimensions.deSerialize ♻️ 
* [356](https://github.com/hasii2011/PyUt/issues/356) Fix PyutUtils.strFloatToInt 🎨 ✅ 
* [354](https://github.com/hasii2011/PyUt/issues/354) Adding 2nd Lollipop Interface fails 🐛 
* [352](https://github.com/hasii2011/PyUt/issues/352) Fix warnings in TestStackTraceFormatter ✅ 👽 
* [351](https://github.com/hasii2011/PyUt/issues/351) Rename GithubAdapter to GitHubAdapter ♻️ 
* [350](https://github.com/hasii2011/PyUt/issues/350) Fix mypy warnings in Unit tests 🚨 
* [349](https://github.com/hasii2011/PyUt/issues/349) Fix new mypy issues. 🚨 
* [348](https://github.com/hasii2011/PyUt/issues/348) Move Pyut.py to org.pyut. ♻️ 🎨 🚨 
* [347](https://github.com/hasii2011/PyUt/issues/347) Preferences rename .textFont to .textFontFamily  ♻️ 
* [346](https://github.com/hasii2011/PyUt/issues/346) OglInterface2 does not turn red when highlighted 🐛 🩹 
* [344](https://github.com/hasii2011/PyUt/issues/344) Update resources/Kudos.txt. 🥚 
* [343](https://github.com/hasii2011/PyUt/issues/343) TextFontEnum  should be in graphics model ♻️ 
* [342](https://github.com/hasii2011/PyUt/issues/342) Deprecate and remove factory method getPyutStereotype(name) ♻️ 
* [341](https://github.com/hasii2011/PyUt/issues/341) PyutSDInstance._instanceGraphicalType should be an enumeration
* [339](https://github.com/hasii2011/PyUt/issues/339) PyutText should not have graphical attributes 💥 
* [337](https://github.com/hasii2011/PyUt/issues/337) Model classes should not use preferences ♻️ 
* [336](https://github.com/hasii2011/PyUt/issues/336) Model classes should not use mediator ♻️ 🔥 
* [335](https://github.com/hasii2011/PyUt/issues/335) Correctly process exceptions from IOFile 🎨 
* [334](https://github.com/hasii2011/PyUt/issues/334) Remove ErrorManager Factory method
* [332](https://github.com/hasii2011/PyUt/issues/332) Write Error Manager logs to rotating log file ✨ 
* [329](https://github.com/hasii2011/PyUt/issues/329) Fix SD Instance Resize
* [325](https://github.com/hasii2011/PyUt/issues/325) "Command-A should be ""Select All"""
* [324](https://github.com/hasii2011/PyUt/issues/324) Fix TODOs in PyutMethod  🎨 
* [323](https://github.com/hasii2011/PyUt/issues/323) Fix TODO in PyutGloballyDisplayParameters 🎨 
* [322](https://github.com/hasii2011/PyUt/issues/322) Fix PyutParam TODO  🎨 
* [320](https://github.com/hasii2011/PyUt/issues/320) Deprecate the local code signing scripts 🔥 🔨 
* [318](https://github.com/hasii2011/PyUt/issues/318) OglToPyUmlDefinition error
* [317](https://github.com/hasii2011/PyUt/issues/317) Fix UmlClassDiagramsFrame(UmlDiagramsFrame).createInterfaceLink to use History Manager
* [316](https://github.com/hasii2011/PyUt/issues/316) Undo of class from toolbar does not work
* [315](https://github.com/hasii2011/PyUt/issues/315) Fix undo of links
* [308](https://github.com/hasii2011/PyUt/issues/308) Remove duplicate code from UmlClassDiagramsFrame.createInheritanceLink 🔥 
* [305](https://github.com/hasii2011/PyUt/issues/305) Remove deprecated methods 🗑️ 
* [303](https://github.com/hasii2011/PyUt/issues/303) Fix TODO in UmlClassDiagramsFrame
* [302](https://github.com/hasii2011/PyUt/issues/302) Make DTDParser not use static methods
* [300](https://github.com/hasii2011/PyUt/issues/300) Fix TODO in PyutPythonVisitor
* [299](https://github.com/hasii2011/PyUt/issues/299) Exporting/Importing Python code should include source code ✨ 
* [284](https://github.com/hasii2011/PyUt/issues/284) Pyut Preferences files should be a .ini file not a .dat file


