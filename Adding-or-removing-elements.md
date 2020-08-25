Inevitably, the project will evolve, and the whole system with it. The documentation should follow, ie. the Capella model must follow.

### Link between model and diagrams, deletion of elements
As it has been explained in [Capella general spirit](https://gits-15.sys.kth.se/AD-EYE/ADI_Capella/wiki/Capella-general-spirit), diagrams are not always complete, but the model is.
The only way of adding an element to the model is to add that element in a diagram. The place where this element is added is extremely important, as it will be registered as so in the model.
However, deleting an element from a diagram **does not delete that element from the model**. There are actually two different deletions methods :
* Delete from Diagram (simple red cross on the toolbar)
* Delete from Model (double red cross on the toolbar)
Even if the names are quite explicit, "Delete from Model" remove completely the element. Hopefully, Capella will warn you about it and about all the aftermath of your deletion (unlinked function exchanges, child function...).

![](images/deletion.png)

In the example above, a /listener node is being deleted from the model.

### Differences between creating and importing a LF/LC
The main tool to use to add or import element from the model is the palette on the right side of the screen. The palette is different from each type of diagram.

![](images/LAB_palette.png)

The above palette is the one for the Logical Architecture Blank, mainly used to document the project. Each category (component and function) is divided between two groups : the Capella element and some crossed out circle. Both add an element to the diagram, but only the actual element icon is adding a **new** element to the model. Indeed, the crossed out circle is only importing an element that is already in the model. That is extremely important if you want to link an existing logical function with a completely new one.
To add existing component to the diagram, by clicking the import methods and then clicking on a container, Capella will propose the elements that are stored in the model in that container. Just chose the element(s) that is (are) needed, as shown below.

![](images/import.png)

### Working diagram / documentation diagram
The tricky part of editing the model is that it has to be done in diagrams, as said above. However, diagrams are used as documentation, and so it might be inappropriate to modify too much one of those just to add/edit/remove some elements.

The solution is to create an auxiliary diagram on which you can easily work. There, relevant components and functions can be imported using the palette so that it create the necessary workspace for the addition/edition. By doing so, elements will be added to the model and then can be used anywhere else. After that, the modified diagram can just be deleted if it is not relevant enough for the documentation, as long as the element that have been modified stay in the Capella model.
