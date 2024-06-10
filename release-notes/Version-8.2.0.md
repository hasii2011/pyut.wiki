# Pyut 8.2.0 Release Notes



This release was a longer time delivering than most releases.  The bump in versions number does not capture the
update.  Mainly because I rushed features in, I had some bugs that had crept in that were necessary to
correct.  This also meant that I had re-architect some of the plugins to allow faster and better feature implementation
and updates.   That work is not yet complete but, I have fixed the significant defects that had crept in.

Other significant updates

- PDF generation is much much better (See issues associated with PyUmlDiagrams)
- "Open Document" from Finder works as expected now
- Enforce source and destinations for Aggregations, Inheritance, Interfaces and Note Links
- The XML format has been revision'ed to Version 11;  Has more intuitve names
- All software components are now updated to Python 3.11.5
- Fixed bug where incorrect UML objects were deleted
- Fixed bug where Pyut allowed deletion of association Labels
- Fixed bug where association labels were not deleted when the association link was deleted
- Fixed bug where moving links or OglAssociation labels did not mark the diagram as 'changed'

------

The following sections chronicle the specific issues that were fixed since the previous release.


### Pyut

[#530](https://github.com/hasii2011/pyut/issues/530) Handle splines when restoring a delete 🐛

[#529](https://github.com/hasii2011/pyut/issues/529) Link cardinalities not restored on undo of delete link 

[#528](https://github.com/hasii2011/pyut/issues/528) Problem undoing links with bends 🐛

[#526](https://github.com/hasii2011/pyut/issues/526) Failed label delete causes diagram to be marked as "modified"<br>
[#525](https://github.com/hasii2011/pyut/issues/525)  pyutplugins update<br>
[#523](https://github.com/hasii2011/pyut/issues/523)  Aggregation linkage is backward<br>
[#522](https://github.com/hasii2011/pyut/issues/522)  Deletion of object is whacked out<br>
[#520](https://github.com/hasii2011/pyut/issues/520) Deleting links does not delete labels <br>[#519](https://github.com/hasii2011/pyut/issues/519)  Fix Manual Test -- TestToolboxFrame<br>
[#518](https://github.com/hasii2011/pyut/issues/518)  Fix app window does not come to forefront<br>
[#517](https://github.com/hasii2011/pyut/issues/517)  Enforce that source of note link is note and destination is class<br>
[#516](https://github.com/hasii2011/pyut/issues/516)  Sample Ogl/Pyut Model classes not working<br>
[#515](https://github.com/hasii2011/pyut/issues/515)  Update to get V11 XML updates<br>
[#514](https://github.com/hasii2011/pyut/issues/514)  Update to Python 3.11.5<br>
[#513](https://github.com/hasii2011/pyut/issues/513)  Use updated version mechanism<br>
[#512](https://github.com/hasii2011/pyut/issues/512)  Update Dependencies<br>
[#510](https://github.com/hasii2011/pyut/issues/510)  Fix deprecated .makeSuite method call<br>
[#509](https://github.com/hasii2011/pyut/issues/509)  Handle "open-document" Apple event<br> [#505](https://github.com/hasii2011/pyut/issues/505) Nothing opens from Finder "Open with" <br>
[#312](https://github.com/hasii2011/pyut/issues/312)  Use standard unittest method to 'find' tests ✅<br>


### PyutPlugins

[#94](https://github.com/hasii2011/pyutplugins/issues/94)  Update to new pyumldiagams<br>
[#93](https://github.com/hasii2011/pyutplugins/issues/93)  Update .mypi.ini settings 🚨<br>
[#92](https://github.com/hasii2011/pyutplugins/issues/92)  Mermaid Writer Bug<br>
[#88](https://github.com/hasii2011/pyutplugins/issues/88)  Update to use standard artifacts for README<br>
[#87](https://github.com/hasii2011/pyutplugins/issues/87)  Update to use my standard version mechanism<br>
[#86](https://github.com/hasii2011/pyutplugins/issues/86)  Update dependencies<br>
[#85](https://github.com/hasii2011/pyutplugins/issues/85)  Update to get V11 Writer<br>
[#83](https://github.com/hasii2011/pyutplugins/issues/83)  Bump dependencies to OglAssociationUpdate<br>
[#82](https://github.com/hasii2011/pyutplugins/issues/82)  IoXml plugin does not properly support non pretty print  bug<br>

### OglIO

[#50](https://github.com/hasii2011/oglio/issues/50)  V11 needs to handle None parameter default value<br>
[#49](https://github.com/hasii2011/oglio/issues/49)  Fix source and destination ID spelling for Sequence diagrams<br>
[#48](https://github.com/hasii2011/oglio/issues/48)  Stop using IDFactory<br>
[#47](https://github.com/hasii2011/oglio/issues/47)  Update XML golden files<br>
[#46](https://github.com/hasii2011/oglio/issues/46)  Fix Pyut XML<br>
[#45](https://github.com/hasii2011/oglio/issues/45)  Update Reader to read V11 .put files<br>
[#44](https://github.com/hasii2011/oglio/issues/44)  Missing package in setup.py 🚑<br>
[#43](https://github.com/hasii2011/oglio/issues/43)  Fix dependencies in setup.py<br>
[#42](https://github.com/hasii2011/oglio/issues/42)  Update dependencies<br>
[#41](https://github.com/hasii2011/oglio/issues/42)  Rename message attachment points on SDMessages<br>
[#40](https://github.com/hasii2011/oglio/issues/40)  Lollipop Interfaces Not Serialized to V11 XML<br>
[#39](https://github.com/hasii2011/oglio/issues/39)  V11 OglUseCases are missing OglActor<br>
[#38](https://github.com/hasii2011/oglio/issues/38)  Get V11 UnTangler<br>
[#37](https://github.com/hasii2011/oglio/issues/37)  Get Updated V10 Untangler<br>
[#36](https://github.com/hasii2011/oglio/issues/36)  Update for new OglAssociationLabel<br>
[#35](https://github.com/hasii2011/oglio/issues/35)  Oglio does not really support non-pretty printing<br>
[#34](https://github.com/hasii2011/oglio/issues/34)  OglText should contain PyutText not PyutNote<br>
[#33](https://github.com/hasii2011/oglio/issues/33)  Missing file name attribute V11 PyutClassToXml<br>
[#30](https://github.com/hasii2011/oglio/issues/30)  Update MultiLinkDocument.xml ✔️<br>

### UnTanglePyut

[#68](https://github.com/hasii2011/untanglepyut/issues/68)  Untangle V11 PyutClass.fileName<br>
[#67](https://github.com/hasii2011/untanglepyut/issues/67)  Finish untangling<br>
[#66](https://github.com/hasii2011/untanglepyut/issues/6)  Source ID and Destination ID need to match v11 Writer in oglio<br>
[#65](https://github.com/hasii2011/untanglepyut/issues/65)  Update dependencies<br>
[#64](https://github.com/hasii2011/untanglepyut/issues/64)  Bug in V10 Untangle 🚑<br>
[#63](https://github.com/hasii2011/untanglepyut/issues/63)  Extract UnTangling of OglClass to standalone untangler<br>
[#62](https://github.com/hasii2011/untanglepyut/issues/62)  Make UnTangleOglLinks Common 👽<br>
[#61](https://github.com/hasii2011/untanglepyut/issues/61)  Move _xmlVersion to Base class 👽<br>
[#60](https://github.com/hasii2011/untanglepyut/issues/60)  Make common UntangleSequenceDiagram<br>
[#59](https://github.com/hasii2011/untanglepyut/issues/59)  Make common UnTangleUseCaseDiagram<br>
[#58](https://github.com/hasii2011/untanglepyut/issues/58)  Make common UnTanglePyut<br>
[#56](https://github.com/hasii2011/untanglepyut/issues/56)  Update after use by oglio<br>
[#55](https://github.com/hasii2011/untanglepyut/issues/55)  Rename packages by version<br>
[#54](https://github.com/hasii2011/untanglepyut/issues/54)  Bump Dependencies ⬆️<br>
[#53](https://github.com/hasii2011/untanglepyut/issues/53)  Recognize new Pyut XML Format<br>

### Ogl

[#90](https://github.com/hasii2011/ogl/issues/90)  Deprecated a few more methods<br>[#89](https://github.com/hasii2011/ogl/issues/89)  Moving association label fails to mark diagram as modified 🐛<br>[#86](https://github.com/hasii2011/ogl/issues/86)  Put in debug reporting for OglAssociationLabel<br>
[#82](https://github.com/hasii2011/ogl/issues/82)  Get better dependency 🚑<br>
[#81](https://github.com/hasii2011/ogl/issues/81)  Update dependencies<br>
[#80](https://github.com/hasii2011/ogl/issues/80)  Remove OglAssociationLabel.oglPosition<br>
[#79](https://github.com/hasii2011/ogl/issues/79)  Upgrade Unit Test Infrastructure 🎨⬆️<br>
[#78](https://github.com/hasii2011/ogl/issues/78)  Make Association Labels Real Components<br>
[#2](https://github.com/hasii2011/ogl/issues/2)   Update OglLink Hierarchy to accept positions<br>

### PyutModel

[#29](https://github.com/hasii2011/pyutmodel/issues/29)  Update to pyproject.toml<br>
[#28](https://github.com/hasii2011/pyutmodel/issues/28)  Update .mypi.ini 🚨<br>
[#27](https://github.com/hasii2011/pyutmodel/issues/27)  Update to new packages<br>
[#26](https://github.com/hasii2011/pyutmodel/issues/26)  Create an __version__ for pyutmodel<br>



### PyUmlDiagrams

[#72](https://github.com/hasii2011/pyumldiagrams/issues/22)  Draw basic generalization/interface lines<br>
[#69](https://github.com/hasii2011/pyumldiagrams/issues/69)  Fix BaseDiagram<br>
[#68](https://github.com/hasii2011/pyumldiagrams/issues/68)  Update to include lollipop Interface and Note Links<br>
[#67](https://github.com/hasii2011/pyumldiagrams/issues/67)  Finally draw association names and cardinality<br>
[#64](https://github.com/hasii2011/pyumldiagrams/issues/64)  PDF associations are backwards 🐛<br>
[#63](https://github.com/hasii2011/pyumldiagrams/issues/63)  Fix documenation to match new enumeration name<br>
[#62](https://github.com/hasii2011/pyumldiagrams/issues/62)  The "ToDefinition" classes are not converting the visibility attribute<br>
[#61](https://github.com/hasii2011/pyumldiagrams/issues/61)  Update unittests to check pdf lines and image lines ✔️ 🚧 ✅<br>
[#60](https://github.com/hasii2011/pyumldiagrams/issues/60)  Convert to untangle<br>
[#58](https://github.com/hasii2011/pyumldiagrams/issues/58)  Bad setup.py file<br>
[#57](https://github.com/hasii2011/pyumldiagrams/issues/57)  Fix readthedocs failing<br>
[#56](https://github.com/hasii2011/pyumldiagrams/issues/56)  Update PDF and Pillow<br>
[#55](https://github.com/hasii2011/pyumldiagrams/issues/5)  Fix deprecated calls pkg_resources<br>
[#54](https://github.com/hasii2011/pyumldiagrams/issues/54)  Fix long description error<br>
[#53](https://github.com/hasii2011/pyumldiagrams/issues/53)  Use standard README artifacts and new package name<br>
[#52](https://github.com/hasii2011/pyumldiagrams/issues/52)  Update deprecated call from pkg_resources import resource_filename<br>
[#51](https://github.com/hasii2011/pyumldiagrams/issues/51)  Update Documentation 📝<br>
[#50](https://github.com/hasii2011/pyumldiagrams/issues/50)  Update to use common stuff 🔨<br>
[#49](https://github.com/hasii2011/pyumldiagrams/issues/49)  Cleanup new mypy errors 🚨<br>
[#45](https://github.com/hasii2011/pyumldiagrams/issues/45)  Fix PDF generation when class methods are larger than the default<br>
[#41](https://github.com/hasii2011/pyumldiagrams/issues/41)  Update to draw UML Note Shape ✨<br>
[#32](https://github.com/hasii2011/pyumldiagrams/issues/32)  Fix Image Relationships ❇️<br>

### Orthogonal

[#18](https://github.com/hasii2011/orthogonal/issues/18)  Update dependencies<br>
[#17](https://github.com/hasii2011/orthogonal/issues/17)  Add our standard version maintenance idiom<br>
[#16](https://github.com/hasii2011/orthogonal/issues/16)  Rename repository to match package name<br>