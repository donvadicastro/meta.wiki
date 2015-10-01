Simple data component allow to work with primitive values like bool, string, number or with simple objects and may be desrcibed using next properties:

- binding - path to data in data tree to organize two-directional data binding to work with this value
- type - data type (string, number, bool, object)
- renderer - control to be used to draw this component. It is optional parameter. When renderer is not specified - component would be created in memory

### Simple data component declaration example
```javascript
{
  binding: 'country.name',
  ui: { label: 'Contry name' }
}
```