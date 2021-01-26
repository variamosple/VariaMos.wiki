# VariaMos create a new model
We recommend you to read this documentation ([Developers ‐ VariaMos model classes](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-model-classes)), before creating a new model.

## Model creation example
Following we will present the steps to create a new model in VariaMos. In this case we will create a new model called _circle_.

1. Create a folder called _circle_ here _src/assets/js/custom_models/circle_
2. Create a file called _CircleModel.ts_ here _src/assets/js/custom_models/circle/CircleModel.ts_. Then, put the next content inside that file:

```javascript
import { Model } from "../../model/Model";

export class CircleModel extends Model {

    public constructor() {
        super(
            "circle",
            ["CircleElement"]
        );
    }
}
```

3. Create a folder called _elements_ here _src/assets/js/custom_models/circle/elements_
4. Create a file called _CircleElement.ts_ here _src/assets/js/custom_models/circle/elements/CircleElement.ts_. Then, put the next content inside that file:

```javascript
import { ModelElement } from "../../../model/ModelElement";

export class CircleElement extends ModelElement {
    public constructor(currentModel:any){
        super(
            "circle.png",
            "Circle",
            100,
            100,
            "shape=ellipse",
            "Circle",
            currentModel
        );
    }
}
```

5. Create a folder called _img_ here _src/assets/js/custom_models/circle/img_
6. Copy the _src/assets/js/custom_models/feature/img/bundle.png_ file in this path _src/assets/js/custom_models/circle/img/circle.png_ (rename it).
7. Run VariaMos, open VariaMos in the browser, and go to the config section. Click the button "Discover installed models". Now the circle model should appear in the list.
8. Go to the projects section, and create a new project only selecting the circle Model.
9. Open that project and select the CircleModel. Congratulations you have created a new model in VariaMos.

**Note:** this model even represents a plugin model which is available in the VariaMos code (in _plugins/circle_).

![NewModel](https://i.ibb.co/253rZQf/Captura3.jpg)

## Model creation structure
Following we will present an example of how VariaMos models can be extended and created.

![ComponentFolder](https://i.ibb.co/s60ytPN/Captura4.jpg)

- **config:** it is a folder in which you can redefine the VariaMosGraph main components (such as buttons, elements, properties, relations, keys, among others). More info about VariaMosGraph [here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMosGraph-class). For example, the FeatureModel contains a ConfigButtonActions.ts file which shows how to override the default ZoomIn button functionality (remove block of comments if you want to see it in action).
- **custom:** here you define all your files that should not be placed in the other model folder options. For example, the ComponentModel define some files with custom functionalities and custom vue files to execute "product derivations".
- **elements:** here you define all your model element classes.
- **img:** here you place all your model element images.
- **xml:** here you place your custom xml element shapes. For example, the ComponentModel defines some custom shapes for the FragmentElement and ComponentElement. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/shape/mxShape-js.html).
- **MyModelModel.ts:** represent the main model class. Here you define your class attributes and methods.
- **MyModelModelActions.vue:** it is a custom class that can be create to define complex functionalities that cannot be defined in the previous folders and files. This file is loaded automatically and the developer can implement its complex features here. For example, the FeatureModel contains a FeatureModelActions.vue file which includes some Model Actions (and buttons) to the model diagram.

## Model elements represented graphically
The next figure shows how the model elements are linked to the VariaMos model view

![ModelGraphical](https://i.ibb.co/5MFVjPM/Architecture-Model-overview-graphical.png)

## Model as a plugin for the VariaMos community
- If you consider that the model you designed could be useful for the VariaMos community, please read the [internal plugin creation documentation](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-VariaMos-internal-plugin-creation)
