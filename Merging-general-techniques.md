There are no easy way of importing elements from a Capella project to another.
That being said, there are 2 main techniques to merge two or more project into one, according to Capella developers.

### 1. Using libraries
A Capella project can reference an unlimited amount of libraries. Once it is done, elements from the library can be drag and dropped on a diagram. However, by doing so it won't really add anything to the Capella model, but only references and dependencies to the library. That is why the common use of libraries is with REC/RPL (for RECord/REPlica) to instantiate a group of elements in the diagram.
Nonetheless, that implies a constant check for consistency between the library and the project. Even with read&write access, modifying the library element does not modify automatically the REP in the model.
Here are some resources found online to merge two projects together using library :
* [How to turn a Capella project into a library](https://polarsys.org/forums/index.php/m/2425/?srch=library#msg_2425) :
* Manage references to libraries -> See Capella embedded documentation chapter "Library"
* Using REC/RPL to import element from the library -> See Capella embedded documentation chapter "Library"

2. Using the Diff/Merge tool.


