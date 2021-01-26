# Component model
A component model is a model which allows to define the structure of the reusable domain components under a SPL approach. This component model was designed to provide support to SPLs developed under a fragment-oriented programming approach.

There is a paper in which we detail how to use this component model in combination with FragOP. More information [here](https://www.researchgate.net/publication/333847321_Extending_FragOP_Domain_Reusable_Components_to_Support_Product_Customization_in_the_Context_of_Software_Product_Lines).

# Component model elements

## Elements
- **Component:** represents SPL reusable domain components and contains a label that represents a folder in which the component is stored.
- **File:** represents a domain file. A domain file is a basic element of which most software components are made up; for instance, HTML, CSS, JavaScript, Java, and JSP files.
  - **Filename:** represents the real file name.
  - **Destination:** represents the destination in which the file will be derived.
- **Fragment:** a fragment is a special type of file which alters the application code.
  - **Filename:** represents the real fragment file name.
- **Customization file:** a customization file is a file which specifies the domain files (for the current domain component) that should be customized.

## Cloned elements
- New _component_ elements are cloned into the [Binding Feature Component model](https://github.com/VariaMosORG/VariaMos/wiki/Models-%E2%80%90-Binding-Feature-Component-model) (if it is available).

# Component relations

## Relations
- A _fragment_ should be linked with its parent _component_ (the component in which the fragment is stored).
- A _customization file_ should be linked with its parent _component_ (the component in which the customization file is stored).
- A _file_ should be linked with its parent _component_ (the component in which the file is stored).
- A _fragment_ can be linked with the _files_ that the fragment alters (this relations is marked with a dashed red arrow).

## Constraints
- A _component_ cannot have a parent.
- A _fragment_ can only be linked with one _component_. But it also can be linked to multiple _files_.
- A _file_ can only be linked with one _component_.
- A _customization file_ can only be linked with one _component_.
- A _component_ can only have one _customization file_ as child.

# Component model actions

## Model actions
- **Hide all fragment alter relations:** fragments can be linked to files, which allows to specify which files are altered by each fragment. Those relations are marked as dashed red arrows. This options hide all those relations.
- **Show all fragment alter relations:** fragments can be linked to files, which allows to specify which files are altered by each fragment. Those relations are marked as dashed red arrows. This options show all those relations.
- **Show alter relations for current fragments:** fragments can be linked to files, which allows to specify which files are altered by each fragment. Those relations are marked as dashed red arrows. This options show those relations but only for the selected fragments.

## Derivation actions
Derivation actions are only available if the [external plugin FragOP](https://github.com/VariaMosORG/VariaMos/wiki/External-Plugins-%E2%80%90-Fragment%E2%80%90oriented-programming-(FragOP)) is available. The documentation of all those actions can be found [here](https://github.com/VariaMosORG/VariaMos/wiki/External-Plugins-%E2%80%90-Fragment%E2%80%90oriented-programming-(FragOP)).