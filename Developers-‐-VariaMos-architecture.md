# VariaMos current architecture
The following image represents the VariaMos current architecture. This architecture was developed considering [design rationales](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-architecture-design-rationale), and considering an [architecture design systematic approach](https://github.com/VariaMosORG/VariaMos/wiki/Developers-%E2%80%90-VariaMos-architecture-design-systematic-approach).

![VariaMos structure](https://i.ibb.co/x1XVWFG/Architecture-Varia-Mos-structure-3.png)

## VariaMos - development server
It represents the VariaMos development environment. VariaMos is based on the next technologies.
- **mxGraph:** mxGraph is a JavaScript diagramming library that enables interactive graph and charting applications to be quickly created that run natively in any major browser that is supported by its vendor. **In fact, it is based on _ts-mxgraph_**. A Tiny Typescript Wrapper for mxGraph. More info [here](https://www.npmjs.com/package/ts-mxgraph).
- **Vue.js:** Vue.js is a Progressive JavaScript Framework. Currently, VariaMos is based on Vue.js 3.0.0.
- **TypeScript:** TypeScript is an open-source language which builds on JavaScript, one of the world's most used tools, by adding static type definitions. Currently, VariaMos is based on TypeScript 3.9.3.
- **Docker:** VariaMos contains a Dockerfile which allows an easy deployment.

The development server contains an [MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) architectural pattern. 
- **M (Model):** represents the TypeScript objects, such as VariaMos model and element objects, Project objects, and ConfigApp objects, among others.
- **V (View):** represents the [DOM](https://en.wikipedia.org/wiki/Document_Object_Model).
- **VM (ViewModel):** represents the Vue files (Vue component instances).

### Other main characteristics

- **Vuex (store):** VariaMos uses Vuex to manage the application data. Vuex is a state management pattern + library for Vue.js applications. It serves as a centralized store for all the components in an application, with rules ensuring that the state can only be mutated in a predictable fashion. More info [here](https://vuex.vuejs.org/).
- **Vue Class Component:** VariaMos uses vue-class-component to create the Vue files as TypeScript classes. More info [here](https://github.com/vuejs/vue-class-component/issues/406).

## VariaMos - deployment server

The deployment server represents the location in which a VariaMos application is deployed. Commonly, you need to build the Vue application and store the distribution folder inside your deployment server.

## Client

It represents the users of the VariaMos application. VariaMos can be used in different browsers, just accessing the deployed application URL.

## External useful applications

VariaMos can be extended with micro-services applications (or SOA applications). We called those applications as [external plugins](https://github.com/VariaMosORG/VariaMos/wiki/Plugin-Documentation). 

Commonly, those applications group specific functionalities that can be useful for specific VariaMos models. Communication can be done through JSON data, and the URL path can be placed in the _customConfig_ information. 

For example, the ComponentModel can be extended with the use of a microservice application called _VariaMosComponentManagement_ which can be used to store files, and assemble components. A real example about connecting VariaMos with an external application can be found [here](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-Fragment%E2%80%90oriented-programming-(FragOP)).