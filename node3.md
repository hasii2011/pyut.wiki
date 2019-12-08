[![next](next.png)](node4.html) [ ![up](up.png)](main.html) [ ![previous](prev.png)](node2.html) [ ![contents](contents.png)](node1.html) [ ![index](index.png)](index.html)  
**Next:** [UML reminder](node4.html) **Up:** [PyUt 1.4 help](main.html) **Previous:** [Introduction](node2.html)   **[Contents](node1.html)**   **[Index](index.html)**  

<a name="CHILD_LINKS">**Subsections**</a>

*   [Prerequisites](node3.html#SECTION00031000000000000000)
    *   [Windows](node3.html#SECTION00031100000000000000)
    *   [Linux](node3.html#SECTION00031200000000000000)  

*   [Installation](node3.html#SECTION00032000000000000000)
    *   [Windows](node3.html#SECTION00032100000000000000)

* * *

# <a name="SECTION00030000000000000000">_PyUt_ installation</a>

## <a name="SECTION00031000000000000000">Prerequisites</a>

### <a name="SECTION00031100000000000000"></a><a name="PREWIN"></a>  
Windows

You have two alternatives on Windows, download the executable file which is an installer (<font size="-1">PyutSetupXXX.exe</font>) or work with sources (or CVS files). First option will require nothing to be preinstalled. For the second alternative, you will have to install _Python 2.2_[<sup>1</sup>](footnode.html#foot171)and at least _wxPython 2.3.4_[<sup>2</sup>](footnode.html#foot172).

### <a name="SECTION00031200000000000000">Linux</a>

For Linux (or Unix) platform, you will need to have _Python 3,7_ and _wxPython 4.0.6_ installed. For download location, see Windows prerequisites.

## <a name="SECTION00032000000000000000">Installation</a>

### <a name="SECTION00032100000000000000">Windows</a>

You will have the choice to either use the source code or the installer for the Windows platform.

To use the source code directly, please read the paragraph below named "Generic install". The installer which you can download on _PyUt_'s web site is self-extracting : you'll simply need to execute the <font size="-1">.exe</font>, tell where to install _PyUt_ and start working with it.

#### <a name="SECTION00032110000000000000">Linux</a>

See "Generic install" below.

#### <a name="SECTION00032120000000000000">Generic install</a>

For the generic install, download the _PyUt_ source files (<font size="-1">.tar.gz</font>) and decompress them using : <font size="-1">tar xvzf distrib.tar.gz</font>. You can use WinZip (or Cygwin) for Windows platform.

#### <a name="SECTION00032130000000000000">CVS</a>

You can download the current development sources with the two following steps :

*   <font size="-1">cvs -d :pserver:anonymous@cvs.pyut.sf.net:/cvsroot/pyut login</font>
*   <font size="-1">cvs -z3 -d :pserver:anonymous@cvs.pyut.sf.net :/cvsroot/pyut co pyut</font>

To run _PyUt_, go in the directory <font size="-1">$PYUTPATH/src</font> [<sup>3</sup>](footnode.html#foot173) and type <font size="-1">python pyut.pyw</font> in a console or double-click on it in Windows.

* * *

[![next](next.png)](node4.html) [ ![up](up.png)](main.html) [ ![previous](prev.png)](node2.html) [ ![contents](contents.png)](node1.html) [ ![index](index.png)](index.html)  
**Next:** [UML reminder](node4.html) **Up:** [PyUt 1.4 help](main.html) **Previous:** [Introduction](node2.html)   **[Contents](node1.html)**   **[Index](index.html)**

<address>Dutoit Cedric 2003-06-29</address>