# Plugins

A plugin is a software add-on that is installed on a program, enhancing its capabilities. VariaMos support two ways of enhancement (i) external or (ii) internal.

## External plugins
External plugins are non intrusive software addons. They are external projects with their own life cycle, own repository, and own developers team.

Commonly, you should design a external plugin when:
- You do not need to modify the VariaMos code base.
- You need to execute some back-end actions.
 
Commonly, these plugins represent applications developed under a micro-service or SOA architecture. They establish a communication through REST, sharing JavaScript Objects (JSON). 

These plugins are developed with the intention of extending the VariaMos front-end capabilities. 

### Example

The [fragment‐oriented programming (FragOP) - external plugin](https://github.com/VariaMosORG/VariaMos/wiki/External-Plugins-%E2%80%90-Fragment%E2%80%90oriented-programming-(FragOP)) enhanced the VariaMos Component Model, with new capabilities for component assembling, product derivation, and many more.

### External plugin creation

There is not a guide to develop external plugins, since they can be developed in any software language, by any team, and with any software architecture. However, we recommend to develop these plugins as REST micro-services or REST SOA applications. VariaMos application will communicate with these external applications through the [Axios JavaScript library](https://github.com/axios/axios), which is already installed in VariaMos.

External plugins support a Polyglot programming environment, and [Polyglot microservices](https://medium.com/capital-one-tech/analyzing-polyglot-microservices-f6f159a1a3e7).

## Internal plugins
Internal plugins are intrusive software addons. These applications modify the VariaMos front-end source code.

Commonly, you should design a internal plugin when:
- You need to create a new VariaMos model.
- You need to modify the VariaMos code base.
- You need to include new buttons or actions.

### Example
The [circle model](https://github.com/VariaMosORG/VariaMos/wiki/Internal-Plugins-%E2%80%90-Circle) is an example of a VariaMos internal plugin. If a developer wants to include the circle model in the VariaMos application, she/he needs to modify the VariaMos code base.

### Internal plugin creation
There is a guide about how to create a new internal plugin [here](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-VariaMos-internal-plugin-creation).

# Additional documentation

Following we will present the available documentation.

- [Plugins ‐ VariaMos internal plugin installation](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-VariaMos-internal-plugin-installation)
- [Plugins ‐ VariaMos internal plugin uninstall](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-VariaMos-internal-plugin-uninstall)
- [Plugins ‐ VariaMos internal plugin creation](https://github.com/VariaMosORG/VariaMos/wiki/Plugins-%E2%80%90-VariaMos-internal-plugin-creation)