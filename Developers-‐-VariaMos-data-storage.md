VariaMos uses [vuex](https://vuex.vuejs.org/) to store the application data. You can access to the application data through the _$store_ variable. Following we will present the information stored in the VariaMos application, and its structure.

**Note:** the application data is also stored in the browser LocalStorage.

![Browser](https://i.ibb.co/GvDHbWz/Captura12.jpg)

# Store folder

The _src/store_ folder contains the main files that allows the data to be stored.
- **index.ts:** configures the vuex modules (in this case ConfigAppModule and ProjectsModule).
- **configApp/ConfigApp.ts:** contains the structure to manage the data configuration of the application. Such as modelAreaHeight (string), sidebarBackgroundColor (string), displayTopBar (string), installedModels (string[]), and customConfig (string).
- **configApp/ConfigAppModule.ts:** contains the methods to obtain and modify the information stored by the application (related with ConfigApp).
- **projects/Project.ts:** contains the structure to manage the data of each project. Such as name (string), xml (string), and availableModels (string[]).
- **projects/ProjectsModule.ts:** contains the methods to obtain and modify the information stored by the application (related with Projects).

**Note:** VariaMos uses vuex store modules format with namespaces. More info [here](https://vuex.vuejs.org/guide/modules.html).

# ConfigApp

It is finally stored in the _variamosConfigApp_ key in LocalStorage. It represents a ConfigApp object in JSON format.

The most important element of ConfigApp is customConfig. **customConfig** serves as a location to store the models custom data (as a JSON). The structure is presented next.

```
{
  "component": {
	"backendURL": "http://localhost:8081/",
	"backendPoolFolder": "uploads/component_pool",
	"backendDerivationFolder": "uploads/component_derived"
  },
  "myModel": { ... }
}
```

The main keys are the model IDs or Types. Inside those keys, you can define custom keys with values. 

For example, the ComponentModel suggests to create a backendURL key with the value of a backend application which is used for component assembling. Each developer can define its custom keys and value as needed. It is recommended to explain the requested customConfig data in the model/plugin Readme.

# Projects

It is finally stored in the _variamosProjects_ key in LocalStorage. It represents an array of Project objects in JSON format.

- **name (string):** represents the project name which must be unique. It should not contain spaces and it is recommended a camelCase notation.
- **availableModels (string[]):** represents the available models for the current project. Those are selected in the project creation process.
- **xml (string):** represents the models XML code. Which is based in the next structure.

```
<mxGraphModel>
  <root>
    <mxCell id="0"/>
    <mxCell id="firstModelAvailable" parent="0"/>
      <Cell which belongs to the first model>
    <mxCell id="secondModelAvailable" parent="0" visible="0"/>
    ...
  </root>
</mxGraphModel>
```


### Example

![ExampleProject](https://i.ibb.co/W0KsHBp/Captura13.jpg)

The project presented in the previous figure that contains three available models, contains the next xml code.

```
<mxGraphModel>
  <root>
    <mxCell id="0"/>
    <mxCell id="feature" parent="0"/>
    <root label="root" type="root" id="1">
      <mxCell style="strokeWidth=3" vertex="1" parent="feature">
        <mxGeometry x="330" y="60" width="100" height="35" as="geometry"/>
      </mxCell>
    </root>
    <mxCell id="component" parent="0" visible="0"/>
    <mxCell id="binding_feature_component" parent="0" visible="0"/>
  </root>
</mxGraphModel>
```

Notice that the _root_ feature (which belongs to the FeatureModel) is placed just below the mxCell with id _feature_. Therefore, the root feature has as a parent the mxCell with id _feature_.