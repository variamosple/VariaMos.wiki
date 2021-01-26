# Binding Feature-Component model 
The binding feature-component model is a model which links components and requirements. It allows specifying what domain requirements (features) are operationalized by what domain components.

# Binding Feature-Component model elements
## Elements

- **Concrete feature (cloned element):** represents leaf features ([check feature model documentation](https://github.com/VariaMosORG/VariaMos/wiki/Models-%E2%80%90-Feature-model)).
- **Component (cloned element):** represents a physical folder, in which are stored the component files  ([check component model documentation](https://github.com/VariaMosORG/VariaMos/wiki/Models-%E2%80%90-Component-model)).

# Binding Feature-Component relations

## Relations
- A _concrete_ feature is linked (operationalized) with one _component_.

## Restrictions
- A _concrete_ feature can be only linked with one _component_.
- _Component_ can not be linked with any element.