Following, we will present a list of useful examples, that can be used as a base to develop your own functionalities.

## Modeling
- **Create a new VariaMos model:** create a new model from scratch [here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-new-model-creation).
- **Create a popup to show information and a close button:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _xml()_.
- **Create a popup with a confirmation message:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _resetCurrent()_.
- **Create a popup which allows to upload a file and executes and action once is uploaded:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _import()_.
- **Create a button which allows to download a file:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _export()_.

## Modeling - VariaMos MxGraph
- **Add constraints when model elements are linked:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/FeatureModel.ts) -> check _this.setConstraints(constraints);_.
- **Add complex custom constraints when model elements are linked:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/component/ComponentModel.ts) -> check _customConstraintsRelations()_.
- **Add constraints when model elements are created:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/FeatureModel.ts) -> check _customConstraintsElementCreation()_.
- **Add new properties for a model element:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/elements/ConcreteElement.ts) -> check _this.setProperties(properties);_.
- **Create a custom action when a model element property value is changed:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/elements/ConcreteElement.ts) -> check _getOnChangeSelectedFunction()_.
- **Add custom styles for model relations:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/component/ComponentModel.ts) -> check _this.setRelationStyles(relationStyles);_.
- **Add new properties for model relations:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/FeatureModel.ts) -> check _this.setRelationProperties(relationProperties);_.
- **Define elements to be cloned:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/FeatureModel.ts) -> check _this.setElementClones(elementClones);_.
- **Specify overlays when the model is displayed:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/FeatureModel.ts) -> check _overlayStart()_.
- **Modify graph configuration only for the current model:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/FeatureModel.ts) -> check _customGraphConfig()_.
- **Add a constraint when a element property value is changed:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/elements/BundleElement.ts) -> check _restrictedHighRange()_.

## Modeling - VariaMos Custom Model Actions
- **Navigate through a model to find repeated labels over specific model elements:** it also put overlays on the repeated labels [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/FeatureModelActions.vue) -> check _checkUniqueLabels()_.
- **Navigate through a model to hide specific model relations:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/component/ComponentModelActions.vue) -> check _hideFragmentRelations()_.

## Modeling - VariaMosGraph classes
- **Modify predefined VariaMosGraph button actions:** [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/config/ConfigButtonActions.ts).

## External plugins - Backends
- **Create a button which makes a connection with a external plugin (backend):** REST GET action [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/component/custom/ComponentDerivation.vue) -> check _testComponentBackend()_ method.
- **Create a backend which receives the previous GET action:** [here](https://github.com/VariaMosORG/VariaMosComponentManagement/blob/main/src/main/java/variamos/componentmanagement/services/Home.java) -> check _home()_ method.
- **Create a button which makes a connection with a external plugin and send data:** REST POST action [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/component/custom/ComponentDerivation.vue) -> check _showFileCode()_ method.
- **Create a backend which receives the previous POST action:** [here](https://github.com/VariaMosORG/VariaMosComponentManagement/blob/main/src/main/java/variamos/componentmanagement/services/ComponentImplementation.java) -> check _getFile()_ method.

## Testing
- **Create a unit test:** check DOM text [here](https://github.com/VariaMosORG/VariaMos/blob/main/tests/unit/docs.spec.ts).
- **Create a complex unit test:** check DOM test, modify an input value, check vuex data stored [here](https://github.com/VariaMosORG/VariaMos/blob/main/tests/unit/config.spec.ts).
- **Create an integration test:** an integration test which creates a new project, and draws a model element [here](https://github.com/VariaMosORG/VariaMos/blob/main/cypress/integration/feature_model_spec.ts).
- **Create a complex integration test:** an integration test which discovers a new model, creates a new project, and draws a model element [here](https://github.com/VariaMosORG/VariaMos/blob/main/plugins/circle/tests/integration/circle_model_spec.ts).