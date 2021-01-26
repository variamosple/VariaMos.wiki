# VariaMosGraph

VariaMosGraph is the one of the most important classes under the VariaMos framework. This class is responsible for managing the models lifecycle. 
It is located in _src/assets/js/variamosgraph/VariaMosGraph.ts_. 

## Attributes
Next, we will present the VariaMosGraph attributes. Many of these attributes references mxGraph classes. This is due to VariaMos uses mxGraph library as a base to represent the VariaMos models.

- **graph (mxGraph object):** references the mxGraph object. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/view/mxGraph-js.html#mxGraph). **In fact, it is based on _ts-mxgraph_**. A Tiny Typescript Wrapper for mxGraph. More info [here](https://www.npmjs.com/package/ts-mxgraph)
- **model (mxGraphModel object):** references the mxGraphModel object. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/model/mxGraphModel-js.html)
- **keyHandler (mxKeyHandler object):** references the mxKeyHandler object. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/handler/mxKeyHandler-js.html#mxKeyHandler)
- **modelType (string):** represents the model ID or type - for example _feature_
- **className (string):** represents the model type but presented in a beautiful way - for example _FeatureModel_
- **currentProject (Project object):** references the current project which is stored in the browser memory. More info [here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-data-storage)
- **divContainer (HTMLElement):** references the div that displays the model graph.
- **divNavigator (HTMLElement):** references the div that displays the model navigation area.
- **divElements (HTMLElement):** references the div that displays the model elements area.
- **divProperties (HTMLElement):** references the div that displays the element properties area.
- **configButtonActions (ConfigButtonActions object):** references the configButtonActions object, which can be based on the default ConfigButtonActions class, or based on a custom class defined inside the _model/config_ folder. For example, the FeatureModel contains a _src/assets/js/variamosgraph/ConfigButtonActions.ts_ file which is loaded instead of the default _src/assets/js/custom_models/feature/config/ConfigButtonActions.ts_ file.
- **configElements (configElements object):** references the configElements object, which can be based on the default ConfigElements class, or based on a custom class defined inside the _model/config_ folder.
- **configProperties (configProperties object):** references the configProperties object, which can be based on the default ConfigProperties class, or based on a custom class defined inside the _model/config_ folder.
- **configKeys (configKeys object):** references the configKeys object, which can be based on the default ConfigKeys class, or based on a custom class defined inside the _model/config_ folder.
- **configRelations (configRelations object):** references the configRelations object, which can be based on the default ConfigRelations class, or based on a custom class defined inside the _model/config_ folder.
- **layers (string[]):** references the available layers/models for the current project. For example, _["feature", "component"]_
- **$store:** references the vuex application state. More info [here](https://vuex.vuejs.org/guide/)
- **$modal:** references the GlobalModal vue component. More info [here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-GlobalModal-Component)
- **modelUtil (ModelUtil object):** references the ModelUtil object. A class which contains useful functionalities for model navigation and searches.
- **configApp (configApp object):** references the current configApp object. More info [here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-data-storage)
- **customData (JSON):** references customData to maintain while navigating between models.
- **buttons (Button[] objects):** contains the model buttons information.

## Methods
Following we present some of the most important VariaMosGraph methods. Many getters and setters were avoided in this documentation.

- **initTreeModel:** initiliazes the main models tree structure (an XML element which is used to store the models info).
- **initializeGraph:** initializes the VariaMosGraph and call the main VariaMosGraph functions.
- **setGraph:** creates a new mxGraph object.
- **setKeys:** sets the keyboard actions.
- **setOverlay:** initializes the overlay function (if it is available for the current model).
- **setCustomGraphConfig:** initializes the custom graph config (if it is available for the current model).
- **setRelations:** configures the relations between the current model elements.
- **setMainCellText:** defines the default attribute to be shown is drawing area for each element (default is _label_).
- **hideAllLayers:** hides all the graph layers.
- **setCurrentLayer:** sets the current layer and unhides the current layer.
- **setButtonActions:** initiliazes the button actions (buttons above the drawing area).
- **setProperties:** configures the properties for each model element.
- **removeAllButtonEventListeners:** removes all button event listeners once the URL is changed.
- **setConfigModel:** establishes the main mxGraph configuration.
- **loadCurrentModelClasses:** loads and includes all the element classes for the current model.
- **setElements:** configures each element of the current model.
- **setConstraints:** establishes the constraints between the model elements.
- **setCustomShapes:** establishes the custom shapes for the current model (based on an XML file stored in _model/xml/custom_shapes.xml_).

# VariaMosGraph linked classes overview

Following we present a diagram that connects VariaMosGraph with other useful classes.

![VGraph](https://i.ibb.co/zr4g1YJ/Architecture-VGraph-overview.png)

# VariaMosGraph config classes overview

All the config classes can be customized inside each model folder. For example, if you want to customize the _src/assets/js/variamosgraph/ConfigButtonActions.ts_ inside the ComponentModel, you just need to create a new file here: _src/assets/js/custom_models/component/config/ConfigButtonActions.ts_ that extends the default ConfigButtonActions class.

Same approach can be applied to configKeys, configProperties, configElements, and configRelations. The next figure shows how those classes are linked to the model view.

![VGraphGraphical](https://i.ibb.co/R4cxYSs/Architecture-VGraph-overview-graphical.png)

### ConfigButtonActions
It defines the functions for each button presented in model button area.

###  ConfigRelations
It defines the behavior of the model element relations. Including constraints, styles, properties, and many more.

###  ConfigElements
It defines the behavior of the model elements. Including constraints, creation, clones, and many more.

### ConfigKeys
It defines the behavior of the keyboard actions.

### ConfigProperties
It defines the behavior of the model element properties and relation properties. Including styles, inputs, attributes, onChange actions, and many more.