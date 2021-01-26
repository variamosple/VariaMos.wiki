# Microsoft's technique for architecture and design

In order to design the VariaMos architecture, we followed the [Microsoft's technique for architecture and design](https://subscription.packtpub.com/book/application_development/9781788624060/5/ch05lvl1sec45/microsoft-s-technique-for-architecture-and-design). This technique involves the development of five stages with are presented in the next figure, and discussed next.

![architecture](https://i.ibb.co/K672PjP/captura18.png)

## 1. Architecture objectives
We defined the next main objetives which were used as a base to develop the new architecture. 
* **1.1** Support product maintainability.
* **1.2** Support product evolution.
* **1.3** Support product usability.
* **1.4** Support code readability.
* **1.5** Support application [reactivity](https://v3.vuejs.org/guide/reactivity.html#what-is-reactivity).
* **1.6** Support new models creation.
* **1.7** Support a multi-developer environment.
* **1.8** Support external applications.
* **1.9** Support the extension of the model capabilities.
* **1.10** Support data storage.

## 2. Key scenarios
We defined the next main four scenarios that the new architecture should support.
* **2.1** Final users should be able to draw models easily.
* **2.2** Models should communicate easily with external applications.
* **2.3** Developers should be able to install available models or plugins as desired.
* **2.4** New models or extensions should not affect the project maintainability and evolution.

## 3. Application overview
Following, we will present the defined application overview.
* **Type of application:** web application which can be extended through the use of web services.
* **Design styles:** 
  * **Front-end (current project):** for the front-end we selected an [MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) architectural pattern. This is because this pattern supports reactivity.
  * **Back-ends (external applications):** for the back-ends application we suggest the use of SOA or micro-services architectural pattern.
* **3.4 relevant technologies:** relevant technologies decisions can be found in the [VariaMos architecture design rationale](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-architecture-design-rationale)
  - mxGraph (ts-mxgraph)
  - Vue
  - Typescript 
  - Axios
  - Vue Class Component
  - Vuex
  - Docker

## 4. Key issues
* **4.1 Support a multi-developer environment**. This is the main key issue of the current project. We have designed an [internal plugin strategy](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-VariaMos-internal-plugin-creation) which seems to dismiss this key issue. However, we are doing multiple tests, in which several developers are designing internal plugins. In a couple of months we will confirm is this strategy represents a proper solution.

## 5. Candidate solution
The candidate solution which represents the current VariaMos architecture, can be found [here](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-architecture). This architecture was reviewed for several senior developers.