This release was timed to get back into quick release cycles with significant functionality.  This version includes an updated Python Reverse Engineering plugin.  In addition, to the previous ability to display inheritance in Pyut's UML diagrams, this version now has the following additional capabilities:

* Detects and creates general associations between classes.
* Detects and creates synthetic types created in Python code via the `NewType` construct.  These are also reported as associations if appropriate.
* Detects and properly represents Python enumerations in UML diagrams as classes with the `enumeration` stereotype

The above required a new Python 3.12 [Antlr](https://www.antlr.org) parser based on the official [Python PEG compiler grammar](https://github.com/kaby76/grammars-v4/tree/master/python/python3_12_0).  Also, it required two passes on the source code.

The following is the list of additional closed issues



## Pyut

[542](hasii2011/pyut/issue/542) Name an Interface as implements<br>
[541](hasii2011/pyut/issue/541) Preferences: Diagrams Directory Text Input not updated

## PyutPlugins
[110](hasii2011/pyutplugins/issue/110) Update LinkMakerMixin with temp fix<br>
[108](hasii2011/pyutplugins/issue/108) Get updated Python lexer/parser<br>
[99](hasii2011/pyutplugins/issue/ 99)  Python import should handle associations<br>
[95](hasii2011/pyutplugins/issue/95)   Python 3.12.0 parser (PEG)<br>

## OglIo
[55](hasii2011/oglio/issue/55)  Update Dependencies


## UntanglePyut
[76](hasii2011/untanglepyut/issue/76 ) Use common constants

## Ogl
[103](hasii2011/ogl/issue/103) OglInterface has undisplayed label

## Pyut Model V2

[5](hasii2011/pyutmodelv2/issue/5)   Add "enumeration" to PyutStereotype<br>
[4](hasii2011/pyutmodelv2/issue/4)   Add type PyutClasses to PyutClas<br>
[2](hasii2011/pyutmodelv2/issue/ 2)  Update codeallybasic dependency<br>
