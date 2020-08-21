Capella is a tool made in order to ease the following of the Arcadia method.

### Arcadia Method
This method allows engineers to conduct the realization of a product, from the needs definition to the actual physical realization. There are a lot of resources online, starting with the [Capella website](https://www.eclipse.org/capella/arcadia.html) that explains how it is supposed to be followed.
However, the understanding of that method is not needed to use those files as documentation for the ADI project.

### The different method layers
There are 5 different layers in which a project could (and should) be modeled :
* Operational Need Analysis
* Functional/Non Functional Need Analysis
* Logical Architecture Design
* Physical Architecture Design
* Development Contracts

Thus, to describe the ADI project, the Capella model is made out elements at the Logical Level (Logical Architecture Design), as it is meant to describe software implementation (nodes) and "logical" exchanges between them (topic).

### Capella model vs. Capella diagrams
So many objects have been implemented at the Logical Level. When elements are implemented in Capella, they become part of the Capella model. this is visible in the tree at the left of the screen. However, it is not displayed in nice way, and its associations with other elements are not displayed neither. To make those information appear, an element must be displayed in a diagram. There are a bunch of different diagram, but only a very few are relevant enough for a general understanding.

![Great Capella screenshot](images/Model_and_diagram.PNG)

As you can see in the example above made with a "[LAB] Logical Architecture Blank", some Capella element have been added in the **model** (left), such as LogicalFunction1, LogicalFunction2, LogicalFunction3, LC1, LC2, LC3. However, in the **diagram**, LC1 his not displayed. That example underlines the fact that diagrams are just a way of showing the interactions and relations of a given set of Capella element, but are not always **exhaustive**. In fact, choosing what should be displayed on each diagram is an arbitrary choice made by the person creating the documentation. But the model is always complete.
That being said, if LC1 is added back to the diagram, Capella links everything according to the model :

![Great Capella screenshot](images/Model_and_diagram_2.PNG)

To sum up, what you see on a diagram is always true, but **there might be more than what is displayed**.


