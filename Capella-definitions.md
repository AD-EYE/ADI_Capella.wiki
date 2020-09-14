This page is meant to gather all the definition found in literature about Capella object. Refer to [ROS to Capella convention](https://gits-15.sys.kth.se/AD-EYE/ADI_Capella/wiki/ROS-to-Capella-convention) for a more detailed description of these objects while used with ROS.

Source : Model-based System and Architecture Engineering with the Arcadia Method - Jean-Luc Voirin

## PERSPECTIVE (chap. 2)
* **Operational analysis** : “What system users must achieve as part of their work or mission, and the associated
conditions, regardless of any solution – and particularly of systems that they will be able to use for this purpose.” (chap. 5)
* **System needs analysis** : “What the system must achieve for users”. The purpose of system needs analysis (referred to as SA further in the text) is to define the contribution expected of the system to users’ needs, as they are described
in the previous operational analysis (OA) and/or in the form of requirements expressed by the client. (chap. 6)
* **Logical Architecture** : “How the system will work to meet expectations”. The definition of the LA consists mainly of a comparison between the needs expressed in previous perspectives, a functional analysis describing the system behavior chosen to satisfy requirements, and a structural analysis intended to identify the components that will constitute the system, taking the chosen constraints and structuring principles into account. (chap. 7)
* **Physical architecture** : “How the system will be built”. The finalized architecture, commonly called physical architecture, defines the solution at a sufficient level of detail to specify the developments and acquisitions of all subsystems (or components) to be implemented, and to define and orientate the system integration, verification and validation (IVV) phases. (chap. 8)
* **Product building strategy** : “What is expected of each component, and the conditions of its integration into
the system”.

## FUNCTIONAL ANALYSIS 
* **Function** : A function is an action, an operation or a service performed by one of the key players (actors), the system or one of its components, contributing to its behavior. (chap. 4)

Personal note : According to what perspective they are in, Functions are called Logical Functions (Logical Architecture), System Functions (System needs analysis), Physical functions (Physical Architecture)... but they do not have the same properties ... Same for Logical Component, Physical component ... Looking at the tables given chapter 23 (or at the end of this wiki) is strongly advised.


* **Functional exchanges** : Functional exchanges assume explicit exchanges, whose nature is expressed through their name, between producer and consumer functions. A functional exchange is a possible interaction between a source function and a destination function, likely to transmit exchange items through their output and input ports, respectively.
A functional exchange is oriented: it links a single output port to a single input port. (chap. 17)
* **Behavioral Exchanges** : A functional exchange between two functions allocated to two behavioral components should be implemented by one and only one behavioral exchange between these two components. The behavioral exchange references all the functional exchanges it implements. (chap. 20)

* **Mother Function** : Several functions can be grouped into a mother function (they are then called
subfunctions, or daughter functions, of this function). Symmetrically, a function can
be refined into several functions. This grouping is not a strong structural
decomposition relationship; function grouping only forms a synthetic representation
of these, essentially for documentary purposes. Generally, in a finalized model only
the leaf functions (without subfunctions) refer to and carry the functional
description expected. 

## STRUCTURE ANALYSIS
* **Component** : A component is a constituent part of the system, contributing to its behavior and/or properties, along with other components and actors external to the system. (chap. 19)

Logical Component :  The system is broken down into principle components called logical components. The term “component” is understood here in the general sense, as a constituent of the system at this level; it can later be implemented as a subsystem (or several), equipment, one or more mechanical parts or assemblies, one or more electronic cards, a software program itself eventually distributed or even a human contributor. (chap.7 p.99)

* **Behavioral component** : A behavioral component is a system component, responsible for carrying out
some of the functions devolved to the system, by interacting with its other
behavioral components and external actors. (chap. 19)

* **Behavioral exchange** : A behavioral exchange is a possible interaction between a source behavioral component and a destination behavioral component, likely to transmit exchange items via their ports. (chap.19)

* **Hosting physical component** : A hosting physical component is a component hosting a number of behavioral components, providing them with the resources they require to function and to interact with their environment. (chap.19)

* **Physical Link** : A physical link is a means of communication, transport or routing between two
hosting physical components, used as a support for behavioral exchanges. (chap. 19)

## REPRESENTATION PRINCIPLE (chap. 20)
In principle, any function should be allocated to a behavioral component, itself hosted by a hosting component, which can be carried by the system or by an external actor. A simplification could authorize: 
* a function allocated directly to the system (only in system needs analysis) or to an actor;
* a behavioral component hosted directly by the system (only in logical architecture) or by an actor;
* a behavioral or physical port carried directly by the system (only in system needs analysis) or an actor.

![](images/Representation.png)

## Tables chapter 23
In Tables 23.3–23.5, the concepts added or renamed from one perspective to the next are given in bold.

![](images/Table1.png)
![](images/Table2.png)
![](images/Table3.png)

## Traceability between model elements
![](images/Table4.png)