At the logical level where the project is currently modeled, it is relevant to compare the documentation to an rqt_graph. Indeed, all the nodes should be displayed, as well as their exchanges, that is to say their topics. Then, once the model is complete, it is easy to group nodes into motherfunctions (as it is down with namespace in the rqt) to keep a good readability.

### Logical Function (LF)
According to "Model-based System and Architecture Engineering with the Arcadia Method" by Pascal Roques (chapter 4):
> A function is an action, an operation or a service performed by one of the key players (actors), the system or one of its components, contributing to its behavior.

Thus the choice has been made to associate at the logical architecture layer nodes (from ROS) and logical functions (from Capella). Nonetheless, this is only true inside the ADI system, where such nodes exist. A logical functions outside ADI ("drive manually" for instance, in an external actor such as the driver) has no meaning as a node, but is still "an operation or a service performed by one of the key players".

### Functional Exchanges (FE)
Pascal Roques, same chapter :
> The outputs produced by a function are likely to be necessary to other functions, and its inputs may originate from the outputs of one or several other functions, and so on. These “producer to consumer” relationships between functions, called functional exchanges, thus gradually constitute a graph of functional dependencies or graph of data streams (commonly called “dataflow”), which constitute the first of the functional views under consideration.

Again, this seems to correspond to topic.

### MotherFunction
The definition of MotherFunction is less clear than FE and LC. The choice as been made to group some nodes into a motherfunction : the purpose of that is only to display a clearer representation.

### Logical Component (LC) and Component Exchange (CE)
Functions are also grouped in logical Component. Although those nodes are separated physically, there is a logical distinctions between  them. For instance, a logical function could belong to Autoware or to the safety channel, meanwhile there are still physically running on the same computer.
This distinction leads to communication between component. This is represented with Component Exchanges.