Collection data components allow to work with list of values and should supports CRUD for its childs. This components can be described using next properties:
- binding - path to data in data tree to organize two-directional data binding to work with this value
- renderer - control to be used to draw this component. It is optional parameter. When renderer is not specified - component would be created in memory
- filters - list of filter criterias to filtrate data scope and works with subset only. This allows to create many list components which works with same data, but have its own scope

### Component declaration example

```javascript
{
  binding: 'countries',
  ui: { label: 'Countries' },
  filters: [{
    by: 'name',
    comparator: 'contains',
    val: 'york'
  }]
}
```