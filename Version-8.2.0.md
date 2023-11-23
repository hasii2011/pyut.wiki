# Pyut 8.2.0 Release Notes



This release was a longer time coming than recent release.  Them bump in versions number does not capture the
update.  Mainly because I rushed features in, I had some bugs that had crept in that were necessary to
correct.  This also meant that I had re-architect some of the plugins to allow faster and better feature implementation
and updates.   That work is not yet complete but, I have fixed the significant defects that had crept in.

Other significant updates

- PDF generation is much much better (See issues associated with PyUmlDiagrams)
- "Open Document" from Finder works as expected now
- Enforce source and destinations for Aggregations, Note Links, etc
- Then XML format has been revision'ed to Version 11;  Has more intuitve names
- All software components are now updated to Python 3.11.5
- Fixed bug where incorrect UML objects were deleted
- Fixed bug where Pyut allowed deletion of association Labels
- Fixed bug where association labels are not deleted when link is deleted




### Pyut

- [[#526](https://github.com/hasii2011/pyut/issues/526)](https://github.com/hasii2011/pyut/issues/526) Failed label delete causes diagram to be marked as "modified"
- [[#525](https://github.com/hasii2011/pyut/issues/525)](https://github.com/hasii2011/pyut/issues/525)  pyutplugins update
- [[#523](https://github.com/hasii2011/pyut/issues/523)](https://github.com/hasii2011/pyut/issues/523)  Aggregation linkage is backward
- [[#522](https://github.com/hasii2011/pyut/issues/522)](https://github.com/hasii2011/pyut/issues/522)  Deletion of object is whacked out
- [[#519](https://github.com/hasii2011/pyut/issues/519)](https://github.com/hasii2011/pyut/issues/519)  Fix Manual Test -- TestToolboxFrame
- [[#518](https://github.com/hasii2011/pyut/issues/518)](https://github.com/hasii2011/pyut/issues/518)  Fix app window does not come to forefront
- [[#517](https://github.com/hasii2011/pyut/issues/517)](https://github.com/hasii2011/pyut/issues/517)  Enforce that source of note link is note and destination is class
- [[#516](https://github.com/hasii2011/pyut/issues/516)](https://github.com/hasii2011/pyut/issues/516)  Sample Ogl/Pyut Model classes not working
- [[#515](https://github.com/hasii2011/pyut/issues/515)](https://github.com/hasii2011/pyut/issues/515)  Update to get V11 XML updates
- [[#514](https://github.com/hasii2011/pyut/issues/514)](https://github.com/hasii2011/pyut/issues/514)  Update to Python 3.11.5
- [[#513](https://github.com/hasii2011/pyut/issues/513)](https://github.com/hasii2011/pyut/issues/513)  Use updated version mechanism
- [[#512](https://github.com/hasii2011/pyut/issues/512)](https://github.com/hasii2011/pyut/issues/512)  Update Dependencies
- [[#510](https://github.com/hasii2011/pyut/issues/510)](https://github.com/hasii2011/pyut/issues/510)  Fix deprecated .makeSuite method call
- [[#509](https://github.com/hasii2011/pyut/issues/509)](https://github.com/hasii2011/pyut/issues/509)  Handle "open-document" Apple event.
- [[#312](https://github.com/hasii2011/pyut/issues/312)](https://github.com/hasii2011/pyut/issues/312)  Use standard unittest method to 'find' tests ✅


### PyutPlugins

[[#94](https://github.com/hasii2011/pyutplugins/issues/94)](https://github.com/hasii2011/pyutplugins/issues/94)  Update to new pyumldiagams
[[#93](https://github.com/hasii2011/pyutplugins/issues/93)](https://github.com/hasii2011/pyutplugins/issues/93)  Update .mypi.ini settings 🚨
[[#92](https://github.com/hasii2011/pyutplugins/issues/92)](https://github.com/hasii2011/pyutplugins/issues/92)  Mermaid Writer Bug
[[#88](https://github.com/hasii2011/pyutplugins/issues/88)](https://github.com/hasii2011/pyutplugins/issues/88)  Update to use standard artifacts for README
[[#87](https://github.com/hasii2011/pyutplugins/issues/87)](https://github.com/hasii2011/pyutplugins/issues/87)  Update to use my standard version mechanism
[[#86](https://github.com/hasii2011/pyutplugins/issues/86)](https://github.com/hasii2011/pyutplugins/issues/86)  Update dependencies
[[#85](https://github.com/hasii2011/pyutplugins/issues/85)](https://github.com/hasii2011/pyutplugins/issues/85)  Update to get V11 Writer
[[#83](https://github.com/hasii2011/pyutplugins/issues/83)](https://github.com/hasii2011/pyutplugins/issues/83)  Bump dependencies to OglAssociationUpdate
[[#82](https://github.com/hasii2011/pyutplugins/issues/82)](https://github.com/hasii2011/pyutplugins/issues/82)  IoXml plugin does not properly support non pretty print  bug

### OglIO

[[#50](https://github.com/hasii2011/oglio/issues/50)](https://github.com/hasii2011/oglio/issues/50)  V11 needs to handle None parameter default value
[[#49](https://github.com/hasii2011/oglio/issues/49)](https://github.com/hasii2011/oglio/issues/49)  Fix source and destination ID spelling for Sequence diagrams
[[#48](https://github.com/hasii2011/oglio/issues/48)](https://github.com/hasii2011/oglio/issues/48)  Stop using IDFactory
[[#47](https://github.com/hasii2011/oglio/issues/47)](https://github.com/hasii2011/oglio/issues/47)  Update XML golden files
[[#46](https://github.com/hasii2011/oglio/issues/46)](https://github.com/hasii2011/oglio/issues/46)  Fix Pyut XML
[[#45](https://github.com/hasii2011/oglio/issues/45)](https://github.com/hasii2011/oglio/issues/45)  Update Reader to read V11 .put files
[[#44](https://github.com/hasii2011/oglio/issues/44)](https://github.com/hasii2011/oglio/issues/44)  Missing package in setup.py 🚑
[[#43](https://github.com/hasii2011/oglio/issues/43)](https://github.com/hasii2011/oglio/issues/43)  Fix dependencies in setup.py
[[#42](https://github.com/hasii2011/oglio/issues/42)](https://github.com/hasii2011/oglio/issues/42)  Update dependencies
[[#41](https://github.com/hasii2011/oglio/issues/42)](https://github.com/hasii2011/oglio/issues/42)  Rename message attachment points on SDMessages
[[#40](https://github.com/hasii2011/oglio/issues/40)](https://github.com/hasii2011/oglio/issues/40)  Lollipop Interfaces Not Serialized to V11 XML
[[#39](https://github.com/hasii2011/oglio/issues/39)](https://github.com/hasii2011/oglio/issues/39)  V11 OglUseCases are missing OglActor
[[#38](https://github.com/hasii2011/oglio/issues/38)](https://github.com/hasii2011/oglio/issues/38)  Get V11 UnTangler
[[#37](https://github.com/hasii2011/oglio/issues/37)](https://github.com/hasii2011/oglio/issues/37)  Get Updated V10 Untangler
[[#36](https://github.com/hasii2011/oglio/issues/36)](https://github.com/hasii2011/oglio/issues/36)  Update for new OglAssociationLabel
[[#35](https://github.com/hasii2011/oglio/issues/35)](https://github.com/hasii2011/oglio/issues/35)  Oglio does not really support non-pretty printing
[[#34](https://github.com/hasii2011/oglio/issues/34)](https://github.com/hasii2011/oglio/issues/34)  OglText should contain PyutText not PyutNote
[[#33](https://github.com/hasii2011/oglio/issues/33)](https://github.com/hasii2011/oglio/issues/33)  Missing file name attribute V11 PyutClassToXml
[[#30](https://github.com/hasii2011/oglio/issues/30)](https://github.com/hasii2011/oglio/issues/30)  Update MultiLinkDocument.xml ✔️

### UnTanglePyut

[[#68](https://github.com/hasii2011/untanglepyut/issues/68)](https://github.com/hasii2011/untanglepyut/issues/68)  Untangle V11 PyutClass.fileName
[[#67](https://github.com/hasii2011/untanglepyut/issues/67)](https://github.com/hasii2011/untanglepyut/issues/67)  Finish untangling
[[#66](https://github.com/hasii2011/untanglepyut/issues/6)](https://github.com/hasii2011/untanglepyut/issues/6)  Source ID and Destination ID need to match v11 Writer in oglio
[[#65](https://github.com/hasii2011/untanglepyut/issues/65)](https://github.com/hasii2011/untanglepyut/issues/65)  Update dependencies
[[#64](https://github.com/hasii2011/untanglepyut/issues/64)](https://github.com/hasii2011/untanglepyut/issues/64)  Bug in V10 Untangle 🚑
[[#63](https://github.com/hasii2011/untanglepyut/issues/63)](https://github.com/hasii2011/untanglepyut/issues/63)  Extract UnTangling of OglClass to standalone untangler
[[#62](https://github.com/hasii2011/untanglepyut/issues/62)](https://github.com/hasii2011/untanglepyut/issues/62)  Make UnTangleOglLinks Common 👽
[[#61](https://github.com/hasii2011/untanglepyut/issues/61)](https://github.com/hasii2011/untanglepyut/issues/61)  Move _xmlVersion to Base class 👽
[[#60](https://github.com/hasii2011/untanglepyut/issues/60)](https://github.com/hasii2011/untanglepyut/issues/60)  Make common UntangleSequenceDiagram
[[#59](https://github.com/hasii2011/untanglepyut/issues/59)](https://github.com/hasii2011/untanglepyut/issues/59)  Make common UnTangleUseCaseDiagram
[[#58](https://github.com/hasii2011/untanglepyut/issues/58)](https://github.com/hasii2011/untanglepyut/issues/58)  Make common UnTanglePyut
[[#56](https://github.com/hasii2011/untanglepyut/issues/56)](https://github.com/hasii2011/untanglepyut/issues/56)  Update after use by oglio
[[#55](https://github.com/hasii2011/untanglepyut/issues/55)](https://github.com/hasii2011/untanglepyut/issues/55)  Rename packages by version
[[#54](https://github.com/hasii2011/untanglepyut/issues/54)](https://github.com/hasii2011/untanglepyut/issues/54)  Bump Dependencies ⬆️
[[#53](https://github.com/hasii2011/untanglepyut/issues/53)](https://github.com/hasii2011/untanglepyut/issues/53)  Recognize new Pyut XML Format

### Ogl

[[#86](https://github.com/hasii2011/ogl/issues/86)](https://github.com/hasii2011/ogl/issues/86)  Put in debug reporting for OglAssociationLabel
[[#82](https://github.com/hasii2011/ogl/issues/82)](https://github.com/hasii2011/ogl/issues/82)  Get better dependency 🚑
[[#81](https://github.com/hasii2011/ogl/issues/81)](https://github.com/hasii2011/ogl/issues/81)  Update dependencies
[[#80](https://github.com/hasii2011/ogl/issues/80)](https://github.com/hasii2011/ogl/issues/80)  Remove OglAssociationLabel.oglPosition
[[#79](https://github.com/hasii2011/ogl/issues/79)](https://github.com/hasii2011/ogl/issues/79)  Upgrade Unit Test Infrastructure 🎨⬆️
[[#78](https://github.com/hasii2011/ogl/issues/78)](https://github.com/hasii2011/ogl/issues/78)  Make Association Labels Real Components
[[#2](https://github.com/hasii2011/ogl/issues/2)](https://github.com/hasii2011/ogl/issues/2)   Update OglLink Hierarchy to accept positions

### PyutModel

[[#29](https://github.com/hasii2011/pyutmodel/issues/29)](https://github.com/hasii2011/pyutmodel/issues/29)  Update to pyproject.toml
[[#28](https://github.com/hasii2011/pyutmodel/issues/28)](https://github.com/hasii2011/pyutmodel/issues/28)  Update .mypi.ini 🚨
[[#27](https://github.com/hasii2011/pyutmodel/issues/27)](https://github.com/hasii2011/pyutmodel/issues/27)  Update to new packages
[[#26](https://github.com/hasii2011/pyutmodel/issues/26)](https://github.com/hasii2011/pyutmodel/issues/26)  Create an __version__ for pyutmodel



### PyUmlDiagrams

[[#72](https://github.com/hasii2011/pyumldiagrams/issues/22)](https://github.com/hasii2011/pyumldiagrams/issues/22)  Draw basic generalization/interface lines
[[#69](https://github.com/hasii2011/pyumldiagrams/issues/69)](https://github.com/hasii2011/pyumldiagrams/issues/69)  Fix BaseDiagram
[[#68](https://github.com/hasii2011/pyumldiagrams/issues/68)](https://github.com/hasii2011/pyumldiagrams/issues/68)  Update to include lollipop Interface and Note Links
[[#67](https://github.com/hasii2011/pyumldiagrams/issues/67)](https://github.com/hasii2011/pyumldiagrams/issues/67)  Finally draw association names and cardinality
[[#64](https://github.com/hasii2011/pyumldiagrams/issues/64)](https://github.com/hasii2011/pyumldiagrams/issues/64)  PDF associations are backwards 🐛
[[#63](https://github.com/hasii2011/pyumldiagrams/issues/63)](https://github.com/hasii2011/pyumldiagrams/issues/63)  Fix documenation to match new enumeration name
[[#62](https://github.com/hasii2011/pyumldiagrams/issues/62)](https://github.com/hasii2011/pyumldiagrams/issues/62)  The "ToDefinition" classes are not converting the visibility attribute
[[#61](https://github.com/hasii2011/pyumldiagrams/issues/61)](https://github.com/hasii2011/pyumldiagrams/issues/61)  Update unittests to check pdf lines and image lines ✔️ 🚧 ✅
[[#60](https://github.com/hasii2011/pyumldiagrams/issues/60)](https://github.com/hasii2011/pyumldiagrams/issues/60)  Convert to untangle
[[#58](https://github.com/hasii2011/pyumldiagrams/issues/58)](https://github.com/hasii2011/pyumldiagrams/issues/58)  Bad setup.py file
[[#57](https://github.com/hasii2011/pyumldiagrams/issues/57)](https://github.com/hasii2011/pyumldiagrams/issues/57)  Fix readthedocs failing
[[#56](https://github.com/hasii2011/pyumldiagrams/issues/56)](https://github.com/hasii2011/pyumldiagrams/issues/56)  Update PDF and Pillow
[[#55](https://github.com/hasii2011/pyumldiagrams/issues/5)](https://github.com/hasii2011/pyumldiagrams/issues/5)  Fix deprecated calls pkg_resources
[[#54](https://github.com/hasii2011/pyumldiagrams/issues/54)](https://github.com/hasii2011/pyumldiagrams/issues/54)  Fix long description error
[[#53](https://github.com/hasii2011/pyumldiagrams/issues/53)](https://github.com/hasii2011/pyumldiagrams/issues/53)  Use standard README artifacts and new package name
[[#52](https://github.com/hasii2011/pyumldiagrams/issues/52)](https://github.com/hasii2011/pyumldiagrams/issues/52)  Update deprecated call from pkg_resources import resource_filename
[[#51](https://github.com/hasii2011/pyumldiagrams/issues/51)](https://github.com/hasii2011/pyumldiagrams/issues/51)  Update Documentation 📝
[[#50](https://github.com/hasii2011/pyumldiagrams/issues/50)](https://github.com/hasii2011/pyumldiagrams/issues/50)  Update to use common stuff 🔨
[[#49](https://github.com/hasii2011/pyumldiagrams/issues/49)](https://github.com/hasii2011/pyumldiagrams/issues/49)  Cleanup new mypy errors 🚨
[[#45](https://github.com/hasii2011/pyumldiagrams/issues/45)](https://github.com/hasii2011/pyumldiagrams/issues/45)  Fix PDF generation when class methods are larger than the default
[[#41](https://github.com/hasii2011/pyumldiagrams/issues/41)](https://github.com/hasii2011/pyumldiagrams/issues/41)  Update to draw UML Note Shape ✨
[[#32](https://github.com/hasii2011/pyumldiagrams/issues/32)](https://github.com/hasii2011/pyumldiagrams/issues/32)  Fix Image Relationships ❇️

### Orthogonal

[[#18](https://github.com/hasii2011/orthogonal/issues/18)](https://github.com/hasii2011/orthogonal/issues/18)  Update dependencies                       
[[#17](https://github.com/hasii2011/orthogonal/issues/17)](https://github.com/hasii2011/orthogonal/issues/17)  Add our standard version maintenance idiom 
[[#16](https://github.com/hasii2011/orthogonal/issues/16)](https://github.com/hasii2011/orthogonal/issues/16)  Rename repository to match package name