**There are no easy way** of importing elements from a Capella project to another.
That being said, there are 2 main techniques to merge two or more project into one, according to Capella developers.

### 1. Using libraries
A Capella project can reference an unlimited amount of libraries. Once it is done, elements from the library can be drag and dropped on a diagram. However, by doing so it won't really add anything to the Capella model, but only references and dependencies to the library. That is why the common use of libraries is with REC/RPL (for RECord/REPlica) to instantiate a group of elements in the diagram.
Nonetheless, that implies a constant check for consistency between the library and the project. Even with read&write access, modifying the library element does not modify automatically the REP in the model.
Here are some resources found online to merge two projects together using library :
* [How to turn a Capella project into a library](https://polarsys.org/forums/index.php/m/2425/?srch=library#msg_2425)
* Manage references to libraries -> See Capella embedded documentation chapter "Library"
* Using REC/RPL to import element from the library -> See Capella embedded documentation chapter "Library"

### 2. Using the Diff/Merge tool
The Capella Diff/Merge tool basically is a classic merge tool for the EMF file (the file that store all the information about the model), but with a bunch of Capella-oriented modifications. As any merging tool, each merge could be really tricky.
To merge two projects together, make sure that both projects are in the workspace but closed (right-click -> close). Then follow the help on the Embedded documentation of Capella, chapter EMF-DiffMerge.

Please note that there are some drawbacks merging two projects like that :
* First, assuming two different teams are working on two different projects, merging too soon would be completely irrelevant : once the projects are merged, it is probably better that both teams continue their work on the merged file than on the previous separated ones. (The diff/merge tool could be reused to compute the changes on the same file... or the use of the Team for Capella plugin can be considered...)
* The Capella logical architecture needs a unique root logical component (such as ADI for the ADI files, RCVE for the RCVE file): Merging both files leads to a deletion of one of those, or more precisely to a rename of one into the other. It could be great to manually prepare those files to the merge, by putting each root component into another one, let's say "Autonomous car", for instance. 


