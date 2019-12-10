# Tutorial

This section describes how to make a mixed diagram with classes, use cases, actors and notes. Here is the final diagram:

![TutorialFinal](pics/TutorialFinal.png)

### In the beginning, there was... nothing

Start with a blank diagram
File *New* or launch _PyUt_

## <a name="SECTION00062000000000000000">Class insertion</a>

The first step is to add the four classes to the diagram. Click on the class icon on the toolbar and place the `Vehicle` class in the top left corner. Now you should see the following class editor dialog:

![ClassEditor-Vehicle](pics/ClassEditor-Vehicle.png)

- Set the class name `Vehicle` and the stereotype`abstract`. 
- Next, set the class fields. To do this, click on the first `Add` button and enter the 
  - field name,  
  - type 
  - and default value (for the example, `maxSpeed - int`.  
- Click `Ok` to return to the class editor.
- Next, add the method, just like we do it for fields.  
- You may also add a description to your class with the button `Description...`. 
- Once you have entered all the parameters, click `Ok` to exit  the class editor.

You should see your first class  on your diagram.  Repeat the same steps to place other three classes on the diagram.

## <a name="SECTION00063000000000000000">Note insertion</a>

Ok, now we are ready to insert a note to describe the <font size="-1">Vehicle</font> class. Click on the note tool and place the note on the right of our considered class. Enter the note text and press <font size="-1">Ok</font>. You will see that you can't read the whole text in the note if the text is too long. Just resize the note to see all text.

## <a name="SECTION00064000000000000000">Actor and use case insertion</a>

We are now ready to place the actor and use cases to describe the interactions between users and the system. Just click the actor tool, place one and give him a sweet little name. Add two use cases on the right of the actor, with a little description of what the actor may do.

## <a name="SECTION00065000000000000000">Links</a>

In this section, we are going to make the links between our different components :

Class <font size="-1">Car</font> inherit from class <font size="-1">Vehicle</font> :

*   Click on the inheritance link button in the toolbar
*   Click on the class <font size="-1">Car</font>, then click on the class <font size="-1">Vehicle</font>

Now we have our first relationship.

By the same way, insert the next links :

*   Composition link from <font size="-1">Car</font> to <font size="-1">Wheel</font>.
*   Agregation link from <font size="-1">Car</font> to <font size="-1">Passenger</font> class.
*   Note link between <font size="-1">Vehicle</font> and the note
*   Association link between <font size="-1">Conductor</font> and the two use cases.

We can redefine or remove a link parameters by clicking the link.

Now we have a basic UML diagram. We can save it, print it, export it, or modify the different component by double-clicking on them.

## <a name="SECTION00066000000000000000">Saving...</a>

You can now save your diagram using the default _PyUt_ file format <font size="-1">.put</font> or use a plugin to export your diagram. Supported plugins are :

*   Import/Export XML
*   Import XMI
*   Import/Export Python (Reverse/Generation)
*   Import/Export Java (Reverse/Generation)
*   Export C++ (Generation)
*   Export BMP, JPG

## <a name="SECTION00067000000000000000">The end</a>

You did it ! We saw that creating a UML class diagram with _PyUt_ is easy !

