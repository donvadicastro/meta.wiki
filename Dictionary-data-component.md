Dictionary data components allow to work with objects which are defined in linked list. 

Dictionaries can be of two types:
- local dictionaries - comes with form declaration and cached locally
- server dictionaries - should be loaded from server each time component requests data

This type of component is inherited from data component and inherit its set of propeties. Dictionary component also have its own properties:
- dictionary - dictionary name to get data from

Dictionary-based components also supports declaring filters through metadata and can own only set of dictionary data based on filtering criteria. More information about filtering can be found here: [component filtration extension](Component-Filtration-Extension)

### Component declaration example
simple dictionary component
```javascript
{
  binding: 'country',
  dictionary: 'countries',
  ui: { label: 'Country' }
}
```

dictionary component with filters
```javascript
{
  binding: 'city',
  dictionary: 'cities',
  filters: [{
    by: 'name',
    comparator: 'contains',
    val: 'york'
  }]
}
```