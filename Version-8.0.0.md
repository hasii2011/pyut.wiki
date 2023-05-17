# Release Notes 8.0.0

This release concentrated on upgrading pyut's kryponite, sequence diagrams.  They are cleaned up for now as editting various element now correctly works.  Additonally, pushed through a new Ogl default preference for text elements.  Finally, Pyut now correctly honors a new preference call start up directory.  This allows the designer to place his diagrams in a specific directory and have Pyut easily locate them.

## Behavior Change

* Pyut no longer allows multiple instances
* Pyut does not support _dark mode_, yet. This is not really a change, I am just documenting


## # Fixed Issues

* [507](https://github.com/hasii2011/pyut/issues/507) Update dependency to get fix
* [506](https://github.com/hasii2011/pyut/issues/506) Edit of of SDMessage pops up error dialog
* [503](https://github.com/hasii2011/pyut/issues/503) Rationalize directories
* [501](https://github.com/hasii2011/pyut/issues/501) Update Text Creation to use Default
* [500](https://github.com/hasii2011/pyut/issues/500) Cannot Edit Sequence Diagram Instance
* [499](https://github.com/hasii2011/pyut/issues/499) Update pyutplugins dependency
* [486](https://github.com/hasii2011/pyut/issues/486) Sequence Diagram does not save actor or text elements
