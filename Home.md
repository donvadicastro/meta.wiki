### Meta-driven architecture

Meta - is a way to describe form tree abstractively without any implementation or rendering details. It is a classic JSON tree structure that is fosusing on data form relations inside form rather than rendering details. We do not use classic html markup to describe form due to following reasons:

- we do not want focus on rendering details
- html markup is hard to parse to find out data relations and hard to describe this relations using 'data-' attributes only
- we want have abstract form declaration and have freedom to select form renderers that may use its owm form generation engine, e.g. ExtJS, Polymer, React.
- we want to live is REST word so JSON/XML data formats is more preffered to our needs
- we do not want limitation is using just HTML markup on our devices

### Component groups
As we focus on data relations but not rendering details all our components may be divided into groups:

- [simple data components](simple-data-component) to work with primitive values or objects
- [collection data components](collection-data-component) to work with collection of values
- [containers](container-component) to aggregate other controls
- [forms](form-component) to aggregate all controls in one logical container