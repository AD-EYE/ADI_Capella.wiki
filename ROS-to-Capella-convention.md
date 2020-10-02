This page described the Capella objects the way they are used in this model, to describe precisely a ROS project. For some wider definitions of all terms, in a strict way, refer to [Capella definitions](https://gits-15.sys.kth.se/AD-EYE/ADI_Capella/wiki/Capella-definitions).

At the logical level where the project is currently modeled, it is relevant to compare the documentation to an rqt_graph. Indeed, all the nodes should be displayed, as well as their exchanges, that is to say their topics. Then, once the model is complete, it is easy to group nodes into motherfunctions (as it is done with namespace in the rqt) to keep a good readability.

### Logical Function (LF)
According to "Model-based System and Architecture Engineering with the Arcadia Method" by Pascal Roques (chapter 4):
> A function is an action, an operation or a service performed by one of the key players (actors), the system or one of its components, contributing to its behavior.

Thus the choice has been made to associate at the logical architecture layer nodes (from ROS) and logical functions (from Capella). Nonetheless, this is only true inside the ADI system, where such nodes exist. A logical functions outside ADI ("drive manually" for instance, in an external actor such as the driver) has no meaning as a node, but is still "an operation or a service performed by one of the key players".

### Functional Exchanges (FE)
Pascal Roques, same chapter :
> The outputs produced by a function are likely to be necessary to other functions, and its inputs may originate from the outputs of one or several other functions, and so on. These “producer to consumer” relationships between functions, called functional exchanges, thus gradually constitute a graph of functional dependencies or graph of data streams (commonly called “dataflow”), which constitute the first of the functional views under consideration.

Again, this seems to correspond to topic.

### Basic example
Looking at the rqt_graph, we have one /talker node publishing on two topics on which /listener has subscribed.
The transposition in Capella is clear :

![](images/BasicExample.png)

Please note that, nonetheless, that representation is not flawless. If TopicA was listened by another node (/listener2), the functional exchange /TopicA must be duplicated from /talker to /listener2.

### MotherFunction
The definition of MotherFunction is less clear than FE and LC. The choice as been made to group some nodes into a motherfunction : the purpose of that is only to display a clearer representation. Motherfunctions are visually similar to any other function but have an _italic name_, but in addition to that, each motherfunctions has been manually darkened to be more visible.

### Logical Component (LC) and Component Exchange (CE)
Functions are also grouped in Logical Components. Although those nodes are not separated physically, there is a logical distinctions between  them. For instance, a logical function could belong to Autoware and another to the safety channel, meanwhile they are still physically running on the same computer. On the contrary, two nodes could be physically separated (drive PX2, current state of the project), but still belong to the same logical component.
This distinction leads to communication between components. This is represented with Component Exchanges.
Please also note that a logical function cannot exist outside a Logical component.

### Complete example
If /talker is part of the reception part of the project, whereas /listener1 and /listener2 are the first nodes of the "processing command" part, it can be modeled as :

![](images/CompleteExample.png)

Two logical components appeared, to underline the difference between the reception and the processing, along with a component exchange "data received". The colored dotted lines represent the allocation of the functional exchanges on a specific component exchange. TopicA is for instance realized by the CE "data received".
Note that as /listener1 and /listener2 have been grouped into "Listener´s nodes", all three topics goes into that motherfunction (name written in italic). But as /TopicA is redundant, we could consider to hide that FE.

Moreover, as the italic writing goes unnoticed quite easily, motherfunctions are manually painted in a darker green to prevent further confusion.