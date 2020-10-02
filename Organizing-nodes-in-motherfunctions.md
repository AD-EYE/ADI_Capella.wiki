At some point, even in a single component, there are a lot of functions (here nodes). It is way clearer to group then under motherfunctions.
That sorting is done in the Logical Function BreakDown diagram (LFBD). That diagram already exist in the ADI project, but it can be created as any other diagrams from the Capella Activity explorer.

### The LFBD diagram
This diagram is a little bit different from a LAB. Indeed there, **every logical function** must appear on that diagram. That means that you cannot "delete from diagram" only any of the functions displayed there. Moreover, every function in the model are automatically created in that file.
Here is the LFBD of the three nodes (/talker, /listener, /listener2) before any motherfunction is created.

![](images/LFBD.png)

To group both listeners under a single motherfunction, another function should be created. Then, using the palette, both child functions should be "contained in" the mother function.

![](images/LFBD2.png)

After that, while importing functions in a LAB, Capella will propose to add the new motherfunction as any other function. All the functional exchanges contained inside will be displayed automatically if it can be.

### Note
1. The only visual difference between a motherfunction and a leaf function in a LAB is that the motherfunction is written in italic. To improve that difference, the convention has been chosen to fill the motherfunction with a darker green (right-click > Format > Fill > green).
2. The same idea (motherfunction containing child function thanks to LFBD) exist for component in LCBD (Logical Component BreakDown). In there, every logical component in the model is displayed, and can be linked together with the "Contained in" relation.
3. One of the purpose of motherfunctions as we use it is to have a final diagram (in the ADI project, it is "ADI Structure Basic and MotherFunctions") that gives an overview of the whole system. Thus, only motherfunctions should appear there as well as leaf functions. But in order to provide a documentation as complete as possible, it is mandatory to define what is going on in each motherfunction in seperated diagram. The chosen convention is so to specify (with a good name) which diagram describe which function.                                                                                     