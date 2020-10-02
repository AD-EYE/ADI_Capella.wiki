At the current time, this repository contains two branches : Atrium_process and ADI_and_RCVE.

* Atrium_process contains the merge of the Capella model of ADI and the RCVE library. On top of that, the release version [v1.0.0] of the Atrium viewpoint is packaged into the Capella software, and some Atrium elements have already been created and processed (currently, only the Failure Mode "Component suddenly stops" is partially processed).

* ADI_and_RCVE contains the merge of the Capella model of ADI and the RCVE library only. While the Atrium viewpoint is still packaged in the Capella software, it has never been launched.

## Purge Atrium data from a project
Once a model is populated with some Atrium elements, you can at any time chose to delete from the model all Atrium-related objects, such as CFA, Assumptions etc...

To do so, make sure that the Viewpoint manager is diplayed and then right click on Atrium -> Unreference. This will delete instantly all elements in the .melodymodeller file that are linked to the viewpoint.

Basically, this "Unreference" step is the only thing that differentiate one branch from the other.