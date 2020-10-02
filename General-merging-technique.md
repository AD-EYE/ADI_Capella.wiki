**There is no easy way** of importing elements from a Capella project to another.
That being said, there are techniques to merge two or more project into one, according to Capella developers.

## Using libraries
A Capella project can reference an unlimited amount of libraries. Once it is done, elements from the library can be dragged and dropped on a diagram. However, by doing so, it won't really add anything to the Capella model, but only references and dependencies to the library.

For the following instructions, the project P must be merged with project L. Project P will host the elements from project L, that is to say that project L must be turned into a library. 
Two cases : 1) That is the first time the two projects are being merged; or 2) The project L has been updated and the update must be propagated into project P which is already referencing project L.

Of course, always store a backup of everything as Capella can behave in some unfamiliar ways... especially before attempting to merge anything.

### Case 1 : First merge

1. First, turn project L into a library according to [this forum page](https://polarsys.org/forums/index.php/m/2425/?srch=library#msg_2425).
2. Open project P in Capella, in a given workspace.
3. Put project L which is now a library in the same workspace and open it in Capella as well.
4. With a right-click on Project P.aird, go to Librairies>Manage References... and add reference to Project L. (note : The Atrium Viewpoint require read and write access to the library).
5. The elements of Project L appear directly in the project explorer under Project P, and so you can freely import those elements in your diagrams.

### Case 2 : Update the library

1. First, rename the project L (for example into Project L2). To do so, in the Capella explorer, rename the .afm, .aird, .melodymodeller, and the folder.
2. Turn project L2 into a library according to [this forum page](https://polarsys.org/forums/index.php/m/2425/?srch=library#msg_2425).
3. Open project L2 in the workspace with Project P and Project L.
4. Select both Project L.aird and Project L2.aird with a control-click, then right-click>Compare With>Each other as Model. This will open the Diff/Merge Tool. Tag project L as modifiable, as the changes will be applied from L2 to L.
5. Review the changes in the Diff/Merge window. Do not modify the name of the library, let it be L.
6. Save when all the changes have been either ignored or applied. You can then close L2 and removed it from the workspace.

## Current state of the project
At the moment, ADI is the main project and is referencing the RCVE library with read and write access. That means that in the workspace both files can be modified while modifying only the ADI diagrams.
Note : for the Atrium viewpoint that might be used later, the library can be processed as well. All the generated objects will nonetheless be stored in the main project and not in a library EMF.


