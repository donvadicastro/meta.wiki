Component UI engine is used to render appropriate markup based on meta declaration or platform to be used. UI engine may requires additional properties in component declaration to be used to render component correct. This properties should be places in "ui" object at the root of component structure.  

Examples of UI specific properties are:
- label - form field label as short control puprose description
- placeholder - value to be showed in empty controls, like 'enter name...' or 'select...'
- tooltip - control tooltip
- layout - label & editor placement variety

Example of component declaration:
```javascript
{
  binding: 'country.name',
  ui: { label: 'Contry name' }
}
```

where "label" ui property can be used to create common form control with label to describe input beyond main purpose

### Component Validation properties ###
Data bounded components should pass validation check before action executing to ensure data validity. Field validation can be described using validation attributes:
- required
- min
- max
- custom validator