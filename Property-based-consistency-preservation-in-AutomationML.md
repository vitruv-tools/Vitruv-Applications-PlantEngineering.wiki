The concept presented on this page, provides a possibility, to keep AutomationML models consistent. For this, properties of the model elements are used. The concept is implemented with the help of the [VITRUVIUS-Framework](https://github.com/vitruv-tools/Vitruv/wiki), which was developed at the [chair for software design and quality (SDQ)](https://sdq.ipd.kit.edu/home/) at Karlsruhe Institut of Technology (KIT).

# AutomationML

AutomationML is a standard, which is used in plant engineering. It uses three other standards, to represent several parts of a plant:
* CAEX (for the topology of a plant)
* COLLADA (for geometry and cinematics of a component)
* PLCopen (for the behaviour of a component)

AutomationML itself defines how these standards should be used and how they are connected. For this, it determines CAEX as the top-level-format. Then in an instance of CAEX references to COLLADA and PLCopen could be defined.

For more information on AutomationML, please have a look at the homepage of the [AutomationML consortium](https://www.automationml.org/o.red.c/home.html). 

# Concept

In AutomationML there are two characteristics, which have an impact on the consistency preservation:
* CAEX, COLLADA and PLCopen use implicit references
* CAEX is prototype based

To deal with these characteristics, we implement a concept, where several information, which are contained in the models and metamodels, are used. 

To keep a model consistent, even if the user typed in a reference, which is not valid, we reject the change or create a new element. With this new element, the reference is not invalid any longer. To decide, if we should reject the change or create a new element, we use the type of the reference (for example: refinement of a description, reuse of a definition, …) and the reason, why the reference is invalid (for example: the reference is not well formed, the referenced object has the wrong type, the referenced object is not existing, …). For each combination of type of reference and reason for invalid reference we developed a rule, which decide, if the change should be rejected or if the user should be asked, if he wants to create a new element.

In CAEX SystemUnitClasses are prototypes and InternalElements are clones. The way to keep these prototypes and clones consistent, is similar to the other part of the concept: to decide, how strong the necessary congruence between prototype and clone should be, we use the type of the affected prototype, the type of the affected clone and the type of the changed attribute. When the user creates a new prototype or clone, or add a new attribute, he also decides, what the respective type of the element is. To store this user input, we mark the elements in the model. For each change, which has an impact on the consistency between prototype and clone, we developed a rule, dependent of these respective types. The rules decide, if a change should be propagated to the clone/prototype or not. If no decision could be made, the user get asked. 

For more information on the concept, please have a look at: Andreas Lang. “Eigenschaftsbasierte Konsistenzerhaltung in AutomationML”. Masterarbeit. Karlsruher Institut für Technologie, 2019.

# Implementation

For the implementation of our concept, we used the VITRUVIUS framework and the reactions language. 

## Getting Started

To get started with the implementation, do the following steps:
1. Open an Eclipse instance
2. Install the following features of VITRUVIUS from the [update-site](https://vitruv-tools.github.io/updatesite/nightly) (help -> install new software):
    * Core Framework
    * Consistency Specification DSLs
    * DSLs runtime
3. Clone and import the [CAEX metamodel](https://github.com/kit-sdq/CAEXMetamodel3.0.git) (import -> git -> projects from git)
4. Clone and import the [COLLADA metamodel](https://github.com/kit-sdq/AutomationML-Collada-Metamodel)
5. Generate the editor code and the edit code for COLLADA (open the .genmodel file -> right click on the root element)
6. Clone and import the [PLCopen metamodel](https://github.com/kit-sdq/PLCOpenMetamodel.git )
7. Clone and import the [AML-Aggregator metamodel](https://github.com/kit-sdq/AutomationML-Aggregator-Metamodel)
8. Clone and import the following [Domains](https://github.com/vitruv-tools/Vitruv-Domains) from the bundles folder:
    * aml
    * caex
    * collada
    * plcopen
9. Run a new Eclipse instance (run -> run configurations)
10. In the new instance, import the following projects of the [plant-engineering application](https://github.com/vitruv-tools/Vitruv-Applications-PlantEngineering): 
    * tools.vitruv.applications.automationml
    * tools.vitruv.applications.automationml.utils

Please note: If you generate the model code for the COLLADA metamodel, you have to overwrite the class _ColladaPackageImpl_. Overwrite the attribute _PackageFilename_ with:
`protected String packageFilename = "../../../../../model/collada.ecore";`

## Create models

In the second Eclipse instance, create a new project, and then create example models as discribed below:

* aggregator model: File/New/Other/Aml_aggregator model
* caex model: File/New/Other/CAEX 3.0 model
* collada model: File/New/Collada model
* plcopen model: File/New/Other/Tc60201 model

## Details of the Implementation

As mentioned before, you have to use the project tools.vitruv.applications.automationml and the project tools.vitruv.applications.automationml.utils. The first project contains the consistency preservation, the second one provides some routines, to simplify the implementation.

The consistency preservation has a focus on CAEX, but also provides some reactions, to keep the main structure of a COLLADA or PLCopen model instance consistent. For CAEX, the implementation provides also consistency preservation of system class, role class and interface class libraries, of instance hierarchies and between prototypes and clones. In the reactions for consistency preservation of interface class and role class libraries, we also implemented a mechanism, that libraries and classes, which came along with AutomationML and contain the basic classes, cannot be changed. The handling of implicit references, you can see in almost all reactions, which are dealing with changes of references. 

To keep prototypes and clones consistent, we implement the rules, we developed. To store the marks, which describe the properties of a prototype, a clone and an attribute, we use the correspondence model of VITRUVIUS. We add for each prototype a correspondence to its library, for each clone a correspondence to its prototype and for each attribute to its prototype or clone. The mark is stored as tag on the correspondence.

Another important part of the implementation is the consistency preservation of the connections between a CAEX model instance and an instance of a COLLADA or PLCopen model. Theses connections are also implicit references using the path in the file system of the models, so there are no direct references between the connected models. This leads to several problems, so we created a new metamodel, called AML-Aggregator. This metamodel contains a root element project and container elements, which wrap the individual models and additional store the path in the file system of the models. So the AML-Aggregator metamodel provides a possibility, to connect directly all files together, which belong to an AutomationML project. 

The utils project contains some routines to simplify the implementation of the reactions of the consistency preservation. It provides routines to resolve implicit references and to search for specific elements in the metamodels. It also contains the strings, which are representing the marks for the concept, and the names of the basic role and interface classes and libraries. 