# Release Notes 7.8.0

This is a minor update.  Again mostly clean up across the pyut repositories to remove duplicate code in unit tests and functional code;  Additionally, the developer maintenance bash scripts which were just duplicated across repositories and were a maintenance headache have been replaced with  a common set of Python code.  The result is [buildlackey](https://github.com/hasii2011/buildlackey)

## Enhancements of Note

The big update was to make editing of individual UML elements undoable and redoable.  This match the capability of undoing the placing and creation of the UML elements themselves.

## Fixed Issues

### Pyut

* [497](https://github.com/hasii2011/pyut/issues/497) Make Edit Text Objects Undo'able
* [496](https://github.com/hasii2011/pyut/issues/496) Fix Dialog Tips to used SizedDialog
* [495](https://github.com/hasii2011/pyut/issues/495) Use common resource finding code ⚡
* [494](https://github.com/hasii2011/pyut/issues/494) Restructure source code to match buildlackey
* [493](https://github.com/hasii2011/pyut/issues/493) Update oglio dependency
* [471](https://github.com/hasii2011/pyut/issues/471) Implement a 'ModifyCommand'
* [411](https://github.com/hasii2011/pyut/issues/411) Move away from os.path use pathlib ♻️ 
* [389](https://github.com/hasii2011/pyut/issues/389) Remove all the exePath and sysPath manipulations

PyutPlugins

* [72](https://github.com/hasii2011/pyutplugins/issues/72) Update to generate Notes in mermaid plugin



Oglio



UnTanglePyut

* [48](https://github.com/hasii2011/untanglepyut/issues/48)Untangle XML Linefeed

Ogl



PyutModel

