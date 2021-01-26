# VariaMos model main classes
There are two classes which are the most important classes that you need to extend, when you have to create a new model in VariaMos (see next figure).

![Model classes](https://i.ibb.co/9NfN7HW/Architecture-Model-overview-2.png)

## VariaMos use of MxGraph
VariaMos modeling is based on MxGraph, we recommend you to take a look of the [MxGraph Tutorial](https://jgraph.github.io/mxgraph/docs/tutorial.html). Because most of the VariaMos modeling features are based on the MxGraph elements. 
For example, VariaMos model elements represent _vertices_ (vertex) in the MxGraph vocabulary, and VariaMos model element relations represent _edges_ in the MxGraph vocabulary.

## Abstract Model Class
It is located in _src/assets/js/model/Model.ts_

### Attributes
A real example of the definition of these attributes can be found in the _src/assets/js/custom_models/feature/FeatureModel.ts_ file
- **type:** Defines the ID or type of the model. It should be defined using snake_case. For example, _feature_ which represents the FeatureModel.
- **elementClassNames:** Defines a list of the model element class names. For example, the FeatureModel contains four elements _["RootElement", "AbstractElement", "ConcreteElement", "BundleElement"]_
- **elements:** Contains a list of model element objects. For example, the FeatureModel contains in this variable four objects: (i) a RootElement object, (ii) an AbstractElement object, (iii) a ConcreteElement object, and (iv) a BundleElement object.
- **elementClones:** Defines if a model element should be cloned in another model (when it is created). For example, the ConcreteElement (of the FeatureModel) is cloned in the BindingFeatureComponentModel when a new ConcreteElement is created.
- **constraints:** Defines a set of relation rules between the model elements. For example, in the FeatureModel, the BundleElement can be only linked (related) with one AbstractElement or RootElement.
- **modelUtil:** Represents the ModelUtil class which contains a set of useful funcitonalities.
- **customElementTexts:** By default all model elements contain and display (in the modeling area) the value of a property called "label". This behavior can be changed in this attribute. For example, in the FeatureModel, the BundleElement displays by default the value contained in another property called "BundleType".
- **relationProperties:** By default all relations between model elements contain a property called "label". However, with this attribute you can extend those properties for your model element relations. For example, the FeatureModel extends the quantity of relation properties, and includes a new property called _relType_ for some of the model element relations.
   * **id:** represents the relation property id.
   * **label:** represents the relation property label.
   * **defValue:** represents the default value that is taken by this property.
   * **inputType:** represents the type of input in which this property will de displayed and modified. Available options are: (i) text, (ii) checkbox, (iii) select.
   * **inputValues:** represents the input select options. Only used for properties with inputType = select.
   * **display:** allows to define if the property will be displayed or not in the properties area. Available options are: (i) true or (ii) false.
   * **conditions:** allows to establish conditions to check if the property will be added or not to the relation. It is an array with three keys (i) "type" (and/or). "and" verifies that the both conditions are true (source and target). "or" verifies that one condition is true (source or target). (ii) "source" represents an array with the element sources of the relation that apply to include this property. (iii) "target" represents an array with the element targets of the relation that apply to include this property.
- **relationStyles:** By default all relations between model elements are represented as black arrows. However, you can extend this behavior. For example, the ComponentModel defines some red arrows for some specific relations.

### Methods
A real example of the definition of these methods can be found in the _src/assets/js/custom_models/feature/FeatureModel.ts_ file. Besides the getters and setters, we have the next useful methods.
- **overlayStart:** Allows to define custom overlays over the model elements. For example, the FeatureModel defines a green icon over the ConcreteElements which have the Selected property as true.
- **customConstraintsRelations:** Allows to define other complex relation restrictions that cannot be applied with the _constraints_ attribute. For example, the ComponentModel defines a restriction that one FragmentElement can only be linked (related) to one ComponentElement.
- **customConstraintsElementCreation:** Allows to define restrictions when a new element is created. For example, the FeatureModel defines a restriction that only one RootFeature can exist in a specific model. 
- **customGraphConfig:** Allows to define or override the Graph configuration.

## Abstract ModelElement Class
It is located in _src/assets/js/model/ModelElement.ts_

### Attributes
A real example of the definition of these attributes can be found in the _src/assets/js/custom_models/feature/elements/ConcreteElement.ts_ file
- **icon:** Represents the figure of the element. For example, it is _rectangle.png_ for the ConcreteElement
- **type:** Represents the ID or type of the element. For example, it is _concrete_ for the ConcreteElement
- **width:** Represents the width of the element. For example, it is _100_ for the ConcreteElement
- **height:** Represents the height of the element. For example, it is _35_ for the ConcreteElement
- **style:** Represents the style of the element (more info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/view/mxStylesheet-js.html)). For example, it is _shape=ellipse_ for the BundleElement
- **label:** Represents the label or text of the element. For example, it is _Concrete Feature_ for the ConcreteElement
- **properties:** Contain a set of properties that should be added to the current element. For example, all ConcreteElements will contain a _Selected_ property (which is a checkbox, and its default value is false).
   * **id:** represents the element property id.
   * **label:** represents the element property label.
   * **defValue:** represents the default value that is taken by this property.
   * **inputType:** represents the type of input in which this property will de displayed and modified. Available options are: (i) text, (ii) checkbox, (iii) select.
   * **inputValues:** represents the input select options. Only used for properties with inputType = select.
   * **disabled:** allows to define if the property will be disabled or not in the properties area. Available options are: (i) true or (ii) false.
   * **display:** allows to define if the property will be displayed or not in the properties area. Available options are: (i) true or (ii) false.
   * **onChange:** allows to define a custom function that is executed when the property value is changed.
   * **onChangeRestrictive:** allows to define a custom function that returns a boolean, which indicated if the new value is allowed or not for the current value change.
   * **displayCheckProperty:** allows to define a restriction, that the current property will be displayed based on checking other property. This key is used in combination with "displayIfValue".
   * **displayIfValue:** allows to define a restriction, that the current property will be displayed based on the value of displayCheckProperty, which should match, the value defined in this key.
- **currentModel:** Represents the Model which is connected to the current ModelElement. For example, it is _FeatureModel_ for the ConcreteElement

### Methods
A real example of the definition of these methods can be found in the _src/assets/js/custom_models/feature/elements/ConcreteElement.ts_ file. The ModelElement abstract class only contains getters and setters. However, as show in the ConcreteElement file, you can extend and create new methods when needed.

## Model elements represented graphically
The next figure shows how the model elements are linked to the VariaMos model view

![ModelGraphical](https://i.ibb.co/5MFVjPM/Architecture-Model-overview-graphical.png)