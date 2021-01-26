# Internal plugins
We recommend you to read the [plugin documentation](https://github.com/VariaMosORG/VariaMos/wiki/Plugin-Documentation), before starting this tutorial. In that documentation you can find the difference between an internal plugin, and a external plugin.

We also recommend you to read the [VariaMos continuous integration approach](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-continuous-integration-approach) to get a big picture about developing new functionalities.

# Hot internal plugin development 
1. The first step to develop an internal plugin, is to [fork](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo) the VariaMos repository in your own GitHub account. That repository will be called **Developer VariaMos Repo**.
2. The developer must install locally the **Developer VariaMos Repo** application. And she/he should verify that the application runs as expected.
3. The developer should start to develop the new functionality that she/he wants to include inside the VariaMos code base. Commonly, internal plugins are new VariaMos models. [Here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-new-model-creation) you can find how to create a new VariaMos model.
4. Once the developer has the new functionality working as expected. It means that the plugin is ready to be packaged. 

# VariaMos internal plugin structure
Before packaging a plugin, it is important to understand the internal plugin structure. Following, we will present the internal plugin main directories.

* **root_folder:** the root folder contains the internal plugin name. Before creating an internal plugin, we recommend you to take a look of the VariaMos wiki, to verify which names are taken by other developers. Two internal plugins cannot have the same name. For example, the circle plugin, has a _root_folder_ called _circle_.
* **root_folder/Readme.md:** the Readme.md represents the plugin main documentation. It contains the next structure (a real example can be found [here](https://github.com/VariaMosORG/VariaMos/tree/main/plugins/circle)).
  * **PluginName:** the documentation starts with the plugin name and a short description.
  * **Installation:** contains the steps to install the current plugin.
  * **Optional:** contains optional steps, such as optional functionalities, tests, and many more.
  * **Uninstall:** contains the uninstall instructions.
  * **Author:** contains the author information. You can place here the **Developer VariaMos Repo** link, or a link to your institution/company, or a link to more information about your plugin.
  * **Info**: contains the plugin version, and any additional information.
* **root_folder/custom_models/root_folder/ (optional):** if your internal plugin represents a new VariaMos model, you should package all the content that you developed inside _src/assets/js/custom_models/your_model/*_ -> here _root_folder/custom_models/root_folder/*_.
* **root_folder/tests/unit/ (optional):** here you should place unit tests.
* **root_folder/tests/integration/ (optional):** here you should place integration tests.
* **root_folder/custom/ (optional):** here you should place any other files that are not placed inside the previous folders.

**Note:** remember you can use the [circle plugin](https://github.com/VariaMosORG/VariaMos/tree/main/plugins/circle) as a base to package your own internal plugin.

# Packing your VariaMos internal plugin
Now that your plugin is working, you should start to package your internal plugin by following the previous section structure.
To package your plugin we recommend you to follow the next steps.

1. Create a new [branch](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches) under your **Developer VariaMos Repo**.
2. Remove from the VariaMos code base, **all** the custom code you designed to create your internal plugin, and package it inside your **plugins/root_folder/** folder (remember to follow the structure presented in the previous section).
3. Create the plugin documentation (Readme.md).
4. Commit and push your changes to your **Developer VariaMos Repo**.
5. Talk to a colleague, and ensure that your colleague is able to install VariaMos and to install your new internal plugin (just by following your plugin documentation).
6. Follow the **Internal plugin pull request** section instructions (next section).

# Internal plugin pull request

Once your plugin is packaged and tested, you can create a pull request to the VariaMos main repo (from your **Developer VariaMos Repo plugin branch** -> to **VariaMos main repo development branch**. VariaMos developers will verify your pull request, and if everything is ok, they will accept your pull request, and your internal plugin will be available for the VariaMos community in a new release.

### Key notes:
- Please verify that the documentation details where to place any folder or file that you created for your new internal plugin.
- All internal plugins pull requests can only contain new (or updated) code from your **plugins/root_folder/** folder. Pull requests which modify any other folder, or any other file will be closed (and not accepted).
- If for any reason, you need to modify a VariaMos code base file which is not included in your **plugins/root_folder/** folder; we recommend you to place those modifications in the installation instructions. For example, you can put an instruction like this in your plugin installation documentation. Modify the package.json and include this dependency: `"mathjax": "^3.1.2"`. 

### Final note
Once you plugin is accepted, we will request you to complete a wiki tutorial in which you explain the Model elements and/or the plugin capabilities. [Check this example](https://github.com/VariaMosORG/VariaMos/wiki/Models-%E2%80%90-Feature-model).