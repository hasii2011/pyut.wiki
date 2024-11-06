# Release Notes

The primary enhancements to this version are:

- A new plugin that allows the developer to auto-create orthogonal routing lines. This new capability allows the developer to select the specific UML elements and lines that are considered by the algorithm.  This is very useful in that it minimizes the need to manually route lines.
- Pyut added an option to auto-resize classes to fit their contents
- Pyut added a sanity check to lollipop interfaces.  They are now correctly shared if multiple classes implement them.  This necessitated a change in the edit dialog for those types of interfaces
- Mermaid export now supports lollipop interfaces
- The layout save and restore plugin has been reactivated.  This allows a user to save a layout for a particular diagram and restore it at a later point.

See the [demonstration video](https://youtu.be/PCdCPIISgPo)

The following are the additional issues addressed in this release.

hasii2011/pyut
---------------------
&nbsp;
* [553](https://github.com/hasii2011/pyut/issues/553) Frame popup menu pops up after right click on class 
* [552](https://github.com/hasii2011/pyut/issues/552) Fix Application Startup in Developer Mode 
* [551](https://github.com/hasii2011/pyut/issues/551) Integrate new pyorthogonal router plugin capability 
* [548](https://github.com/hasii2011/pyut/issues/548) Use new common Preference framework 
* [543](https://github.com/hasii2011/pyut/issues/543) Fix TODO in BaseWxLinkCommand 
* [539](https://github.com/hasii2011/pyut/issues/539) PyutPreferences does not need to be a Singleton 
* [534](https://github.com/hasii2011/pyut/issues/534) Update our splash window 
* [533](https://github.com/hasii2011/pyut/issues/533) Add option to resize all classes to fit contents 
* [524](https://github.com/hasii2011/pyut/issues/524) move pyut.ini 
* [521](https://github.com/hasii2011/pyut/issues/521) Fix ActionHandler.updateTitle callback 🐛 
* [360](https://github.com/hasii2011/pyut/issues/360) Add Sanity Check for lollipop interfaces 🚸  


---------------------
hasii2011/pyutplugins
---------------------
&nbsp;
* [115](https://github.com/hasii2011/pyutplugins/issues/115) OrthogonalConnectorAdapter has hard coded value 
* [114](https://github.com/hasii2011/pyutplugins/issues/114) Create new Orthogonal Router Plugin 
* [113](https://github.com/hasii2011/pyutplugins/issues/113) Update PluginManager to raise error on plugin invocation exception 
* [112](https://github.com/hasii2011/pyutplugins/issues/112) Update ForceDirectedLayout 
* [109](https://github.com/hasii2011/pyutplugins/issues/109) Fix TODO in LinkMakerMixin 
* [105](https://github.com/hasii2011/pyutplugins/issues/105) Bring back Layout Save and Layout Apply Tool Plugins 
* [97](https://github.com/hasii2011/pyutplugins/issues/97) Update MermaidWriter to support lollipop interfaces 
* [47](https://github.com/hasii2011/pyutplugins/issues/47) Cannot load layout files 


---------------------
hasii2011/ogl
---------------------
&nbsp;
* [112](https://github.com/hasii2011/ogl/issues/112) Update RectangleShape.Inside() 
* [110](https://github.com/hasii2011/ogl/issues/110) Create OglPositions 
* [109](https://github.com/hasii2011/ogl/issues/109) OglLink.getAnchors returns None 
* [108](https://github.com/hasii2011/ogl/issues/108) Fix grammar errors 
* [107](https://github.com/hasii2011/ogl/issues/107) Update DiagramFrame 
* [106](https://github.com/hasii2011/ogl/issues/106) Update OglLinkFactory for new OglAssocation creation pattern 
* [105](https://github.com/hasii2011/ogl/issues/105) Remove OglAssociation.addLabelsToDiagram 💩 

---------------------

hasii2011/pyutmodelv2
---------------------
&nbsp;
* [6](https://github.com/hasii2011/pyutmodelv2/issues/6) Implement PyutInterface equality 


---------------------

hasii2011/py-orthogonal-routing
---------------------
&nbsp;
* [2](https://github.com/hasii2011/py-orthogonal-routing/issues/2) Expand configuration options 
* [1](https://github.com/hasii2011/py-orthogonal-routing/issues/1) Need a configuration class 


---------------------
