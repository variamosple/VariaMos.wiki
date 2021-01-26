## GlobalModal

The GlobalModal component is used as a Vue plugin, which is available in entire VariaMos application. It is a Vue Component which allows to display a popup with useful functionalities.

## Attributes
Next, we will present the GlobalModal attributes.

- **title:** references the global modal header title.
- **mainAction:** specifies an action (function) that will be executed if the modal confirm button is clicked.
- **secondaryAction:** specifies an action (function) that will be executed if the modal close button is clicked.
- **secondaryMessage:** specifies if the modal should disappear (false) or not (true) once the confirm action is finished.
- **spinnerActive:** specifies if the modal spinner should be displayed while the main or secondary actions are running.

## Methods
Next, we will present the main GlobalModal methods.
* **setData:** initialize the modal. Following, we will explain the received parameters.
  * **type:** specifies the modal type. Available types are: (i) default or not defined which is 'primary', (ii) 'error', (iii) 'success', or (iv) 'warning'.
  * **title:** specifies the modal header title.
  * **content:** specifies the modal body content.
  * **buttonType:** specifies if modal only contains a close button ('normal') or if it contains a confirm button ('confirm').
  * **mainAction:** specifies if the modal contains a mainAction.
  * **secondaryAction:** specifies if the modal contains a secondaryAction.

## Useful examples

* **Modal with a body message and only a close button:** can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/views/Projects.vue) -> check _createProject()_ method.
* **Modal with custom HTML body and only a close button:** can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _xml()_ method.
* **Modal with a confirm button and a confirm action:** can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/views/Projects.vue) -> check _removeProject()_ method.
* **Modal with a confirm button, a confirm action, and a close action:** can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/views/Projects.vue) -> check _importAllProjectCheck()_ method.
* **Modal with an upload file option and only a close button:** can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _import()_ method.
* **Modal with a confirm button, a confirm action that does not disappear, and the modal is changed when an Axios action is finished:** can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/component/custom/ComponentDerivation.vue) -> check _executeDerivation()_ method.