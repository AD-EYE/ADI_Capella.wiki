One of the assets of using Capella as documentation over a collection of .png diagrams is the easy navigation that it provides between components. Although the diagrams does not change, there is an easy way to navigate in the Capella Model.

### Using the Semantic Browser
The Semantic Browser is a feature that allows the user to summarize all the information about the selected element. Among some less important elements, it provides:
* All incoming and outgoing exchanges (FE or CE)
* The allocated components
* The list of diagrams it is represented in
* Parents and/or child (for motherfunctions)
* Source and target (for FE or CE)
* ...

To open the semantic browser, simply right-click on any element. It is also available from the semantic browser itself, to easily navigate through the model, and thus through all the available diagrams.

![](images/Semantic.png)

The above example is from the page [ROS to Capella Convention](https://gits-15.sys.kth.se/AD-EYE/ADI_Capella/wiki/ROS-to-Capella-convention), where "Listener's nodes" is being looked at in the Semantic browser. Without looking at the diagram, it is clear that "Listener's node" is a motherfunction that can be broke down into /listener and /listener2. It is displayed in two different diagrams, one LAB (Logical Architecture Blank) (cf. ROS to Capella convention), and one LFBD (Logical Function BreakDown). Looking at the referencing elements, all topics are shown there (even if the duplicate /TopicA is hidden on the diagram !).
