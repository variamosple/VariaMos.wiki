# VariaMos architecture history

The VariaMos project has evolved over several architecture iterations and designs. The last two main architecture designs are presented next.
- **[Java Desktop Application](https://github.com/SPLA/VARIAMOS) (2014 to 2018):** it was designed as a monolith architecture with a complex meta-modeling functionality. 
  - It was very difficult to maintain and evolve.
  - It used a library called mxGraph (Java version) to support the model creation.
  - The meta-modeling was a complex feature which was not very usable, and it made difficult to create new models.
  - There was a mix of view code, controller code, and model code inside the Java files. So, it did not contain a proper layer separation.
- **Web Application (2018-2019):** it was splitted into two projects: (i) a Vue [front-end application](https://github.com/SPLA/VARIAMOS-WEB), and (ii) a spring boot [back-end application](https://github.com/SPLA/VARIAMOS-SERVICES).
  - The front-end application was designed with Vue 2.0.
  - The front-end application used a library called mxGraph (JavaScript version) to support the model creation.
  - The front-end application contained a proper layer separation, which improved the maintainability and evolution.
  - The front-end application improved the model creation usability.
  - After a while, the front-end application contained a lot of functionalities which were developed by several researchers and students. At the end, this was a critical factor which spread errors, and dismissed the project maintainability and evolution.
  - The back-end application was designed with spring boot.
  - The back-end application was designed under a service-oriented architecture.
  - After a while, the back-end application contained a lot of functionalities which were developed by several researchers and students. At the end, this was a critical factor which spread errors, and dismissed the project maintainability and evolution.

Based on the previous experience, we designed a new project and a new VariaMos architecture. The new architecture was designed based on specific design rationales which dismisses many of the previous VariaMos project problems. These design rationales are presented in the next section.

# VariaMos architecture design rationale
The new architecture design is considered as a [brownfield development](https://en.wikipedia.org/wiki/Brownfield_(software_development)). We took all the lessons learned during the last years and all the legacy code, to improve the design of the new architecture. Following, we will present the main design rationales, which in conjunction with an [architecture design systematic approach](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-architecture-design-systematic-approach), shape the current VariaMos architecture.

**Note:** architecture objectives can be found [here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-architecture-design-systematic-approach).

### DR1: VariaMos as a Framework

Item | Description
--- | --- 
Justification | In previous versions, VariaMos was designed as a tool. The problem with this approach is that only existed one VariaMos application which contained all the developed models and all the researchers and students code merged together (installed and running by default). Which at the end, dismissed the project maintainability and evolution. This new version is developed considering the VariaMos application as a framework. By default, it will not contain all models and plugins installed and running. This also means that there will be multiple VariaMos applications.
Past version example |  In this [commit](https://github.com/SPLA/VARIAMOS-WEB/commit/1d3be191fbf91edaf6b21c419e96933955425580#diff-25a6634263c1b1f6fc4697a04e2b9904ea4b042a89af59dc93ec1f5d44848a26), you can see that due to the 'VariaMos tool' vision, some developers modified the VariaMos core code (such as the package.json file), which dismissed the project maintainability and evolution.
Current version example | There is a documentation in which we explain the [VariaMos vision](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-vision) (VariaMos as a framework, and the multiple VariaMos applications).
Supported architecture objectives | 1.1, 1.2, 1.7.

### DR2: Use of Vue 3.0

Item | Description
--- | --- 
Justification | During the last years, we decided to design VariaMos as a web application (due to the [web application advantages](https://www.quora.com/What-are-the-advantages-of-web-application-development)). In the previous version, we used Vue.js as the front-end framework. Nowadays, most of VariaMos team, students, and researchers have knowledge with this framework. That is the reason why we keep the use of Vue for this new version. However, we updated the Vue version from 2.6.11 to 3.0.0. Notice, Vue also supports application reactivity which was one of the architecture objectives.
Past version example |  [Package.json](https://github.com/SPLA/VARIAMOS-WEB/blob/development/package.json) used in the previous VariaMos version.
Current version example | [Package.json](https://github.com/VariaMosORG/VariaMos/blob/main/package.json) used in the current VariaMos version.
Supported architecture objectives | 1.1, 1.2, 1.5, 1.6.

### DR3: Use of TypeScript

Item | Description
--- | --- 
Justification | Maintainability was improved during the previous VariaMos version, however, we found many cases in which we suffered [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself). This was because of the use of JavaScript functions. We decided to use TypeScript to avoid many DRY issues, and therefore, to improve the code readability.
Past version example | In this [file](https://github.com/SPLA/VARIAMOS-WEB/blob/development/src/assets/js/models/custom/adap_architecture/setup_properties.js), this developer has to copy/paste the entire [setup_properties.js file](https://github.com/SPLA/VARIAMOS-WEB/blob/development/src/assets/js/models/setup_properties.js), just to modify some of the properties methods.
Current version example | In this [file](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/custom_models/feature/config/ConfigButtonActions.ts), the developer did not have to copy/paste all the entire [ConfigButtonActions.ts file](https://github.com/VariaMosORG/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) code, just to override the ZoomIn button action. That was achieved thanks to the use of TypeScript inheritance. Therefore, readability is improved.
Supported architecture objectives | 1.1, 1.2, 1.4, 1.6.

### DR4: Use of mxGraph (ts-mxgraph)

Item | Description
--- | --- 
Justification | MxGraph diagramming library has been used since the earliest VariaMos versions. It has been a stable diagramming library which contains a lot of functionalities which are required in VariaMos. For the new VariaMos version we used ts-mxgraph (which is a tiny Typescript wrapper for mxGraph) due to the new inclusion of TypeScript inside the VariaMos project.
Other alternatives considered |  **Own diagramming library:** this options was discarded since it requires a lot of work. This can be seen as an entire parallel project.
Supported architecture objectives | 1.3, 1.4, 1.6, 1.9.

### DR5: Use of Internal Plugins

Item | Description
--- | --- 
Justification | Managing several developer functionalities inside a single application was very challenging. As previously stated, it dismissed the project maintainability and evolution. The new version does not included by default all the developers models and changes installed and running. Instead of that, all the developers models or enhancements, are seen as internal plugins. Internal plugins present some constraints which improves the project maintainability and evolution.
Past version example |  This [commit](https://github.com/SPLA/VARIAMOS-WEB/commit/1d3be191fbf91edaf6b21c419e96933955425580) shows how multiple VariaMos core files were modified by a developer. Which makes almost impossible to track the modifications, and maintain a stable VariaMos version.
Current version example | In the new version, new models or enhancements must be properly packaged and designed. Check [internal plugin creation](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-VariaMos-internal-plugin-creation).
Supported architecture objectives | 1.1, 1.2, 1.6, 1.7, 1.9.

### DR6: Use of External Plugins (SOA or micro-services)

Item | Description
--- | --- 
Justification | The previous VariaMos version defined a SOA back-end application, in which all developers implemented all the back-end actions. However, it dismissed the project maintainability and evolution. The new version does not include a unique back-end application. Instead of this, there will be multiple back-end applications called "external plugins". This way, each developer can design her/his features without modifying other developer code. Now, each developer is responsible for maintaining her/his own projects. This improves the VariaMos project maintainability and evolution (which can be seen as a micro-services architecture).
Past version example |  This [commit](https://github.com/SPLA/VARIAMOS-SERVICES/commit/e8298029fad31429a24a069b86310867d5569418) shows how the VariaMos back-end was modified by a developer, which required to include a MySQL database. This affected the entire project, because after that commit, a MySQL database was required in order to run the application (even when most other functions did not require a database).
Current version example | The external plugins are discussed in the next [link](https://github.com/VariaMosORG/VariaMos/wiki/Plugin-Documentation), which also contains a micro-service application example.
Supported architecture objectives | 1.1, 1.2, 1.8, 1.9.

### DR7: Use of Axios

Item | Description
--- | --- 
Justification | The use of external plugins from the VariaMos application requires a communication strategy. We used Axios to achieve this requirement, since [Axios](https://github.com/axios/axios) is a very popular JavaScript library which supports TypeScript language.
Other alternatives considered |  **jQuery.ajax():** we discarded the use of jQuery.ajax because there are many [concerns about using jQuery with Vue](https://www.quora.com/How-bad-is-it-to-use-jQuery-with-Vue).
Supported architecture objectives | 1.8.

### DR8: Use of Vue-Class-Component

Item | Description
--- | --- 
Justification | Improving code readability was also a quality attribute which was considered in this new architecture. Due to the use of TypeScript, we also decided to use the Vue-Class-Component library, which allows to create the Vue files as TypeScript classes. This improves code readability.
Past version example |  This [file](https://github.com/SPLA/VARIAMOS-WEB/blob/development/src/views/Multi-models.vue) shows how the previous Vue files were structured. It contained a export default object which included all the functions and attributes.
Current version example | This [file](https://github.com/VariaMosORG/VariaMos/blob/main/src/views/ProjectModels.vue) shows the new version. Now Vue files are TypeScript classes which are better organized, with class attributes and methods.
Supported architecture objectives | 1.1, 1.2, 1.4, 1.6.

### DR9: Vuex

Item | Description
--- | --- 
Justification | Establish a data storage strategy is crucial to keep the product maintainability. Due to the use of Vue.js, we considered appropriated the use of Vuex. Vuex is a state management pattern.
Past version example |  In the previous version, data storage was spread around the entire application, it made difficult to find data storage errors. For example, this [file](https://github.com/SPLA/VARIAMOS-WEB/blob/development/src/views/Models.vue) executed some LocalStorage actions, those actions were not placed in a single layer or point.
Current version example | In the new version, all data storage functionalities are placed inside the _src/store_ folder (use of the Vuex library). [Here](https://github.com/VariaMosORG/VariaMos/blob/main/src/store/project/ProjectsModule.ts) you can check how all the LocalStorage actions (for VariaMos projects) are placed in a single point.
Supported architecture objectives | 1.1, 1.2, 1.10.

### DR10: Use of Docker

Item | Description
--- | --- 
Justification | Due to the multiple external plugins we considered important to establish a deployment strategy that accelerates the application deployment. That is the reason why we selected Docker. Docker speeds up the development flow, ensures build reproducibility and produces images that can be confidently deployed to production.
Current version example | The [Variamos installation tutorial](https://github.com/VariaMosORG/VariaMos/wiki/Users-%E2%80%90-VariaMos-installation) shows how to use Docker to install the VariaMos application with only one command.
Supported architecture objectives | 1.8.