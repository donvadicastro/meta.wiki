Components also should allow describing handlers to control events, e.g. click on button or change on the input field. Actions should be described inside the "action" property at the root of component declaration:

### Component Action properties:
- `name` - action name to be executed when field action occurs
- `confirmation` - confirmation message to be shown before action executing. User should allow or decline to execute

### Component Action example:
```javascript
{
  name: 'saveButton',
  ui: {label: 'Save form'},
  action: {name: 'save'}
}
```